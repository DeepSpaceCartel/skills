# Audit log and attack tests

## What to record

| Event | Why |
|---|---|
| Every refusal, with the rule that refused | Required from level 2 (`v5.0.0-16.3.2`); repeated refusals can show probing |
| Membership, role and grant changes: who, whom, from, to | Explains later why someone had access |
| Invitation sent, accepted, revoked, refused; record claimed | These create access |
| Everything staff and administrators do | Their access is the widest |
| Reads of sensitive data, and every allowed decision | Level 3 of `v5.0.0-16.3.2`; also useful when an owner asks who looked |
| Exports | Data leaves your control there |

Each entry answers when, where, who and what: time in UTC, request id, the acting person, the organization they acted for, the action,
the object's type and id, the result, the reason. Take person and organization from the verified context,
not from the request's own claims. If a service or staff member acts for someone, record both.

- Leave out secrets, tokens, invitation links and the data itself. Log that a document was read, not its text.
- Encode values (JSON does this), so nobody can forge a line with a line break (`v5.0.0-16.4.1`).
- Make the table append-only with database permissions. The application's role may insert, not update or delete.
- The log needs access rules too. An organization's admin reads their own organization's entries, never everyone's.
- Audit trails and security logs serve different purposes. OWASP says they often should be kept apart.
- Write the audit entry of a grant or role change in the same transaction as the change, so neither exists alone (this pack's advice).
- `can()` returning false to hide a button isn't a refusal. Log the attempt, not the rendering.

Alert on bursts of refusals from one caller, on any cross-tenant attempt, and on failures of the check itself.

## The matrix

List every route against every kind of caller, with the expected answer, in a file the tests read. OWASP recommends a machine-readable matrix.
It is also the document from rule 1, so documentation and tests can't drift apart.

Kinds of caller for owner, organization and grant (this pack's selection):

| Caller | Finds |
|---|---|
| Nobody | Routes without authentication |
| The owner | Rules that are too strict |
| Another person, same kind of account | Object checks that are missing (IDOR) |
| Organization member, sufficient role, active grant | Too strict again |
| The same, with a lower role | Upward escalation |
| Member, grant pending, ended or expired | Checks that only test that a row exists |
| Former member, token still valid | Roles read from the token |
| Member of another organization, naming the first one in the request | Trusted client input |
| Right person, token without the scope | Scope not enforced |

```ts
// matrix.test.ts
import assert from 'node:assert/strict';
import { test } from 'node:test';
import type { Action, Caller, Facts, Grant, Membership } from './decide.ts';
import { openDocument, type Store } from './respond.ts';

const now = new Date('2026-01-01T00:00:00Z');
const all: Action[] = ['document:read', 'document:update', 'document:delete'];
const doc = { id: 'd1', ownerId: 'alice' };
const as = (userId: string, scopes: string[] = all): Caller => ({ userId, scopes: new Set(scopes) });

const member = (over: Partial<Membership> = {}): Membership =>
  ({ userId: 'bo', orgId: 'northwind', role: 'editor', status: 'active', ...over });
const grant = (over: Partial<Grant> = {}): Grant =>
  ({ ownerId: 'alice', orgId: 'northwind', actions: new Set<Action>(['document:read', 'document:update']),
     status: 'active', expiresAt: null, ...over });

// what each kind of caller gets for read, update, delete
interface Row { who: string; caller: Caller | null; org?: string; facts: Facts; expect: [number, number, number] }
const none: Facts = { membership: null, grant: null };
const rows: Row[] = [
  { who: 'nobody', caller: null, facts: none, expect: [401, 401, 401] },
  { who: 'owner', caller: as('alice'), facts: none, expect: [200, 200, 200] },
  { who: 'another person', caller: as('mallory'), facts: none, expect: [404, 404, 404] },
  { who: 'editor, active grant', caller: as('bo'), org: 'northwind', facts: { membership: member(), grant: grant() }, expect: [200, 200, 403] },
  { who: 'viewer, active grant', caller: as('bo'), org: 'northwind', facts: { membership: member({ role: 'viewer' }), grant: grant() }, expect: [200, 403, 403] },
  { who: 'admin, read-only grant', caller: as('bo'), org: 'northwind', facts: { membership: member({ role: 'admin' }), grant: grant({ actions: new Set<Action>(['document:read']) }) }, expect: [200, 403, 403] },
  { who: 'pending grant', caller: as('bo'), org: 'northwind', facts: { membership: member(), grant: grant({ status: 'pending' }) }, expect: [404, 404, 404] },
  { who: 'ended grant', caller: as('bo'), org: 'northwind', facts: { membership: member(), grant: grant({ status: 'ended' }) }, expect: [404, 404, 404] },
  { who: 'expired grant', caller: as('bo'), org: 'northwind', facts: { membership: member(), grant: grant({ expiresAt: now }) }, expect: [404, 404, 404] },
  { who: 'former member', caller: as('bo'), org: 'northwind', facts: { membership: member({ status: 'ended' }), grant: grant() }, expect: [404, 404, 404] },
  { who: 'outsider naming northwind', caller: as('mallory'), org: 'northwind', facts: { membership: member(), grant: grant() }, expect: [404, 404, 404] },
  { who: 'editor of another organization', caller: as('bo'), org: 'contoso', facts: { membership: member({ orgId: 'contoso' }), grant: grant() }, expect: [404, 404, 404] },
  { who: 'owner, read-only token', caller: as('alice', ['document:read']), facts: none, expect: [200, 403, 403] },
];

for (const row of rows) {
  all.forEach((action, i) => {
    test(`${row.who}: ${action} -> ${row.expect[i]}`, async () => {
      const store: Store = { findDoc: async () => doc, loadFacts: async () => row.facts };
      const result = await openDocument(store, row.caller, row.org ?? null, doc.id, action, now);
      assert.equal(result.status, row.expect[i]);
    });
  });
}

test('a hidden document looks like a missing one', async () => {
  const hidden: Store = { findDoc: async () => doc, loadFacts: async () => none };
  const missing: Store = { findDoc: async () => null, loadFacts: async () => none };
  const ask = (s: Store) => openDocument(s, as('mallory'), null, 'd1', 'document:read', now);
  assert.deepEqual(await ask(hidden), await ask(missing));
});

test('a failing lookup never allows', async () => {
  const broken: Store = { findDoc: async () => doc, loadFacts: async () => { throw new Error('db down'); } };
  await assert.rejects(openDocument(broken, as('bo'), 'northwind', 'd1', 'document:read', now));
});
```

This tests the rules fast. It can't find a route that never calls them, so run the same table over HTTP as well, with real tokens and two
seeded organizations.

## Over HTTP

- **Replay.** Create an object as one person and take its id. As another, try read, update, delete and export.
- **Broad reads.** Seed one organization and read every list, search and count as the other. One leaked id is a failure.
- **Withdraw, then repeat.** Make a request that works, end the grant or membership, and send it again with the *same token*. It must fail.
- **Vertical.** Call every admin route with every lower role and with nobody.
- **Missing scope.** Use a valid token without the scope. A rejected invalid token proves nothing about scopes.
- **Coverage.** Compare the application's list of routes with the matrix, and fail when a route isn't in it. Otherwise a new route is
  untested until someone remembers (this pack's advice, after OWASP's rule to derive the table list from the schema).
- **Same path as production.** Test with the database role the application uses. An owner or superuser connection can hide or invent failures.
- **Required check.** Run it on every pull request and block the merge when it fails.

Check the content as well as the status. A 200 with an empty list is right for a list route, and a 200 with someone else's row isn't.

## Sources

- OWASP [Authorization Testing Automation](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Authorization_Testing_Automation_Cheat_Sheet.md) and [Regression Testing](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Authorization_Regression_Testing_Cheat_Sheet.md): the matrix, replay, vertical and tenant tests, missing scopes, required check.
- OWASP [IDOR Prevention](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.md): two users, every operation.
- OWASP [Multi-Tenant Security](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.md): tenant in audit events, who may read them, append-only storage, derived coverage, testing as the request role.
- OWASP [Policy and Data Distribution](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Authorization_Policy_And_Data_Distribution_Cheat_Sheet.md): exercising revocation and unavailable sources.
- OWASP [Logging](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Logging_Cheat_Sheet.md) and [Logging Vocabulary](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Logging_Vocabulary_Cheat_Sheet.md): which events, when/where/who/what, what to leave out, keeping trails apart.
- ASVS 5.0.0 [V16](https://github.com/OWASP/ASVS/blob/5cf9b032440be53ce345ab3c130fda46ba1ce7a2/5.0/en/0x25-V16-Security-Logging-and-Error-Handling.md): `16.2.1`, `16.2.2`, `16.3.2`, `16.4.1`, `16.4.2`.
- NestJS [authorization](https://github.com/nestjs/docs.nestjs.com/blob/35fce711143a8d88e596ded3155baf455c9ea6d9/content/security/authorization.md): denial events; `can()` returning false isn't one.
