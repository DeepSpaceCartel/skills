# Models, roles, grants and plans

## Which model

| Model | Decides on | Fits | Runs out when |
|---|---|---|---|
| RBAC (roles) | The role a person holds | Few roles, flat access, no sharing of single items | Each tenant or item needs its own copy of a role |
| ABAC (attributes) | Attributes of caller, object and request | Comparisons: amount under a limit, region, time of day | You need "list everything this person can see", or deep hierarchies |
| ReBAC (relationships) | Stored links between people and objects | Membership, sharing, folders inside projects | The rule is a plain comparison with no link behind it |

The sources don't fully agree. OWASP's Authorization sheet says to prefer attributes and
relationships over roles. OpenFGA's docs say roles are enough for a small, flat, single-tenant
application, and that a relationship engine would be overkill there.

Practical reading for a multi-tenant application (this pack's advice): use relationships for *where* access
comes from (membership, ownership, grant), roles for *how much* a membership gives, and
attributes for limits such as status and expiry. This needs no separate engine. Ordinary tables and one
decision function can express it. Consider an engine when hierarchies get deep, when many services
share the rules, or when "what can this person see?" becomes hard to query.

## Organizations, memberships, roles

- Make the membership its own record: person, organization, role, status. OWASP's tenant example looks up
  an *active membership* for the caller and takes the roles from it.
- Built-in roles (admin, editor) belong in code or in the model. Roles that customers define
  themselves belong in data. OpenFGA's rule of thumb is the same: if end users can define it, store it.
- Start with built-in roles. Add customer-defined roles when customers need them, then roles per
  project only if one role must have different members in each project. Each step costs more to run and explain.
- A new permission shouldn't appear silently in customers' own roles. Let them add it.
- Keep your own staff's access in a separate place, not as a hidden role in every customer's
  organization. That makes it visible in reviews.
- A person in several organizations acts in one at a time. The request names it, the server verifies it,
  and other memberships don't count in that request.

## The owner's grant

Membership covers data that the organization owns. Some data belongs to a person who lets an organization
work with it. That needs a second record, which the owner controls. The states and fields
below are this pack's advice; the sources give the parts (revocable relationships, grants that
expire, consent a person can review, change and revoke).

| State | Meaning | Gives access |
|---|---|---|
| `pending` | One side asked, the owner hasn't agreed | No |
| `active` | The owner agreed to these actions | Yes, until `expires_at` if set |
| `ended` | Withdrawn, declined or finished | No |

- Only `active` opens anything. Write the check as `status = 'active'`, never as `status <> 'ended'`, so
  a state added later starts closed.
- Only the owner can activate a grant or add an action. The organization may ask, and may end it.
- Keep ended rows and create a new one for a new agreement, so the history stays readable.
- Grant named actions, not "everything". Give sensitive fields their own permission: OpenFGA's healthcare
  example separates viewing a record from viewing its sensitive part.
- Withdrawal ends access to what is in your system. It can't recall what someone already read or exported. Say so in the interface.

```sql
-- schema.sql
CREATE TABLE membership (
  user_id  uuid NOT NULL,
  org_id   uuid NOT NULL,
  role     text NOT NULL CHECK (role IN ('admin', 'editor', 'viewer')),
  status   text NOT NULL CHECK (status IN ('active', 'ended')),
  PRIMARY KEY (user_id, org_id)
);

CREATE TABLE access_grant (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id    uuid NOT NULL,              -- the person whose data it is
  org_id      uuid NOT NULL,              -- the organization let in
  actions     text[] NOT NULL,
  status      text NOT NULL CHECK (status IN ('pending', 'active', 'ended')),
  expires_at  timestamptz
);
-- one open agreement per pair; ended ones stay as history
CREATE UNIQUE INDEX one_open_grant ON access_grant (owner_id, org_id) WHERE status <> 'ended';
```

## Plans are not roles

- A plan (free, team) belongs to an organization and opens *features*. OpenFGA models it exactly so: an
  organization subscribes to a plan, a plan includes features, and members reach the feature
  through their organization.
- Don't copy the plan onto each member. When the subscription changes, every copy must be found and fixed.
  OpenFGA's entitlement guide removes the direct person-to-feature link for this reason.
- Ask two questions and require both: does the organization have the feature, and may this person do this
  to this object? (this pack's advice)
- Names like `role = 'premium'` mix the two. A downgrade would then change who may see data (this pack's advice).

## The same rules in OpenFGA

A grant is a link from the owner's workspace to an organization. `viewer from read_org` means "people who are
viewers in an organization linked as `read_org`", so it needs both the role and the grant. Removing the one link closes
access for everyone in that organization.

```fga
model
  schema 1.1

type user

type organization
  relations
    define admin: [user]
    define editor: [user] or admin
    define viewer: [user] or editor

type workspace
  relations
    define owner: [user]
    define read_org: [organization]
    define edit_org: [organization]
    define can_read: owner or viewer from read_org or viewer from edit_org
    define can_update: owner or editor from edit_org

type document
  relations
    define workspace: [workspace]
    define can_read: can_read from workspace
    define can_update: can_update from workspace
    define can_delete: owner from workspace
```

- Define `can_*` permissions and check those, not the roles. You can change which roles carry them without changing callers.
- Model your own types. A generic `resource` type mixes results and hides what the application does.
- The token's scope stays outside this model. Check it first, in the application.
- For grants that end by themselves, OpenFGA has conditions such as `[user with non_expired_grant]`.
- For a person acting in one of several organizations, send the current one as a contextual tuple and require it with `and`.
- Caching is off by default. With it on, a check can miss a fresh change unless it asks for
  `HIGHER_CONSISTENCY`. Use that after a withdrawal.
- `fga model test --tests <file>.fga.yaml` runs checks and list queries against a model. Assert refusals as well as permissions.
- OpenFGA's multi-tenant page puts isolation in the model rather than the database. OWASP recommends data-layer checks
  as defense in depth as well. Doing both is safer: see [`postgres-rls`](../../postgres-rls/SKILL.md).

## Sources

- OWASP [Authorization](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Authorization_Cheat_Sheet.md): the three models, preferring ABAC and ReBAC, least privilege.
- OWASP [Multi-Tenant Security](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.md): active membership, roles from the membership, data-layer checks.
- OpenFGA [RBAC vs ReBAC](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/learn/rbac-vs-rebac.mdx) and [ABAC vs ReBAC](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/learn/abac-vs-rebac.mdx): when each fits, a different role in each tenant.
- OpenFGA [modeling roles](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/best-practices/modeling-roles.mdx) and [design principles](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/best-practices/modeling-design-principles.mdx): built-in and custom roles, staff access, specific types.
- OpenFGA [roles and permissions](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/modeling/roles-and-permissions.mdx): checking permissions instead of roles.
- OpenFGA [parent-child](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/modeling/parent-child.mdx) and [multi-tenant SaaS](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/use-cases/multi-tenant-saas.mdx): access through a linked object, isolation in the model.
- OpenFGA [organization context](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/modeling/organization-context-authorization.mdx): sharing with a partner organization, acting in one organization.
- OpenFGA [entitlements](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/modeling/advanced/entitlements.mdx): plans, subscribers and features.
- OpenFGA [healthcare example](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/industries/healthcare.mdx): revoking one link, a separate permission for sensitive fields.
- OpenFGA [conditions](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/modeling/conditions.mdx), [consistency](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/interacting/consistency.mdx) and [testing](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/modeling/testing.mdx): expiring grants, caching, `fga model test`.
- ASVS 5.0.0 [V10](https://github.com/OWASP/ASVS/blob/5cf9b032440be53ce345ab3c130fda46ba1ce7a2/5.0/en/0x19-V10-OAuth-and-OIDC.md): `v5.0.0-10.7.3`, reviewing, changing and revoking consent (written for OAuth servers; applied here by analogy).
