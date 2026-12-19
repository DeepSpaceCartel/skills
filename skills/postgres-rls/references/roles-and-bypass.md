# Roles, grants and who bypasses RLS

## Role layout

| Role | Attributes | Job |
|---|---|---|
| `app_owner` | `NOLOGIN` | Owns the schema, tables, views and functions |
| `app_migrator` | `LOGIN`, member of `app_owner` | Runs migrations, after `SET ROLE app_owner` |
| `app_user` | `LOGIN`, member of nothing | Runs requests; only the grants it needs |
| `app_rls_reader` | `NOLOGIN BYPASSRLS` | Owns the few helper functions that must read past policies (optional) |
| `app_backup` | `LOGIN BYPASSRLS` | Runs `pg_dump` |

The layout is this pack's advice. The reasons come from the docs: only a table's owner can enable
RLS or change its policies, owners normally bypass it, and the right to act as owner is inherited by
members of the owning role. Never make `app_user` a member of `app_owner`.

```sql
-- as superuser
CREATE ROLE app_migrator LOGIN;
GRANT app_owner TO app_migrator;
CREATE ROLE app_rls_reader NOLOGIN BYPASSRLS;
GRANT USAGE ON SCHEMA app TO app_rls_reader;
```

Default privileges apply only to objects created by the role they were set for, so set them for the
owner:

```sql
-- as superuser
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_user;
```

This also opens each new table, and each new partition, before anyone has thought about its policy.
Explicit
grants per table are safer (this pack's advice). If you use default privileges, add the coverage
check in [`migrations-and-testing.md`](migrations-and-testing.md).

## Who bypasses

| Who | `ENABLE` | `ENABLE` and `FORCE` |
|---|---|---|
| Superuser | bypasses | bypasses |
| Role with `BYPASSRLS` | bypasses | bypasses |
| Table owner | bypasses | policies apply |
| Member inheriting the owner role | bypasses | policies apply |
| Role with `pg_read_all_data` | policies apply | policies apply |
| Anyone else | policies apply | policies apply |

- `BYPASSRLS` is a role attribute. In a check, being a *member* of a `BYPASSRLS` role did not bypass
  anything. A member that can `SET ROLE` to it can still become it.
- With RLS enabled and no policy that applies, the answer is deny: no rows visible, none writable.
- Policies can exist while RLS is disabled. They are then ignored, with no warning.

## What policies never cover

- **`TRUNCATE` and `REFERENCES`.** Whole-table operations. A role with `TRUNCATE` empties the table,
  including rows it cannot see. Don't grant `ALL`.
- **Constraint checks.** Unique, primary key and foreign key checks see every row. That keeps data
  correct, and it leaks existence: see [`performance-and-leaks.md`](performance-and-leaks.md).
- **Direct access to partitions.** A policy on a partitioned parent applies to queries that name the
  parent. A query that names the partition uses the partition's own settings. Grant on the parent
  only, or enable RLS and add policies on every partition.

```sql
-- as app_owner
CREATE TABLE app.events (team_id uuid, month int) PARTITION BY LIST (month);
CREATE TABLE app.events_1 PARTITION OF app.events FOR VALUES IN (1);
ALTER TABLE app.events ENABLE ROW LEVEL SECURITY, FORCE ROW LEVEL SECURITY;
GRANT SELECT ON app.events TO app_user;   -- not on app.events_1
INSERT INTO app.events_1 VALUES ('10000000-0000-0000-0000-000000000001', 1);
```

## Views

By default a view reads its tables with the **view owner's** privileges and policies. If the owner
bypasses RLS, everyone who can read the view sees every row. If the owner is subject to `FORCE` and
no policy names it, the view is empty. With `security_invoker` (PostgreSQL 15+) the caller's
privileges and policies apply, and the caller needs grants on the underlying tables too.

```sql
-- as app_owner
CREATE VIEW app.document_titles WITH (security_invoker = true) AS
  SELECT id, title FROM app.documents;
GRANT SELECT ON app.document_titles TO app_user;
```

Change an existing view with `ALTER VIEW ... SET (security_invoker = true)`.

`security_barrier` is different. It makes the view's own `WHERE` run before the caller's leaky
functions. Use it when the *view* hides rows. It doesn't choose whose policies apply.

`current_user` inside a view is always the caller, whatever `security_invoker` says.

## `row_security`, backups and bulk loads

`SET row_security = off` does **not** switch policies off. It makes a query fail if policies would
apply to it. Use it wherever partial results would be harmful: exports, backfills, reports.

```sql
-- as app_user
-- fails: query would be affected by row-level security policy for table "documents"
SET row_security = off;
SELECT count(*) FROM app.documents;
```

- **`pg_dump`** sets it to `off` itself, so a role that can't bypass gets an error, not a short
  backup. Dump with a role that bypasses. `--enable-row-security` dumps only what the role can see.
- **`COPY table TO`** applies `SELECT` policies.
- **`COPY table FROM`** is not supported when RLS applies to the role. Use `INSERT`. This affects
  restores of a dump made with `--enable-row-security`: make that dump in `INSERT` format.
- **Logical replication** raises a conflict when the subscription owner is subject to RLS on a target
  table, whatever the policies say.

## Sources

PostgreSQL at commit `0052a0b`:

- [`ddl.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ddl.sgml): row security section (bypass, default deny, whole-table operations, constraints, `row_security`); privileges (inherited ownership).
- [`ref/alter_table.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ref/alter_table.sgml): `ENABLE`, `DISABLE`, `FORCE`, `NO FORCE`.
- [`ref/create_role.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ref/create_role.sgml), [`user-manag.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/user-manag.sgml): `BYPASSRLS`, `pg_read_all_data`.
- [`ref/alter_default_privileges.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ref/alter_default_privileges.sgml): whose objects default privileges affect.
- [`ref/create_view.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ref/create_view.sgml), [`rules.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/rules.sgml): `security_invoker`, `security_barrier`.
- [`config.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/config.sgml), [`ref/pg_dump.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ref/pg_dump.sgml), [`ref/copy.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ref/copy.sgml), [`logical-replication.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/logical-replication.sgml): `row_security`, dumps, `COPY`, replication.
- [`rowsecurity.sql`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/src/test/regress/sql/rowsecurity.sql): partitions, `COPY` and owner behaviour under test.

[`release-15.sgml`](https://github.com/postgres/postgres/blob/0c3061823494481cb5e7b7a0fab9c22d54d407a5/doc/src/sgml/release-15.sgml) (`REL_15_STABLE`): `security_invoker` arrived in 15.

The `BYPASSRLS` membership row and the inherited-ownership row were observed on PostgreSQL 19.0.
