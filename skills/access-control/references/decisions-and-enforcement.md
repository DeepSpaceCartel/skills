# Decisions and enforcement

The **decision point** works out yes or no. The **enforcement point** sits at the protected operation, asks, and
obeys. They can share one process.

## Where the checks go

| Place | Good for | Not enough because |
|---|---|---|
| Browser or mobile app | Hiding what won't work | Anyone can call the API directly |
| Gateway | Early refusal, coarse rules | It rarely knows the object; internal calls may go around it |
| Route guard | Signed in, token scope, role-only actions | It has no record yet |
| Service method, after loading the record | Object rules | Only covers paths that go through it |
| Database policy | A second boundary if a query forgets its filter | See [`postgres-rls`](../../postgres-rls/SKILL.md) |

Put record checks in the service, so HTTP handlers, resolvers and queue workers share them. Internal callers are checked too.

When service A calls service B for a person, B decides on that person's permissions, not A's (`v5.0.0-8.3.3`, level 3).

## The three layers

| Layer | Question | Comes from |
|---|---|---|
| Token scope | What was this *app* allowed to do? | The validated access token |
| Role | What may this *person* do in this organization? | Membership, read now |
| Grant | What did the *data's owner* allow? | Grant, read now |

Combine them with AND (this pack's advice). Each part is sourced: ASVS makes token claims part of the decision
(`v5.0.0-10.3.2`), RFC 9700 section 2.3 keeps a token from exceeding what the resource owner or the security policy allows,
and OWASP's output-handling sheet joins authorization, tenant and application restrictions with AND. A scope of
`document:update` makes nobody an editor. It only lets the app use an editor's right.

## Fresh facts

A role or group in a token stays true until the token expires, even after it was withdrawn. OpenFGA's guide on token
claims states this trade-off. ASVS wants changes applied at once. If that isn't possible, it wants an alert and the action
undone, and adds that this doesn't help against leaked information (`v5.0.0-8.3.2`, level 3).

- Take identity and scope from the token. Read membership, grant and object status from the database (this pack's advice).
- For every copied fact (cache, replica, token claim), write down who owns it and how late it may be. Refuse when it is older than that.
- A cached yes must not outlive the moment a withdrawal has to work. Key it by caller, action, object scope and tenant.
- Long-lived connections and queued jobs outlast the first check. End streams when access ends, and check again when a job runs.
- State can change between the check and the write. Repeat the condition in the write, for example `UPDATE ... WHERE id = $1 AND status = 'draft'`.

## One endpoint, start to end

The order matters. The scope check runs before the lookup, so its 403 is the same for every id and reveals nothing
(this pack's advice). After the lookup, an object the caller may not read looks like one that doesn't exist.

```ts
// respond.ts
import { decide, type Action, type Caller, type Doc, type Facts } from './decide.ts';

export interface Store {
  findDoc(id: string): Promise<Doc | null>;
  // Membership of this caller in orgId, and the grant from ownerId to orgId. Read now, not from the token.
  loadFacts(userId: string, orgId: string | null, ownerId: string): Promise<Facts>;
}

export type Result = { status: 200; doc: Doc } | { status: 401 | 403 | 404 };

export async function openDocument(
  store: Store, caller: Caller | null, orgId: string | null, id: string, action: Action, now: Date,
): Promise<Result> {
  if (!caller) return { status: 401 };
  if (!caller.scopes.has(action)) return { status: 403 };

  const doc = await store.findDoc(id);
  if (!doc) return { status: 404 };

  const facts = await store.loadFacts(caller.userId, orgId, doc.ownerId);
  if (decide(action, caller, doc, facts, now).allow) return { status: 200, doc };

  const canRead = decide('document:read', caller, doc, facts, now).allow;
  return { status: canRead ? 403 : 404 };
}
```

`orgId` comes from the request and is only a selector: `loadFacts` returns nothing unless this caller is a member there.
An exception from the store must end in a 5xx, never in a 200. Log the reason; keep it out of the response.

## 401, 403 or 404

| Situation | Answer |
|---|---|
| No or invalid credentials | 401 |
| Signed in, may know the object exists, may not do this | 403 |
| Signed in, must not learn whether it exists | 404, the same as for a missing id |

The sources differ here. OWASP's matrix examples expect 403. Its IDOR sheet uses 404 when existence itself
is sensitive, and the multi-tenant example answers 404 for another tenant's record. For multi-tenant data, 404 is the safer default (this pack's advice). Use one body for
both cases. A check made after the lookup can also differ in timing. A scoped query avoids the difference:

```sql
-- scoped-read.sql
SELECT d.*
FROM document d
WHERE d.id = $1
  AND (
    d.owner_id = $2
    OR EXISTS (
      SELECT 1
      FROM membership m
      JOIN access_grant g ON g.org_id = m.org_id
      WHERE m.user_id = $2 AND m.org_id = $3 AND m.status = 'active'
        AND g.owner_id = d.owner_id AND g.status = 'active'
        AND (g.expires_at IS NULL OR g.expires_at > now())
        AND 'document:read' = ANY (g.actions)
    )
  );
```

Every role may read here, so the query ignores the role.

## Lists, search, exports

- Filter in the query. Checking every row after loading it is slow and breaks paging.
- Without the `d.id = $1` line, the query above serves lists, counts, search and exports.
- A missing filter means an error, never "no restriction".
- For a small set without a usable filter, check each item and drop any without a clear yes.
- OpenFGA's `ListObjects` stops at a deadline (3 s by default) and a maximum number of results (1000 by default). Don't treat its answer as complete.
- Limit fields as well as rows, for reading and writing (`v5.0.0-8.2.3`).

## Files, caches and links

- Authorize the exact tenant, object and operation before signing a download URL. A path prefix isn't a permission.
- Put the tenant in every cache key whose value differs by tenant, plus whatever else changes the result. Authorize before reading the cache.

## NestJS

`@nestjs/authorization` gives one decision point: a `@Policy()` class with one method per action. Written for 0.1.4;
the example below also compiles with 1.0.0, npm's newest on 2026-12-18.

- `AuthorizationModule.forRoot()` adds a global guard that refuses any handler without `@Can()`, `@Can.Anyone()` or `@Public()`, and lists those
  handlers at startup. Import `AuthenticationModule` before it.
- The basic `RolesGuard` in the guards chapter does the opposite: it returns `true` when a handler has no roles. Change that if you copy it.
- Use `@Can(Policy, 'create')` on the route when no record is needed. For a record, mark the route `@Can.Anyone()`, load it in the service and
  call `authorize(Policy, 'update', user, doc)`. Review every `@Can.Anyone()`: it is a promise that the service checks.
- A refusal from `authorize()` reaches an HTTP caller as 401 or 403. To answer 404, use `can()` and throw `NotFoundException`.
- Only a literal `true` allows. `before()` skips every rule of its policy, so check the action name it receives.
- In a hybrid app, message handlers skip the guard unless `connectMicroservice()` gets `inheritAppConfig: true`.

```ts
// documents.ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { AuthorizationService, Policy } from '@nestjs/authorization';
import { decide, type Caller, type Doc, type Facts } from './decide.ts';

@Policy()
export class DocumentPolicy {
  read(caller: Caller, doc: Doc, facts: Facts): boolean {
    return decide('document:read', caller, doc, facts, new Date()).allow;
  }
}

@Injectable()
export class DocumentsService {
  private readonly authorization: AuthorizationService;
  constructor(authorization: AuthorizationService) {
    this.authorization = authorization;
  }

  async open(caller: Caller, doc: Doc | null, facts: Facts): Promise<Doc> {
    if (!doc || !(await this.authorization.can(DocumentPolicy, 'read', caller, doc, facts))) {
      throw new NotFoundException();
    }
    return doc;
  }
}
```

## Sources

- OWASP [Authorization](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Authorization_Cheat_Sheet.md): deny by default, every request, server side, safe failure.
- OWASP [Authorization Patterns](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Authorization_Patterns_Cheat_Sheet.md): decision and enforcement points, gateways, denying on errors.
- OWASP [Decisions and Output Handling](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Authorization_Decisions_And_Output_Handling_Cheat_Sheet.md): lists, filters, AND between restrictions, cached decisions.
- OWASP [Policy and Data Distribution](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Authorization_Policy_And_Data_Distribution_Cheat_Sheet.md): freshness limits, who owns each fact.
- OWASP [IDOR Prevention](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.md) and [Multi-Tenant Security](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.md): scoped lookups, 404, caches, files, queued work.
- OWASP [Regression Testing](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Authorization_Regression_Testing_Cheat_Sheet.md): the 403 in matrix examples, 404 as the alternative.
- ASVS 5.0.0 [V8](https://github.com/OWASP/ASVS/blob/5cf9b032440be53ce345ab3c130fda46ba1ce7a2/5.0/en/0x17-V8-Authorization.md) and [V10](https://github.com/OWASP/ASVS/blob/5cf9b032440be53ce345ab3c130fda46ba1ce7a2/5.0/en/0x19-V10-OAuth-and-OIDC.md): `8.2.3`, `8.3.2`, `8.3.3`, `10.3.2`.
- [RFC 9700 section 2.3](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.3): what a token's privileges must not exceed.
- OpenFGA [token claims](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/modeling/token-claims-contextual-tuples.mdx) and [relationship queries](https://github.com/openfga/openfga.dev/blob/389367393f23d1ef1786d14d3aaebabfcf64f5a9/docs-site/interacting/relationship-queries.mdx): access until the token expires, `ListObjects` limits.
- NestJS [authorization](https://github.com/nestjs/docs.nestjs.com/blob/35fce711143a8d88e596ded3155baf455c9ea6d9/content/security/authorization.md) and [guards](https://github.com/nestjs/docs.nestjs.com/blob/35fce711143a8d88e596ded3155baf455c9ea6d9/content/guards.md): policies, the global guard, `RolesGuard`, conditional writes.
- NestJS [agent skill](https://github.com/nestjs/agent-skills/blob/5e70f0b0b142d79a3da6004b0e6fd09fb8c260d9/plugins/nestjs/skills/nestjs-auth/SKILL.md) and its [authorization recipes](https://github.com/nestjs/agent-skills/blob/5e70f0b0b142d79a3da6004b0e6fd09fb8c260d9/plugins/nestjs/skills/nestjs-auth/references/authorization.md): versions, reading roles per request, open streams.
