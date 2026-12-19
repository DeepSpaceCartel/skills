# Writing policies

```
CREATE POLICY name ON table
  [AS {PERMISSIVE | RESTRICTIVE}]
  [FOR {ALL | SELECT | INSERT | UPDATE | DELETE}]
  [TO role, ...]
  [USING (expr)] [WITH CHECK (expr)]
```

Defaults: permissive, `ALL` commands, `PUBLIC`. Always write `TO` and name the role.
Expressions can't use aggregates or window functions directly.

## Which policy applies when

| Command | `SELECT` policy | `INSERT` policy | `UPDATE` policy | `DELETE` policy |
|---|---|---|---|---|
| `SELECT`, `COPY TO` | filters | | | |
| `SELECT ... FOR UPDATE/SHARE` | filters | | `USING` filters | |
| `INSERT` | checks the new row, if it must be read (`RETURNING`) | `WITH CHECK` | | |
| `UPDATE` | filters old and checks new, if columns are read (`WHERE`, `RETURNING`) | | `USING` filters, `WITH CHECK` checks | |
| `DELETE` | filters, if columns are read | | | `USING` filters |
| `INSERT ... ON CONFLICT DO UPDATE` | checks existing and new rows | `WITH CHECK`, conflict or not | both check, with errors | |

"Filters" means the row is skipped silently. "Checks" means an error aborts the command. An `ALL`
policy counts in every column.

Consequences people miss:

- An `UPDATE` or `DELETE` with a `WHERE` clause needs a passing `SELECT` policy as well.
- `SELECT` and `DELETE` policies take only `USING`; `INSERT` policies take only `WITH CHECK`.
- An upsert raises an error where a plain `UPDATE` would skip the row.
- `WITH CHECK` runs after `BEFORE` triggers and before other constraints.
- `MERGE` has no policy of its own. It uses the policies of each action it performs, and rows its
  `UPDATE` or `DELETE` actions may not touch raise errors.

`WITH CHECK` sees only the new row. It can't compare it with the old one, so it can't express "this
column must not change". Use column privileges (`GRANT UPDATE (title) ON ...`) for that (this pack's
advice; the docs' `passwd` example limits columns the same way).

## Combining policies

For one command: all restrictive policies must pass, and at least one permissive policy must pass.
When a command needs two kinds (say `SELECT` and `UPDATE`), both groups must pass.

Use permissive policies for each way to gain access, and restrictive ones for a condition nobody may
skip:

```sql
-- as app_owner
ALTER TABLE app.documents ADD COLUMN archived boolean NOT NULL DEFAULT false;

CREATE POLICY archived_is_read_only ON app.documents
  AS RESTRICTIVE FOR UPDATE TO app_user
  USING (NOT archived);
```

Policies on a busy table are easier to review as one per command than as one `ALL` plus exceptions,
because a broad permissive policy silently widens every narrow one (this pack's advice).

## Policies over membership tables

A policy runs with the privileges of the user running the query, and the tables it reads apply their
own policies. So in the main example `app_user` needs `SELECT` on `team_members`, and the policy
there must show it at least its own rows.

Trouble starts when people should see their teammates. The obvious policy reads its own table:

```sql
-- as app_owner
CREATE POLICY teammates ON app.team_members
  FOR SELECT TO app_user
  USING (team_id IN (SELECT m.team_id FROM app.team_members m
                     WHERE m.user_id = (SELECT app.current_user_id())));
```

```sql
-- as app_user
-- fails: infinite recursion detected in policy for relation "team_members"
SELECT * FROM app.team_members;
```

The same happens when two tables' policies read each other, directly or through views.

### Break the loop with a SECURITY DEFINER function

Such a function runs with its owner's privileges, so its owner must bypass RLS on the table it reads:

| Function owner | What happens |
|---|---|
| Table owner, no `FORCE` | Works: the owner bypasses |
| Table owner, `FORCE`, policies only `TO app_user` | Returns nothing: no policy applies to the owner |
| Table owner, `FORCE`, policy `TO PUBLIC` calling the function | Calls itself endlessly |
| A `NOLOGIN BYPASSRLS` role with `SELECT` on that table | Works, and `FORCE` can stay |

```sql
-- as superuser
BEGIN;
DROP POLICY teammates ON app.team_members;
GRANT SELECT ON app.team_members TO app_rls_reader;

CREATE FUNCTION app.my_team_ids() RETURNS SETOF uuid
  LANGUAGE sql STABLE SECURITY DEFINER
  SET search_path = app, pg_temp
  AS $$ SELECT m.team_id FROM app.team_members m
        WHERE m.user_id = app.current_user_id() $$;
ALTER FUNCTION app.my_team_ids() OWNER TO app_rls_reader;
REVOKE ALL ON FUNCTION app.my_team_ids() FROM PUBLIC;
GRANT EXECUTE ON FUNCTION app.my_team_ids() TO app_user;

CREATE POLICY teammates ON app.team_members
  FOR SELECT TO app_user
  USING (team_id IN (SELECT app.my_team_ids()));
COMMIT;
```

Rules for these functions:

1. **Fix `search_path`: trusted schemas first, `pg_temp` last.** The temporary schema is searched
   first by default and most roles can write to it. Leave `pg_temp` out and a caller can create a
   temporary `team_members` that the function reads instead. Schema-qualify names as well.
2. **No untrusted `CREATE`** on any schema in that path. Databases upgraded from PostgreSQL 14 or
   earlier still let everyone create objects in `public`: `REVOKE CREATE ON SCHEMA public FROM PUBLIC`.
3. **Revoke `EXECUTE` from `PUBLIC`** in the same transaction that creates the function. New
   functions are executable by everyone.
4. **Take no user id as an argument.** Read it from the setting, so a caller can't ask about somebody
   else (this pack's advice).
5. Keep it small: it is code that skips your second lock.

## The documented race

A policy that reads another table can use a slightly old answer. The docs' case: in one transaction
an administrator lowers a user's level and then edits a row to hide it. If that user is already
waiting on the row with `SELECT ... FOR UPDATE` in `READ COMMITTED`, they get the **new** row
contents, judged by their **old** level.

Ways out the docs name:

- use `SELECT ... FOR SHARE` in the policy's subquery. It needs `UPDATE` privilege on that table, or
  a security definer function, and adds row locks;
- take an `ACCESS EXCLUSIVE` lock on the permission table when changing it, if changes are rare;
- commit the permission change, wait for older transactions to end, then write the sensitive data.

Policies that use only values in the row itself don't have this problem, and they are the fastest.

## Changing a policy

`ALTER POLICY` can change the roles and the two expressions. To change the command or the
permissive/restrictive kind, drop and create it again, in one transaction.

## Sources

PostgreSQL at commit `0052a0b`:

- [`ref/create_policy.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ref/create_policy.sgml): syntax, defaults, the per-command table, combining rules, `MERGE`, caller's rights.
- [`ddl.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ddl.sgml): the race and its remedies, simple policies, column grants, `CREATE` on `public`.
- [`ref/alter_policy.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ref/alter_policy.sgml): what can be altered.
- [`ref/create_function.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ref/create_function.sgml): writing `SECURITY DEFINER` functions safely.
- [`rowsecurity.sql`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/src/test/regress/sql/rowsecurity.sql): direct and mutual recursion, `RETURNING`, upserts.

The function-owner table was observed on PostgreSQL 19.0.
