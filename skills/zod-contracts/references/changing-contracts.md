# Changing a contract

Sharing one schema makes both sides compile together. It doesn't make them *run* together: a
browser tab keeps the old code after a deploy, and during a rollout both versions are live.
The sources describe how Zod treats each value. The table's verdicts were checked by parsing
old payloads with new schemas and the reverse; the order of steps,
and the checklist at the end, are a recommendation (this pack's advice). For the general method see [API evolution](../../engineering-practices/references/api-evolution.md).

## What breaks

**Responses.** The API sends, the web app parses with `z.object()`.

| Change | Old web, new API | New web, old API |
|---|---|---|
| Add a field | works, stripped | fails if the new field is required |
| Remove or rename a field | **fails** | works if only removed |
| Make a field nullable or optional | **fails** once a value is missing | works |
| Add an enum value or union variant | **fails** once one is sent | works |
| Change a type | **fails** | **fails** |

With `z.strictObject()` on the reading side, adding a field fails too.

**Requests.** The web app sends, the API parses.

| Change | Old web, new API | New web, old API |
|---|---|---|
| Add an optional field or one with a default | works | stripped without a word by `z.object()`, 400 from `z.strictObject()` |
| Add a required field | **400** | as above |
| Remove a field | `z.object()` ignores it, `z.strictObject()` answers **400** | 400 if it was required |
| Tighten a rule or remove an enum value | **400** for values that used to pass | works |
| Loosen a rule or add an enum value | works | 400 for the new values |

"Stripped without a word" is the one to watch: the user sees success and the value is gone.
That is a reason for strict request bodies, as long as the API is deployed first
(this pack's advice).

## Which side goes first

| Change | Order |
|---|---|
| New endpoint, new response field, new optional request field, looser request rule | API, then web |
| New enum value or variant in a response, or a field that may become `null` | web learns to handle it, then the API sends it |
| Remove a response field | web stops reading it and drops it from its schema, then the API stops sending it |
| New required request field | API accepts it as optional, web sends it, API requires it |
| Rename or retype | add the new field beside the old one, move the web app, remove the old one |

"API before web" is right for additions only. The web step is complete when old tabs are gone,
not when the deploy is. Measure use of the old form, or wait a stated time.

Both sides read one package, so a single commit can change both and hide the order. Split
such a change into separate releases.

## Unknown enum values and variants

By default Zod rejects a value it doesn't know, and one new status makes a whole list fail to
parse. If a response enum may grow, let the **client** accept it. Leave the shared schema
exact, because the API serializes with it and should fail on a value it didn't declare.

```ts
// file: apps/web/src/tolerant.ts
import * as z from 'zod';
import { Document, Visibility } from '@acme/contracts/documents';

const known = z.discriminatedUnion('type', [
  z.object({ type: z.literal('text'), text: z.string() }),
  z.object({ type: z.literal('link'), url: z.string() }),
]);
const knownTypes = new Set<string>(['text', 'link']);

// A string we don't know becomes 'unknown'. A number still fails.
const TolerantVisibility = z
  .string()
  .transform((value) => Visibility.safeParse(value).data ?? ('unknown' as const));

export const DocumentInBrowser = z.object({
  ...Document.shape,
  visibility: TolerantVisibility,
});

// Only an undeclared tag takes the second branch. A broken 'text' block still fails.
export const BlockInBrowser = z.union([
  known,
  z
    .looseObject({ type: z.string().refine((type) => !knownTypes.has(type)) })
    .transform((raw) => ({ type: 'unknown' as const, raw })),
]);
```

TypeScript then makes the interface handle `'unknown'`. Show something neutral, and never send
`'unknown'` back in an update.

`.catch('unknown')` is shorter, and it also hides a number, `null` or a missing key (checked), so a
real bug looks like a new value. Both patterns, and where to put them, are a recommendation
(this pack's advice).

## Before you merge

1. Is the change additive? If not, which step of the sequence is this one?
2. Parse a stored old payload with the new schema, in a test, in both directions.
3. Read the diff of the generated JSON Schema ([how](json-schema.md#keep-the-result-under-review)).
4. Mark the old field with `.meta({ deprecated: true })`, so that the document says so.
5. If clients outside the repository use the API, version it: [semver](../../semver/SKILL.md),
   [openapi](../../openapi/SKILL.md).

## Sources

- [Zod api.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/api.mdx):
  unknown keys, enums, discriminated unions, `.catch()`.
- [Zod metadata.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/metadata.mdx):
  `deprecated`.
- [NestJS recipes/nextjs.md](https://github.com/nestjs/docs.nestjs.com/blob/35fce711143a8d88e596ded3155baf455c9ea6d9/content/recipes/nextjs.md):
  requests from an older version of the app still reach the API.
- [Next.js self-hosting.mdx](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/self-hosting.mdx):
  version skew during rolling deployments.
