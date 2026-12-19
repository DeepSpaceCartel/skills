# Telling the database who is asking

One database role serves all users, so policies need the current user from somewhere. PostgreSQL
accepts a value for any two-part parameter name, such as `app.user_id`, without declaring it.

The value must come from a verified session or token on the server, never straight from the request.

## The pattern

```sql
-- as app_user
BEGIN;
SELECT set_config('app.user_id', '00000000-0000-0000-0000-00000000000a', true);
SELECT count(*) FROM app.documents;
COMMIT;
```

- `set_config(name, value, true)` does what `SET LOCAL` does: the value lasts until the transaction
  ends, committed or not. It is a function, so drivers can bind the value as a parameter.
- All queries for the request go inside that transaction. In autocommit mode each statement is its
  own transaction, so the setting is gone before the next query. `SET LOCAL` outside a transaction
  only warns.
- Rolling back to a savepoint taken before the call undoes the setting.

## Fail closed

What `current_setting` returned when no user was set:

| Expression | Never set in this session | After an earlier local `set_config` |
|---|---|---|
| `current_setting('app.user_id')` | error | empty string |
| `current_setting('app.user_id', true)` | `NULL` | empty string |
| `nullif(current_setting('app.user_id', true), '')` | `NULL` | `NULL` |

On a pooled connection the third column is normal. Two safe choices:

- **Quiet:** the `nullif` form. `NULL` never equals anything, so no rows pass.
- **Loud:** `current_setting('app.user_id')::uuid`. It errors in both cases, because an empty string
  is no uuid. OWASP's cheat sheet uses this form. With a `text` id there is no cast to fail, and the
  empty string is compared as a value.

Never write a policy that allows access when the setting is missing. For trusted jobs, use a separate
role with its own policy.

## Why plain SET is dangerous

`SET app.user_id = ...` (or `set_config(..., false)`), once committed, lasts until the session ends.
A pool gives that session to someone else:

```sql
-- as app_user
BEGIN; SET app.user_id = '00000000-0000-0000-0000-00000000000a'; COMMIT;
-- a later request on the same connection that forgot to set a user:
SELECT count(*) FROM app.documents;   -- counts the previous user's documents
RESET app.user_id;
```

This holds for a pool inside the application as well as for PgBouncer.

## PgBouncer

| Mode | A server connection goes back | Use with this pattern |
|---|---|---|
| `session` (default) | when the client disconnects | Works. `server_reset_query` (`DISCARD ALL`) cleans up in between |
| `transaction` | when the transaction ends | Works, because everything is transaction-local |
| `statement` | after each query | Doesn't work: multi-statement transactions are disallowed |

In transaction mode:

- `SET`/`RESET`, `LISTEN`, `WITH HOLD` cursors, SQL `PREPARE`/`DEALLOCATE`, `LOAD`, session advisory
  locks and temporary tables that outlive a transaction are listed as never working.
- `server_reset_query` isn't run. `server_reset_query_always` forces it, but the docs call that a
  workaround for broken setups.
- `track_extra_parameters` won't rescue a custom setting. PgBouncer learns of a `SET` only for
  parameters PostgreSQL reports to the client. For others, the docs say changes leak to other clients
  sharing the connection.
- Protocol-level prepared statements work when `max_prepared_statements` isn't 0.

Keep PgBouncer patched. Before 1.26.2, transaction and statement pooling could send the rest of a
large packet to another user's connection, which let a client run SQL as someone else
(CVE-2026-145683).

## Drizzle

Wrap `db.transaction` once and make it the only way request code reaches the database:

```ts
import { sql } from 'drizzle-orm';
import { drizzle } from 'drizzle-orm/postgres/pglite'; // or your driver's import

type Db = ReturnType<typeof drizzle>;
type Tx = Parameters<Parameters<Db['transaction']>[0]>[0];

export function withUser<T>(db: Db, userId: string, work: (tx: Tx) => Promise<T>): Promise<T> {
  return db.transaction(async (tx) => {
    await tx.execute(sql`SELECT set_config('app.user_id', ${userId}, true)`);
    return work(tx);
  });
}
```

- `${userId}` in the `sql` template becomes a bound parameter. `sql.raw()` inserts text unescaped, so
  never use it for the user id.
- Use `tx` inside, never the outer `db`: that query would run outside the transaction, with no user.
- A nested `tx.transaction()` is a savepoint and keeps the setting.

Policies live next to the table (Drizzle 1.0 release candidates):

```ts
import { sql } from 'drizzle-orm';
import { index, integer, pgPolicy, pgRole, pgTable, text, uuid } from 'drizzle-orm/pg-core';

export const appUser = pgRole('app_user').existing(); // created by an operator, not by drizzle-kit
const currentUserId = sql`(SELECT nullif(current_setting('app.user_id', true), '')::uuid)`;

export const notes = pgTable.withRLS('notes', {
  id: integer().primaryKey().generatedAlwaysAsIdentity(),
  ownerId: uuid('owner_id').notNull(),
  body: text().notNull(),
}, (t) => [
  index().on(t.ownerId),
  pgPolicy('own_notes', {
    for: 'all',
    to: appUser,
    using: sql`${t.ownerId} = ${currentUserId}`,
    withCheck: sql`${t.ownerId} = ${currentUserId}`,
  }),
]);
```

- Use `pgTable.withRLS(...)`. With plain `pgTable`, drizzle-kit enables RLS while the table has
  policies and **disables it when you remove the last one**. On 0.45 the method is `.enableRLS()`,
  deprecated in 1.0.
- The docs show no option for `FORCE`, and the generated SQL contained only `ENABLE`. Add `FORCE`,
  grants and functions in a `drizzle-kit generate --custom` migration.
- drizzle-kit doesn't manage roles unless `entities.roles` is set. Leaving that off and marking roles
  `.existing()` keeps role creation with the operator.
- Views: `pgView(...).with({ securityInvoker: true })`.

## Sources

PostgreSQL at commit `0052a0b`:

- [`func/func-admin.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/func/func-admin.sgml): `current_setting`, `set_config`.
- [`ref/set.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/ref/set.sgml): how long `SET` and `SET LOCAL` last, savepoints.
- [`config.sgml`](https://github.com/postgres/postgres/blob/0052a0b245d5c15a5d68dbd112ef860718ae78f9/doc/src/sgml/config.sgml): customized options (two-part names).

PgBouncer:

- [`doc/config.md`](https://github.com/pgbouncer/pgbouncer/blob/edbf639307eaa27dcf1ae38363f7032baaaed920/doc/config.md): pool modes, reset query, tracked parameters, prepared statements.
- [`NEWS.md`](https://github.com/pgbouncer/pgbouncer/blob/edbf639307eaa27dcf1ae38363f7032baaaed920/NEWS.md): 1.26.2 security fixes.
- [`features.md`](https://github.com/pgbouncer/pgbouncer.github.io/blob/8664fbd64a51808544dca53ebbd686eb18f015a7/features.md): the feature map per pooling mode.

Drizzle at commit `c4b805d`:

- [`pg/rls.mdx`](https://github.com/drizzle-team/drizzle-orm-docs/blob/c4b805d1f07e19ae55a3f2a13fbe219f65ee6818/src/content/docs/pg/rls.mdx): `withRLS`, `pgPolicy`, `pgRole`, views.
- [`pg/transactions.mdx`](https://github.com/drizzle-team/drizzle-orm-docs/blob/c4b805d1f07e19ae55a3f2a13fbe219f65ee6818/src/content/docs/pg/transactions.mdx), [`pg/sql.mdx`](https://github.com/drizzle-team/drizzle-orm-docs/blob/c4b805d1f07e19ae55a3f2a13fbe219f65ee6818/src/content/docs/pg/sql.mdx): transactions, savepoints, bound and raw values.
- [`pg/kit-custom-migrations.mdx`](https://github.com/drizzle-team/drizzle-orm-docs/blob/c4b805d1f07e19ae55a3f2a13fbe219f65ee6818/src/content/docs/pg/kit-custom-migrations.mdx), [`pg/drizzle-config-file.mdx`](https://github.com/drizzle-team/drizzle-orm-docs/blob/c4b805d1f07e19ae55a3f2a13fbe219f65ee6818/src/content/docs/pg/drizzle-config-file.mdx): custom migrations, role management.
- [`pg-core/table.ts`](https://github.com/drizzle-team/drizzle-orm/blob/3bcb6a27ec1f4f1602aeeb0af2f5aec61010d72d/drizzle-orm/src/pg-core/table.ts): `.enableRLS()` in 0.45.4.

OWASP (CC BY-SA 4.0): [Multi-Tenant Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.md): verified tenant context, transaction scope, failing closed.

The table of `current_setting` results was observed on PostgreSQL 19.0.
