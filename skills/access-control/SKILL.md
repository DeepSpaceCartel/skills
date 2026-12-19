---
name: access-control
description: Designing and building who may see and do what in a multi-tenant application - project-agnostic. Covers role-, attribute- and relationship-based control (RBAC, ABAC, ReBAC with OpenFGA) and when each fits; organizations, memberships and roles held per organization; access a data owner grants to an organization and can withdraw; roles kept apart from paid plans; combining token scope, role and grant; deny by default and one decision point; object-level checks (IDOR, BOLA) and 401, 403 or 404; fresh reads instead of roles in tokens; invitations and claiming a record made before the account existed; audit logs; and authorization matrix tests. Use when designing roles, permissions, organizations, sharing or invitations, adding an endpoint that returns someone's data, reviewing code for cross-tenant leaks, or writing attack tests. Not for validating tokens, OAuth flows or scope design (see oauth-oidc), SQL row policies (see postgres-rls), or the full requirements checklist (see owasp-asvs).
---

# Access control

Authentication says who is calling. Authorization says whether this caller may do this action on
this object, now. This skill covers the second, for applications where several organizations share one system.

Written 2026-12-18 against OWASP ASVS 5.0.0, the OWASP Cheat Sheet Series and OpenFGA docs of that
date (model schema 1.1), and the NestJS 12 docs with `@nestjs/authorization` 0.1.4. Where a rule joins
sources or goes past them, it says "(this pack's advice)".

## Rules

1. **Write the rules down before the code.** List each kind of caller, resource and action, and say
   which combinations are allowed. ASVS asks for this document (`v5.0.0-8.1.1`), and it becomes the test matrix.
2. **Deny by default.** No matching rule, a missing fact, an error or a timeout all mean no.
   A forgotten check should close a route, not open it.
3. **One decision point, enforced everywhere.** Put the rules in one module or service that controllers,
   resolvers, workers and exports all call. Scattered `if` statements drift apart and some path gets missed.
4. **A role belongs to a membership, not to a user.** The same person can be an admin in one
   organization and a viewer in another. `user.role` can't say that.
5. **Check permissions, not role names.** Ask for `document:update`, and map roles to
   permissions in one place. A role can then change without touching its callers.
6. **Check the object, every time.** Access to one document says nothing about the next. Look records
   up inside what the caller may reach. Random ids slow guessing down, but they don't authorize.
7. **Client input selects, it never proves.** An organization id in a header, URL or body only says which
   organization the caller wants. Check that they have an active membership there.
8. **Every layer must agree.** Effective permission = the token's scope AND the caller's role AND
   the data owner's grant (this pack's advice; its parts are sourced in the references). No layer adds to another.
9. **Read what can be withdrawn on each request.** A role or grant copied into a token keeps working
   until the token expires. `v5.0.0-8.3.2` (level 3) wants changes applied immediately.
10. **Keep plans apart from roles.** A plan says what an organization bought. A role says what a person may
    do in it. Paying more must never open someone else's data (this pack's advice).
11. **Choose the refusal.** 401: sign in. 403: you may know it exists, but not do this. 404: you may not know.
12. **Log refusals and every change of access.** Then test the refusals: each route with each kind of caller, as a required check.

## Worked example

Alice keeps documents in her own workspace. She lets the organization Northwind read them. Bo is an editor there.

Wrong: any signed-in editor of any organization can read any document.

```text
if (user.role === 'editor') return db.documents.find(id);
```

Right: one function gets facts read on this request and answers for this object.

```ts
// decide.ts
export type Action = 'document:read' | 'document:update' | 'document:delete';
export type Role = 'admin' | 'editor' | 'viewer';

export interface Caller { userId: string; scopes: ReadonlySet<string> }
export interface Doc { id: string; ownerId: string }
export interface Membership { userId: string; orgId: string; role: Role; status: 'active' | 'ended' }
export interface Grant {
  ownerId: string; orgId: string; actions: ReadonlySet<Action>;
  status: 'pending' | 'active' | 'ended'; expiresAt: Date | null;
}
export interface Facts { membership: Membership | null; grant: Grant | null }

export type Reason = 'scope' | 'membership' | 'role' | 'grant';
export type Decision = { allow: true; via: 'owner' | 'grant' } | { allow: false; reason: Reason };

const ROLE_ACTIONS: Record<Role, readonly Action[]> = {
  admin: ['document:read', 'document:update', 'document:delete'],
  editor: ['document:read', 'document:update'],
  viewer: ['document:read'],
};

const deny = (reason: Reason): Decision => ({ allow: false, reason });

export function decide(action: Action, caller: Caller, doc: Doc, facts: Facts, now: Date): Decision {
  if (!caller.scopes.has(action)) return deny('scope');              // what this app may ask for
  if (doc.ownerId === caller.userId) return { allow: true, via: 'owner' };

  const { membership: m, grant: g } = facts;
  if (!m || m.userId !== caller.userId || m.status !== 'active') return deny('membership');
  if (!ROLE_ACTIONS[m.role].includes(action)) return deny('role');   // what this person may do there

  if (!g || g.ownerId !== doc.ownerId || g.orgId !== m.orgId) return deny('grant');
  if (g.status !== 'active' || (g.expiresAt && g.expiresAt <= now)) return deny('grant');
  if (!g.actions.has(action)) return deny('grant');                  // what the owner allowed
  return { allow: true, via: 'grant' };
}
```

Northwind's grant holds only `document:read`, so Bo can read but not update, although an editor's role
includes updating. When Alice ends the grant, Bo's next request fails. No token has to expire.
Loading the facts and choosing the status code are in
[`references/decisions-and-enforcement.md`](references/decisions-and-enforcement.md). The tests are in
[`references/audit-and-attack-tests.md`](references/audit-and-attack-tests.md).

## Common mistakes

| Mistake | What happens | Instead |
|---|---|---|
| Hiding the button is the only check | The API still answers | Check on the server; use the same decision to show the button |
| The list is filtered, the export or count isn't | The leak moves to the other path | Apply the same restriction to list, search, count, export and direct reads |
| Loading the record by id alone, then forgetting the check | Any valid id works | Scoped lookup: id and what the caller may reach, together |
| Cached response keyed by URL | One caller's record is served to another | Authorize first; put tenant and user in the key |
| Admin bypass at the top of the policy | It also skips rules meant for everyone | Name the actions the bypass covers |
| Accepting an invitation because the signed-in email matches | Unverified or reassigned addresses get in | Require the token and a verified address |
| A queued job trusts the check made when it was queued | It runs after access was withdrawn | Check again when the job runs |

## Related

- [`oauth-oidc`](../oauth-oidc/SKILL.md): where the caller and the token's scopes come from.
- [`postgres-rls`](../postgres-rls/SKILL.md): the same boundary enforced again in the database.
- [`owasp-asvs`](../owasp-asvs/SKILL.md): requirement ids and levels. V8 is Authorization.
- [`secure-reliable-systems`](../secure-reliable-systems/SKILL.md): staff and break-glass access.
- [`structured-logging`](../structured-logging/SKILL.md), [`rfc9457`](../rfc9457/SKILL.md): log records and error bodies.

## Where to look

| File | Read it when |
|---|---|
| [`references/models-and-roles.md`](references/models-and-roles.md) | Choosing RBAC, ABAC or ReBAC; modeling organizations, memberships, custom roles, owner grants and plans; an OpenFGA model |
| [`references/decisions-and-enforcement.md`](references/decisions-and-enforcement.md) | Writing the checks: where they go, fresh facts, lists, caches, jobs, 401/403/404, NestJS |
| [`references/invitations-and-claiming.md`](references/invitations-and-claiming.md) | Inviting people, accepting once, linking a record to a new account |
| [`references/audit-and-attack-tests.md`](references/audit-and-attack-tests.md) | Audit events and the route by caller test matrix |
