# Writing the schemas

Zod 4.6.7. "Checked" means seen in a run, not stated in the docs.

## Input and output

Every schema has two types. They differ as soon as it has a default, a coercion, a transform
or a codec.

| Schema | `z.input` | `z.output` (= `z.infer`) |
|---|---|---|
| `z.string().default('x')` | `string \| undefined` | `string` |
| `z.coerce.number()` | `unknown` | `number` |
| `z.coerce.number<string>()` | `string` | `number` |
| `z.string().transform((s) => s.length)` | `string` | `number` |
| ISO string to `Date` codec | `string` | `Date` |

The client builds the input of a request schema; the handler receives its output. Export both
types when they differ.

## Objects

- `z.object()` strips unknown keys, `z.strictObject()` fails with `unrecognized_keys`,
  `z.looseObject()` passes them through, and `.catchall(schema)` validates them.
- Derive with `.pick()`, `.omit()`, `.partial()` and `.extend()`. For a large schema the docs
  prefer spreading `.shape` into a new `z.object({...})`: it is cheaper for `tsc`, and the
  object kind is visible where you read it.
- An object with a refinement is harder to derive from. Use `.safeExtend()` on it; `.pick()`,
  `.omit()` and `.partial()` throw (checked). Keep a plain object and add the refinement to
  the last schema in the chain.
- When a type already exists that you must match, `z.toZod<T>()(schema)` checks for exact
  equality. `satisfies z.ZodType<T>` lets extra keys and missing optional keys through.

## Absent, null and default

| Declared | Key absent | `null` |
|---|---|---|
| `.optional()` | passes | fails |
| `.nullable()` | fails | passes |
| `.nullish()` | passes | passes |
| `.default(v)` | becomes `v` | fails |

- In a response, prefer `.nullable()` with the key always present: one way to say "no value"
  (this pack's advice).
- `.exactOptional()` accepts an absent key and rejects an explicit `undefined`.
- `.default()` returns its value without parsing it, so the value has the **output** type.
  `.prefault()` supplies an **input** that is then parsed.
- Defaults apply even inside optional fields. `.partial()` on a schema with
  `visibility: X.default('private')` turns `{}` into `{ visibility: 'private' }`, so a PATCH
  resets a field nobody sent. `.exactPartial()` does the same (checked).

## Query strings

Query and path values arrive as strings.

```ts
import * as z from 'zod';

export const ListDocuments = z.object({
  limit: z.coerce.number<string>().int().min(1).max(100).default(20),
  archived: z.stringbool().optional(),
});
```

- `z.coerce.number()` is `Number(value)`, so an empty string becomes `0` (checked). A bound
  such as `.min(1)` catches it.
- `z.coerce.boolean()` is `Boolean(value)`, so `"false"` is `true`. `z.stringbool()` reads
  `true/1/yes/on/y/enabled` and their opposites, and rejects anything else.
- Coerce only where the transport has no types. In a JSON body, a string where a number
  belongs is a client bug that coercion hides (this pack's advice).

## Refinements and transforms

- `.refine(fn, { error, path })` adds a rule. Set `path` on a rule that spans fields, so a
  form can show the message next to one of them.
- By default a refinement is skipped when an earlier issue makes the value's type wrong. A
  user may therefore see the second message only after fixing the first. The `when` option
  changes this.
- Never throw inside a refinement or transform. Zod doesn't catch it.
- Async ones need `.parseAsync()`. Leave database lookups out of a shared schema: the browser
  can't run them (this pack's advice).
- `.transform()` works in one direction. `z.encode()` throws if one is anywhere in the schema.

## Dates and codecs

The simplest contract keeps timestamps as strings on both sides. `z.iso.datetime()` requires
`Z` and seconds; pass `{ offset: true }` to accept `+02:00`.

A codec (Zod 4.1+) declares both directions. `.parse()` and `z.decode()` go from input to
output, `z.encode()` goes back.

```ts
import * as z from 'zod';

export const isoDate = z.codec(z.iso.datetime(), z.date(), {
  decode: (text) => new Date(text),
  encode: (date) => date.toISOString(),
});

export const Event = z.object({ name: z.string(), at: isoDate });

// API: Date to string. Undeclared keys are dropped too (checked).
export const body = z.encode(Event, { name: 'launch', at: new Date(0) });
// Browser: string to Date.
export const event = Event.parse(JSON.parse(JSON.stringify(body)));
// The wire side alone, for JSON Schema and for a server-side check of the body.
export const EventWire = z.input(Event);
```

Things to know before you put one in a contract:

- Refinements run in both directions. Defaults, prefaults and `.catch()` apply only when
  decoding.
- The JSON Schema of the output side throws, because it is a `Date`. Ask for
  `{ io: 'input' }`.
- A framework that serializes by *parsing* the response runs the wrong direction. See
  [NestJS](nestjs.md#dates).
- `z.invertCodec()` swaps one codec, not those nested in an object.

## Unions with a tag

```ts
import * as z from 'zod';

export const Block = z.discriminatedUnion('type', [
  z.object({ type: z.literal('text'), text: z.string() }),
  z.object({ type: z.literal('link'), url: z.httpUrl() }),
]);
```

Zod picks the option by its tag, so it is faster than `z.union()`, which tries them in
order, and TypeScript narrows on it. Use `z.httpUrl()` for a web link: `z.url()` also accepts
`mailto:` and other schemes.

## Branded ids

`z.uuid().brand<'TeamId'>()` makes a team id and a document id different types, so swapping
two arguments doesn't compile. The brand exists only in TypeScript: parsing returns the plain
string. It shows that a value has the right format, not that the record exists.

## Sources

Zod at commit `e3309646b9165cffa3e0af305d9c01f6167bc2da`:

- [api.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/api.mdx):
  coercion, stringbool, objects, optionals, defaults, refinements, unions, brands, `toZod`.
- [codecs.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/codecs.mdx):
  codecs, directions, what encoding does to refinements, defaults and transforms.
- [basics.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/basics.mdx):
  parsing, `z.input` and `z.output` types.
- [v4/changelog.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/v4/changelog.mdx):
  defaults inside optional fields.
