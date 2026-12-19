# JSON Schema and OpenAPI from Zod

`z.toJSONSchema(schema, options)` converts a schema. Zod 4.6.7. For the keywords themselves see
[json-schema](../../json-schema/SKILL.md); for the API document see
[openapi](../../openapi/SKILL.md).

## Options

| Option | Values | Use |
|---|---|---|
| `io` | `"output"` (default), `"input"` | `input` for a request, `output` for a response |
| `target` | `"draft-2020-12"` (default), `"draft-07"`, `"draft-04"`, `"openapi-3.0"` | 3.0 has its own `nullable` |
| `unrepresentable` | `"throw"` (default), `"any"`, a function | what to do with a `Date` and the like |
| `reused` | `"inline"` (default), `"ref"` | move repeated schemas to `$defs` |
| `cycles` | `"ref"` (default), `"throw"` | recursive schemas |
| `metadata` | a registry | where titles, descriptions and ids come from |
| `uri` | `(id) => string` | the `$ref` addresses when converting a registry |
| `override` | `(ctx) => void` | edit `ctx.jsonSchema` in place |

```ts
import * as z from 'zod';

const CreateTeam = z.object({
  name: z.string().min(1),
  plan: z.enum(['free', 'paid']).default('free'),
});

export const request = z.toJSONSchema(CreateTeam, { io: 'input' }); // required: name
export const response = z.toJSONSchema(CreateTeam); // required: name, plan
```

## `io` changes more than types

- A field with a default is required in the output and optional in the input.
- A plain `z.object()` gets `additionalProperties: false` in output mode and nothing in input
  mode. `z.strictObject()` always gets it, `z.looseObject()` never does.
- So a response documented from `z.object()` says no other field will appear. A consumer that
  validates with that document fails when you add one. If others generate clients from it,
  remove the keyword with `override`, or tell them new fields may come (this pack's advice).

## What can't be represented

`bigint`, `int64`, `symbol`, `undefined`, `void`, `date`, `map`, `set`, `transform`, `nan` and
`custom` throw. Treat the error as a finding: the type can't travel as JSON either. Fix the
schema first. If you can't, replace that one type and keep the error for the rest:

```ts
import * as z from 'zod';

export const schema = z.toJSONSchema(z.object({ createdAt: z.date() }), {
  unrepresentable: ({ zodSchema }) =>
    zodSchema._zod.def.type === 'date' ? { type: 'string', format: 'date-time' } : 'throw',
});
```

`unrepresentable: 'any'` turns every such type into `{}`, which hides the next one.

Some things convert without an error and lose meaning (checked):

| Zod | In JSON Schema |
|---|---|
| `.refine()` | nothing |
| `z.stringbool()`, input | `{ type: "string" }`, without the accepted words |
| `z.coerce.number()`, input | `{ type: "number" }` |
| `.catch('x')` | `default: "x"` |
| `.brand()` | nothing: it is a TypeScript type only |

Describe the rule in words with `.meta({ description })`.

## Metadata

`.meta({ id, title, description, deprecated, examples })` stores data in `z.globalRegistry`,
and all of it is copied into the JSON Schema. `.describe()` still works; the docs recommend
`.meta()`.

- Metadata belongs to one schema instance, and methods return new instances. Call `.meta()`
  last.
- It overrides generated keywords: `.meta({ type: 'number' })` on a string emits `number`.
- `id` extracts the schema into `$defs` and refers to it. Ids must be unique: two schemas with
  one id throw.
- To keep internal notes out of a public document, put them in your own `z.registry<...>()`
  rather than the global one (this pack's advice).

## Many schemas at once

Pass a registry to get one document per schema, linked by `$ref`. Schemas without an `id` are
ignored.

```ts
import * as z from 'zod';

const Team = z.object({ name: z.string() });
const Project = z.object({ title: z.string(), team: Team });

const contracts = z.registry<{ id: string }>();
contracts.add(Team, { id: 'Team' });
contracts.add(Project, { id: 'Project' });

export const { schemas } = z.toJSONSchema(contracts, {
  uri: (id) => `https://example.com/schemas/${id}.json`,
});
```

## Keep the result under review

Generate the files in CI and commit them, or compare them with the last release. The diff
then shows a contract change that a one-line schema edit hides (this pack's advice). Zod
upgrades can change the output too: 4.6 corrected the bounds emitted for chained checks.

`z.fromJSONSchema()` goes the other way. The docs call it experimental and outside the stable
API, so don't base a contract on it.

## Sources

Zod at commit `e3309646b9165cffa3e0af305d9c01f6167bc2da`:

- [json-schema.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/json-schema.mdx):
  every option, unrepresentable types, object handling, registries, `fromJSONSchema`.
- [metadata.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/metadata.mdx):
  registries, `.meta()`, `.describe()`, ids.
- [blog/zod-4-6.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/blog/zod-4-6.mdx):
  the corrected bounds.
