# The contracts package and the front end

## The package

A workspace package that holds schemas and inferred types, and nothing else: no database
client, no framework, no secrets. Everything in it can end up in the browser
(this pack's advice).

```json
{
  "name": "@acme/contracts",
  "private": true,
  "type": "module",
  "exports": {
    "./documents": {
      "types": "./dist/documents.d.ts",
      "default": "./dist/documents.js"
    }
  },
  "scripts": { "build": "tsc", "dev": "tsc --watch" },
  "peerDependencies": { "zod": "^4.6.7" },
  "devDependencies": { "zod": "4.6.7", "typescript": "6.0.3" }
}
```

- **Compile it.** Turborepo describes packages that export TypeScript directly; they work only
  when every consumer transpiles. A bundler in the web app does, a plain Node API may not. The
  Nest guide compiles its contracts package for both, with `declaration`, `strict` and
  `module: "nodenext"`.
- **Build it before its consumers**, in development too. A stale `dist` gives one side the
  old contract.
- **One entry point per area** keeps imports short (this pack's advice).
- Depend on it with `"@acme/contracts": "workspace:*"` (pnpm, Bun) or `"*"` (npm, Yarn).
- Zod requires `strict` mode in `tsconfig.json`, so set it in every consumer too.

## One copy of zod

Give the API, the web app and the package the same zod version. The package lists it as a peer
dependency so that the application supplies it, as Zod asks of libraries (for a private
package, this is this pack's advice). The Nest guide uses
a normal dependency instead, which also works while the versions agree.

With two versions installed, schemas from one may not type-check against the other: a 4.4
schema isn't assignable to `z.ZodType` of 4.6, which has more methods (checked). Zod 3 and 4
types never match. Find copies with `npm ls zod`. To hold one version, use a pnpm catalog or a
checker such as `syncpack`.

## zod, zod/mini or zod/v4/core

| Import | For |
|---|---|
| `zod` | applications and contracts: the default |
| `zod/mini` | a front end with unusually strict limits on bundle size |
| `zod/v4/core` | a library that accepts other people's schemas |

Mini validates the same way with functions instead of methods: `z.string().check(z.minLength(5))`.
It loads no locale, so every message is `Invalid input`. The docs put a small object schema at
4.0 kB with Mini and 13.1 kB with Zod, gzipped, and advise regular Zod for most projects. A
contract is shared, so the choice applies to the API too.

Library code should import `zod/v4/core`, which works with both, and take
`<T extends z4.$ZodType>(schema: T)`. If it only validates, accept
[Standard Schema](https://standardschema.dev/) and don't depend on Zod at all.

## Parse responses

Parse once, where the data enters, in one helper per application (this pack's advice):

```ts
import * as z from 'zod';

export async function getJson<T extends z.ZodType>(url: string, schema: T): Promise<z.output<T>> {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`GET ${url}: ${response.status}`);
  const result = schema.safeParse(await response.json());
  if (!result.success) {
    // Your bug or a version mismatch, not the user's mistake: report it.
    throw new Error(`GET ${url}: unexpected response\n${z.prettifyError(result.error)}`);
  }
  return result.data;
}
```

Zod leaves the input value out of issues by default, so that sensitive data doesn't reach the
logs. Keep `reportInput` off here.

## Forms

```ts
import * as z from 'zod';
import { CreateDocument } from '@acme/contracts/documents';

export function readForm(form: FormData) {
  const result = CreateDocument.safeParse({
    title: form.get('title'),
    visibility: form.get('visibility') ?? undefined, // null when the field is missing
  });
  if (!result.success) {
    const { formErrors, fieldErrors } = z.flattenError(result.error);
    return { ok: false as const, formErrors, fieldErrors };
  }
  return { ok: true as const, input: result.data };
}
```

| Helper | Gives | Use |
|---|---|---|
| `z.flattenError()` | `formErrors` and `fieldErrors` by top-level key | flat forms |
| `z.treeifyError()` | a tree with `errors`, `properties`, `items` | nested forms |
| `z.prettifyError()` | a readable string | logs |

- `FormData.get()` returns `null` for a missing field, while `.optional()` and `.default()`
  react to `undefined`.
- A number input gives a string. Convert it while reading the form; leave the JSON contract
  strict (this pack's advice).
- Show `formErrors` too. Unknown keys and refinements without a `path` land there.
- Write user-facing messages in the schema with `error`, or map `issue.code` in the front end
  when you translate. `z.config()` with a locale from `zod/locales` translates the built-in
  ones.
- The form can have its own schema when it differs, for example a "repeat password" field.
  Build the request from it and let the contract check that.
- Show errors so that everyone can find them: [web-accessibility](../../web-accessibility/SKILL.md).

## Sources

Zod at commit `e3309646b9165cffa3e0af305d9c01f6167bc2da`:

- [library-authors.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/library-authors.mdx):
  peer dependency, `zod/v4/core`, Standard Schema.
- [packages/mini.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/packages/mini.mdx):
  when to use Mini, sizes, locales.
- [error-formatting.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/error-formatting.mdx)
  and [error-customization.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/error-customization.mdx):
  the helpers, `error`, `reportInput`, locales.
- [index.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/index.mdx):
  `strict` mode.
- [v4/versioning.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/v4/versioning.mdx):
  Zod 3 and 4 types don't match.

Others:

- [NestJS recipes/nextjs.md](https://github.com/nestjs/docs.nestjs.com/blob/35fce711143a8d88e596ded3155baf455c9ea6d9/content/recipes/nextjs.md):
  the compiled contracts package, the form check, build order.
- [Turborepo internal-packages.mdx](https://github.com/vercel/turborepo/blob/d6a2465c6696bba4c48559868a3c0498979d262e/apps/docs/content/docs/core-concepts/internal-packages.mdx)
  and [managing-dependencies.mdx](https://github.com/vercel/turborepo/blob/d6a2465c6696bba4c48559868a3c0498979d262e/apps/docs/content/docs/crafting-your-repository/managing-dependencies.mdx):
  package strategies, workspace syntax, keeping one version.
