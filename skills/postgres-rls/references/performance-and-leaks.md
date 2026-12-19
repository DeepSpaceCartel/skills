# Performance and side channels

## Make the policy cheap

The policy runs on every query, so it is part of every query's plan.

1. **Compare columns of the row itself when you can.** The docs call this the simplest and fastest
   case. It is worth storing `team_id` on child tables so each policy needs no join (this pack's
   advice).
2. **Index those columns**, and the membership table by user first: `(user_id, team_id)`.
3. **Call functions once, inside `(SELECT ...)`.** A sub-select that uses nothing from the outer row
   and returns one value can become an *initplan*, which runs once per query. Mark the function
   `STABLE`: the default, `VOLATILE`, is re-evaluated at every row where its value is needed.
4. **Ask "which teams are mine?", not "is this row mine?"** A function that takes a column of the row
   must run for every row.

Measured on PostgreSQL 19.0: 20,000 rows, 80 to 100 of them allowed, a `plpgsql` function that counts
its calls.

| Policy expression | Function calls | Plan |
|---|---|---|
| `is_member(team_id)` | 20,000 | sequential scan |
| `owner_id = uid()`, no index on `owner_id` | 20,001 | sequential scan |
| `owner_id = (SELECT uid())`, no index | 1 | sequential scan, initplan |
| `owner_id = (SELECT uid())`, indexed | 1 | index scan |
| `team_id IN (SELECT my_team_ids())` | 1 | sequential scan, hashed subplan |
| `team_id = ANY (ARRAY(SELECT my_team_ids()))` | 1 | index scan |

The last two give the same rows. `IN (SELECT ...)` in a policy became a filter over the whole table,
while the array form could use the index on `team_id`. Try the array form when a policy on a large
table won't use its index, and compare plans on your own data (this pack's advice).

```sql
-- as app_owner
ALTER POLICY team_documents ON app.documents
  USING (team_id = ANY (ARRAY(SELECT app.my_team_ids())))
  WITH CHECK (team_id = ANY (ARRAY(SELECT app.my_team_ids())));
```

## Leakproof operators

PostgreSQL runs the policy before conditions from the query, so a user's function never sees a hidden
row. Only functions marked `LEAKPROOF` may run earlier. The cost: an index can't serve a `WHERE`
operator that isn't leakproof, if the table has policies that apply to you.

On PostgreSQL 19.0, with an index on each expression and RLS active:

| Condition | Index used |
|---|---|
| `id = 77`, `title = 'x'` | yes |
| `title LIKE 'x%'` | no; yes for a role that bypasses RLS |
| `lower(title) = 'x'` | no; yes for a role that bypasses RLS |

Equality on `integer`, `bigint`, `text`, `date` and `timestamptz` was leakproof there. `LIKE`,
`lower`, `numeric` and enum equality, array and `jsonb` containment and full-text match were not. Look
yours up:

```sql
-- as app_user
SELECT o.oid::regoperator AS operator, p.proleakproof
FROM pg_operator o JOIN pg_proc p ON p.oid = o.oprcode
WHERE o.oprname = '~~';
```

In `psql`, `\dAo+` lists operators per operator family; it shows the leakproof flag since 18.

When a search needs such an operator, let the policy's own index narrow the rows first: an index
starting with `team_id` keeps the remaining filter small (this pack's advice). Don't mark a function
`LEAKPROOF` to make it fast. The mark is a promise that it reveals nothing about its arguments, error
messages included, and the planner trusts it.

Planner statistics follow the same rule: with a non-leakproof operator on data you may not read, the
planner falls back to default estimates.

## Reading EXPLAIN

Run it **as the application role, with the user set**. As a superuser you see a different query.

```sql
-- as app_user
BEGIN;
SELECT set_config('app.user_id', '00000000-0000-0000-0000-00000000000a', true);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF) SELECT * FROM app.documents WHERE title = 'a1';
COMMIT;
```

- `InitPlan`: ran once. Good.
- A function name with a column argument in `Filter`: runs per row. Bad on large tables.
- `Index Cond` with the policy column: the policy narrows the scan.
- Your own condition in `Filter` although an index exists: probably not leakproof.

## Side channels

Policies hide row contents. They don't hide every trace.

| Channel | What leaks | What to do |
|---|---|---|
| Unique or primary key | "Duplicate key" proves a hidden value exists | Generated keys; include the tenant: `UNIQUE (team_id, slug)` (this pack's advice) |
| Foreign key | An insert that succeeds proves the hidden row exists | Check that the user can see the parent, as below |
| `EXPLAIN`, query time | Hints about how many hidden rows exist and their common values | The docs: if this matters, probably grant no access to the data at all |
| Error messages of functions | Arguments, if a leaky function is marked leakproof | Don't mark it |

Policies are checked before constraints, so this gives the same error for a hidden and a missing
parent:

```sql
-- as app_owner
CREATE TABLE app.projects (
  id      uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  team_id uuid NOT NULL,
  slug    text NOT NULL,
  UNIQUE (team_id, slug)
);
ALTER TABLE app.projects ENABLE ROW LEVEL SECURITY, FORCE ROW LEVEL SECURITY;
CREATE POLICY team_projects ON app.projects
  TO app_user USING (team_id IN (SELECT app.my_team_ids()));
GRANT SELECT, INSERT ON app.projects TO app_user;

ALTER TABLE app.documents ADD COLUMN project_id uuid REFERENCES app.projects;
CREATE POLICY project_visible ON app.documents
  AS RESTRICTIVE FOR INSERT TO app_user
  WITH CHECK (project_id IS NULL
              OR EXISTS (SELECT FROM app.projects p WHERE p.id = project_id));
```

```sql
-- as app_user
-- fails: violates row-level security policy "project_visible"
BEGIN;
SELECT set_config('app.user_id', '00000000-0000-0000-0000-00000000000a', true);
INSERT INTO app.documents (team_id, title, project_id)
VALUES ('10000000-0000-0000-0000-000000000001', 'x', '20000000-0000-0000-0000-000000000099');
COMMIT;
```

Add the same check for `UPDATE` if users may change `project_id`.

## Sources

PostgreSQL at commit `0052a0b`:

- [`ddl.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ddl.sgml): row-local policies are fastest; leakproof exception; referential covert channels.
- [`perform.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/perform.sgml): initplans run once. [`xfunc.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/xfunc.sgml): `STABLE` and `VOLATILE`.
- [`rules.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/rules.sgml): index scans need leakproof operators; `EXPLAIN` and timing as covert channels.
- [`ref/create_function.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ref/create_function.sgml), [`planstats.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/planstats.sgml): meaning of `LEAKPROOF`, statistics.
- [`ref/create_policy.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ref/create_policy.sgml): existence leaks, checks run before constraints, generated keys.
- [`release-18.sgml`](https://github.com/postgres/postgres/blob/0c7f4f62c144d6ec9ffc796657fb9133bff78d2e/doc/src/sgml/release-18.sgml) (`REL_18_STABLE`): leakproof flag in `psql`.

Both measurement tables come from runs on PostgreSQL 19.0, not from the docs.
