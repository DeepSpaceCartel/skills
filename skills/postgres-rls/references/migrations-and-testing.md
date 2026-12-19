# Migrations and testing

## Adding RLS to a table in use

1. Create the roles, and move the application off the owner role. While it connects as the owner,
   `ENABLE` changes nothing and `FORCE` cuts it off.
2. Make every request set its user inside a transaction, and ship that first.
3. Add the indexes the policies need.
4. In one transaction: create the policies, `ENABLE`, `FORCE`. With RLS on and no policy, the
   application sees nothing.
5. Run the checks below as the application role.

The order is this pack's advice. `ALTER TABLE` takes an `ACCESS EXCLUSIVE` lock unless its docs say
otherwise, and the row security forms don't say otherwise. Keep that transaction short.

For a new table, put `ENABLE`, `FORCE`, the policies and the grants in the migration that creates it.

## Backfills under FORCE

`FORCE` also binds the owner who runs migrations. With policies written `TO app_user`, the owner sees
no rows: an `UPDATE` reports 0 and succeeds. Make that loud, then lift `FORCE` inside the transaction:

```sql
-- as app_owner
BEGIN;
SET LOCAL row_security = off;   -- error instead of a silent partial update
ALTER TABLE app.documents NO FORCE ROW LEVEL SECURITY;
UPDATE app.documents SET title = trim(title);
ALTER TABLE app.documents FORCE ROW LEVEL SECURITY;
COMMIT;
```

The table stays locked until the commit. For a long backfill, use a separate `BYPASSRLS` role with
grants on that table only. Put `SET row_security = off` at the top of every data migration (this
pack's advice).

## Check the catalog

Run these in CI and against the deployed database. The role check must use the application's own
connection.

```sql
-- as app_user
-- 0 rows
SELECT rolname, rolsuper, rolbypassrls
FROM pg_roles
WHERE rolname = current_user AND (rolsuper OR rolbypassrls);
```

```sql
-- as app_user
-- 0 rows
-- tables whose owner this role is, or could become
SELECT c.oid::regclass
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'app' AND c.relkind IN ('r', 'p')
  AND pg_has_role(current_user, c.relowner, 'MEMBER');
```

```sql
-- as superuser
-- tables without full protection; partitions are listed too
SELECT c.oid::regclass, c.relrowsecurity, c.relforcerowsecurity, count(p.policyname) AS policies
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
LEFT JOIN pg_policies p ON p.schemaname = n.nspname AND p.tablename = c.relname
WHERE n.nspname = 'app' AND c.relkind IN ('r', 'p')
GROUP BY c.oid, c.relrowsecurity, c.relforcerowsecurity
HAVING NOT c.relrowsecurity OR NOT c.relforcerowsecurity OR count(p.policyname) = 0;
```

Keep the list of intended exceptions in the repository and fail on anything else, so a new table can't
be forgotten. A hand-written list of *protected* tables drifts: what leaves RLS off a new table also
leaves it off the list.

`row_security_active('app.documents')` tells whether policies apply to the current role right now.

## Test the behaviour

Load test data as a role that bypasses RLS. Test as the application role, through the same driver and
pooling mode as production. A superuser connection proves nothing.

For each protected table, with users A (team 1) and B (team 2):

| Check | Expected |
|---|---|
| A selects | only team 1's rows, and at least one |
| A updates or deletes B's row | 0 rows affected |
| A inserts a row for team 2 | error `42501` |
| A moves their own row to team 2 | error `42501` |
| No user set | 0 rows |
| A's request, then one without a user, same connection | 0 rows in the second |

Test the allowed cases too. A policy that denies everything passes every negative test.

```sql
-- as app_user
BEGIN;
SELECT set_config('app.user_id', '00000000-0000-0000-0000-00000000000a', true);
DO $$
BEGIN
  ASSERT (SELECT count(*) FROM app.documents) > 0, 'A sees own rows';
  ASSERT NOT EXISTS (SELECT FROM app.documents
                     WHERE team_id <> '10000000-0000-0000-0000-000000000001'), 'A sees only team 1';
  BEGIN
    INSERT INTO app.documents (team_id, title)
    VALUES ('10000000-0000-0000-0000-000000000002', 'stolen');
    RAISE EXCEPTION 'insert for team 2 was allowed';
  EXCEPTION WHEN insufficient_privilege THEN
    NULL;  -- expected: 42501
  END;
END $$;
ROLLBACK;
```

`42501` is also "permission denied" for a missing `GRANT`. Match the message `row-level security
policy` when the difference matters.

PGlite (PostgreSQL compiled to WebAssembly, an npm package) has roles and RLS, so these tests can run
in a unit-test process. Its single session can't show races or pooler behaviour: test those against a
real server and pooler.

## Versions

| Feature | Since |
|---|---|
| Row-level security | 9.5 |
| `AS RESTRICTIVE` | 10 |
| `security_invoker` views, `MERGE`, no default `CREATE` on `public` | 15 |
| `pg_dump --no-policies` | 18 |
| `INSERT ... ON CONFLICT DO SELECT` (follows `SELECT` policies; `FOR UPDATE` also `UPDATE` policies) | 19 |

Security fixes for RLS arrive in minor releases, so stay on the latest one:

| Fix | First fixed in |
|---|---|
| Cached plans survive role and membership changes (CVE-2026-14666) | 14.24, 15.19, 16.15, 17.11, 18.6 |
| Cached plans ignore the role when RLS is below the top level of a query (CVE-2024-10976) | 14.14, 15.9, 16.5, 17.1 |
| `MERGE` doesn't enforce `UPDATE` and `SELECT` policies (CVE-2023-39418) | 15.4 |

## Sources

PostgreSQL at commit `0052a0b`:

- [`ddl.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ddl.sgml), [`config.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/config.sgml): default deny, `row_security`.
- [`ref/alter_table.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ref/alter_table.sgml): `FORCE`, lock level.
- [`catalogs.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/catalogs.sgml), [`system-views.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/system-views.sgml), [`func/func-info.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/func/func-info.sgml): `relrowsecurity`, `pg_policies`, `pg_has_role`, `row_security_active`.

PostgreSQL release notes, on their stable branches:

- [9.5](https://github.com/postgres/postgres/blob/5b40ce749c6fed49772458fca0fda633ae390b08/doc/src/sgml/release-9.5.sgml): RLS. [10](https://github.com/postgres/postgres/blob/f4e8f137bfb08a664c8288824c1e36b5143ac875/doc/src/sgml/release-10.sgml): restrictive policies.
- [14](https://github.com/postgres/postgres/blob/853b35f35b1c3e5b80d392568659662632e7eba8/doc/src/sgml/release-14.sgml), [15](https://github.com/postgres/postgres/blob/0c3061823494481cb5e7b7a0fab9c22d54d407a5/doc/src/sgml/release-15.sgml), [16](https://github.com/postgres/postgres/blob/c861eabcd2f3d9d07d6948476808c832ab8c93ca/doc/src/sgml/release-16.sgml), [17](https://github.com/postgres/postgres/blob/74523aec0df9fa0bbe53d421fa5d56ea7fda0cf7/doc/src/sgml/release-17.sgml), [18](https://github.com/postgres/postgres/blob/0c7f4f62c144d6ec9ffc796657fb9133bff78d2e/doc/src/sgml/release-18.sgml), [19](https://github.com/postgres/postgres/blob/453e5b385f798cf544ea63780f6696212bedef43/doc/src/sgml/release-19.sgml): features and security fixes above.

OWASP (CC BY-SA 4.0): [Multi-Tenant Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.md): testing through the request role, coverage discovery, connection reuse.

Drizzle: [`pg/connect-pglite.mdx`](https://github.com/drizzle-team/drizzle-orm-docs/blob/c4b805d1f07e19ae55a3f2a13fbe219f65ee6818/src/content/docs/pg/connect-pglite.mdx): what PGlite is.
