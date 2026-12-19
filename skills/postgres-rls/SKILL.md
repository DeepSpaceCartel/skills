---
name: postgres-rls
description: Row-level security (RLS) on plain PostgreSQL as a second lock behind application checks - project-agnostic. Covers ENABLE and FORCE, who bypasses policies (superusers, BYPASSRLS, owners), separate owner, migration and application roles, USING and WITH CHECK per command, permissive and restrictive policies, default deny, passing the current user with set_config inside a transaction, PgBouncer transaction pooling, policies over membership tables, recursion and SECURITY DEFINER functions, indexes, leakproof operators, side channels, views, partitions, COPY and pg_dump, migrations, Drizzle policies, testing. Use when adding tenant or per-user isolation in the database, writing or reviewing a CREATE POLICY, debugging missing or leaked rows, "infinite recursion detected in policy" or a slow policy, or setting up database roles for a multi-tenant app. Not for deciding who may do what (see access-control), verifying tokens (see oauth-oidc), or schema migration strategy in general (see engineering-practices).
---

# PostgreSQL row-level security

A policy is a Boolean expression PostgreSQL adds to every query on a table. If application code
forgets its `WHERE team_id = ...`, the database still returns only the allowed rows.

Treat it as the **second lock**. The application decides first and gives a clear answer; RLS limits
the damage of a missed check. Who may do what is a separate design: see
[`access-control`](../access-control/SKILL.md).

## Rules

1. **Connect the application as a role that cannot bypass RLS.** Superusers and `BYPASSRLS` roles
   always bypass it. Table owners do too, and so do members that inherit the owner's privileges.
   Use one role that owns tables and another that runs requests.
2. **`ENABLE` and `FORCE` on every protected table.** `ENABLE` alone does not bind the owner.
   `FORCE` does. Neither binds a superuser or `BYPASSRLS`.
3. **Policies don't replace `GRANT`.** A role needs both. Grant only the commands it uses, and never
   `TRUNCATE` or `REFERENCES`: those act on the whole table and ignore policies.
4. **Set the user per transaction, as a bound parameter:**
   `SELECT set_config('app.user_id', $1, true)`. A plain `SET` outlives the transaction, so the next
   request on the same connection inherits the last user.
5. **Fail closed.** Read the setting through `nullif(current_setting('app.user_id', true), '')`.
   A missing user becomes `NULL`, the comparison is not true, and no row passes.
6. **Write `WITH CHECK` for writes.** `USING` filters rows that exist; `WITH CHECK` judges the row
   about to be stored. If you omit it on `ALL` or `UPDATE`, `USING` is reused.
7. **Expect silence, not errors.** A row hidden by `USING` is skipped: `UPDATE` reports 0 rows. Only
   `WITH CHECK` raises. Check row counts in the application and answer "not found".
8. **Permissive policies add access (`OR`), restrictive ones remove it (`AND`).** Restrictive
   policies alone allow nothing.
9. **Never let a policy read its own table directly.** It recurses. Use a `SECURITY DEFINER`
   function with a fixed `search_path`.
10. **Index the columns policies use, and wrap function calls in `(SELECT ...)`** so they run once
    per query, not once per row.
11. **Create views with `security_invoker = true`** (PostgreSQL 15+). Otherwise the view owner's
    policies apply, which often means none.
12. **Test as the real application role**, with two users, over a reused connection.

## Worked example

Teams own documents. A person sees and edits documents of teams they belong to.

```sql
-- as superuser
CREATE ROLE app_owner NOLOGIN;
CREATE ROLE app_user LOGIN;           -- the application connects as this
CREATE SCHEMA app AUTHORIZATION app_owner;
GRANT USAGE ON SCHEMA app TO app_user;
```

```sql
-- as app_owner
CREATE TABLE app.team_members (
  team_id uuid NOT NULL,
  user_id uuid NOT NULL,
  PRIMARY KEY (user_id, team_id)
);
CREATE TABLE app.documents (
  id      uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  team_id uuid NOT NULL,
  title   text NOT NULL
);
CREATE INDEX ON app.documents (team_id);

ALTER TABLE app.team_members ENABLE ROW LEVEL SECURITY, FORCE ROW LEVEL SECURITY;
ALTER TABLE app.documents    ENABLE ROW LEVEL SECURITY, FORCE ROW LEVEL SECURITY;

CREATE FUNCTION app.current_user_id() RETURNS uuid
  LANGUAGE sql STABLE
  AS $$ SELECT nullif(current_setting('app.user_id', true), '')::uuid $$;

CREATE POLICY own_memberships ON app.team_members
  FOR SELECT TO app_user
  USING (user_id = (SELECT app.current_user_id()));

CREATE POLICY team_documents ON app.documents
  TO app_user
  USING (team_id IN (SELECT m.team_id FROM app.team_members m
                     WHERE m.user_id = (SELECT app.current_user_id())))
  WITH CHECK (team_id IN (SELECT m.team_id FROM app.team_members m
                          WHERE m.user_id = (SELECT app.current_user_id())));

GRANT SELECT ON app.team_members TO app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON app.documents TO app_user;
```

Every request is one transaction:

```sql
-- as app_user
BEGIN;
SELECT set_config('app.user_id', '00000000-0000-0000-0000-00000000000a', true);
SELECT id, title FROM app.documents;
COMMIT;
```

After `COMMIT` the setting is gone, and the same `SELECT` returns no rows. `app_user` can read only
its own memberships, which is all the `documents` policy needs, so nothing recurses.

Limit of this design: any SQL that runs as `app_user` can also call `set_config`. It protects
against a forgotten filter, not against an attacker who can run arbitrary SQL, so parameterized
queries still matter (this pack's advice).

## Common mistakes

| Symptom | Cause |
|---|---|
| Policies exist but every row is visible | RLS not enabled, or the role is the owner, a superuser or `BYPASSRLS` |
| No rows at all | No permissive policy for this role and command, or the user was set outside the transaction |
| `invalid input syntax for type uuid: ""` | After a `set_config(..., true)` the setting falls back to an empty string, not `NULL`; use `nullif` |
| `INSERT ... RETURNING` fails but plain `INSERT` works | The new row doesn't pass the `SELECT` policy |
| A data migration updates 0 rows | `FORCE` applies to the owner running it |
| Wrong user's rows, sometimes | Plain `SET` with a connection pool |
| Rows leak through a partition | Policies on the parent don't cover direct access to a partition |
| `COPY FROM` refuses | It isn't supported on tables with RLS; use `INSERT` |

## Where to look

| File | Covers |
|---|---|
| [`references/roles-and-bypass.md`](references/roles-and-bypass.md) | Role layout, grants, who bypasses, `FORCE`, partitions, views, `COPY`, `pg_dump`, replication |
| [`references/policies.md`](references/policies.md) | Which policy applies to which command, combining policies, membership tables, recursion, `SECURITY DEFINER`, the documented race |
| [`references/request-context.md`](references/request-context.md) | `set_config`, failing closed, PgBouncer modes, the Drizzle transaction wrapper and policy definitions |
| [`references/performance-and-leaks.md`](references/performance-and-leaks.md) | Indexes, one call per query, leakproof operators, reading `EXPLAIN`, side channels |
| [`references/migrations-and-testing.md`](references/migrations-and-testing.md) | Rolling RLS out, backfills, catalog checks, a test script, versions and security fixes |

## Related

- [`access-control`](../access-control/SKILL.md): the model the policies enforce.
- [`oauth-oidc`](../oauth-oidc/SKILL.md): where a verified user id comes from.
- [`owasp-asvs`](../owasp-asvs/SKILL.md): verification requirements for authorization.
- [`data-integrity`](../data-integrity/SKILL.md): backups and restores.
- [`engineering-practices`](../engineering-practices/SKILL.md): changing a live schema safely.

Written 2026-12-18 against the PostgreSQL development docs (version 20 in progress), checked on
PostgreSQL 19.0; PgBouncer 1.26.2; Drizzle ORM 1.0.0-rc.6 docs. Where a feature needs a minimum
version, the text says so.
