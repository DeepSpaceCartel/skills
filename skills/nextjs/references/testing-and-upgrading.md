# Testing and upgrading

What can be tested where, the tests that guard other people's data, which version has which
feature, and how to upgrade.

## Which test for what

| Code | Test with |
|---|---|
| Client Components, synchronous Server Components, plain functions | Vitest or Jest |
| `async` Server Components | end to end: the unit tools don't support them |
| Proxy's matcher and redirects | unit, with `next/experimental/testing/server` (experimental) |
| Sessions, actions, streaming, caching | end to end, against the production build |

Run the browser tests against `next build` and `next start`, or the standalone server. Caching and
prefetching differ in development, so a leak between people can stay hidden there.

With Cache Components the previous page stays in the DOM, hidden. Find elements by role, or filter
for visible ones, or a test matches text on a page that nobody sees.

`.env.test` holds test values; `.env.local` is not loaded in tests.

## Tests worth having

These follow from the rules in this skill (this pack's advice):

1. **Two people, one server.** Sign in as A, open the pages, then as B in a fresh context and
   open the same URLs. Nothing of A may appear. Repeat in the other order.
2. **One browser, two people.** Sign out as A, sign in as B, and go back in the history.
3. **Actions without a session.** Repeat an action's POST without the cookie, and as B with A's
   project id. Both must be refused.
4. **Handlers without a session.** Request every Route Handler without the cookie.
5. **The expired session.** With a cookie the API refuses, a page ends at `/login` without a loop.

The matcher is easy to get wrong, and cheap to test:

```ts
import { unstable_doesMiddlewareMatch } from 'next/experimental/testing/server'
import { config } from '../proxy'

const matched = unstable_doesMiddlewareMatch({
  config,
  nextConfig: {},
  url: '/projects/1',
})
```

The function still has the old name. Write matchers as `/projects/:path*`: the docs for 16.5 and for
the 16.6 canary disagree on whether `/projects` alone also matches what is below it.

For types in CI, run `next typegen && tsc --noEmit`. The first writes the global `PageProps`,
`LayoutProps` and `RouteContext` types without a build. `next lint` is gone in 16: run ESLint
itself.

## Which version has what

Checked on 2026-12-18: npm `latest` is 16.5.3. Node.js 20.9 and TypeScript 5.1 are the minimum.

| Feature | Stable since |
|---|---|
| Server Actions | 14.0 |
| async `cookies`, `headers`, `params`, `searchParams` | 15.0; sync access removed in 16.0 |
| `proxy.ts` (was `middleware.ts`), Node.js runtime only | 16.0 |
| `cacheComponents`, `use cache`, `use cache: private`, `use cache: remote` | 16.0 |
| `cacheLife` and `cacheTag` without `unstable_` | 16.0 |
| `updateTag`, `refresh`, `revalidateTag` with a second argument | 16.0 |
| `partialPrefetching`, `instant`, `retry` in `error.tsx`, `catchError` | 16.3 |
| `ensureStatic` | 16.4 |

Still experimental: `authInterrupts` (`unauthorized()`, `forbidden()`), `taint`, `sri`,
`global-not-found.js`, the settings under `experimental.serverActions`.

The installed package has its own docs in `node_modules/next/dist/docs/`, matching its version
(since 16.2). Read those before trusting memory or a page about another version.

## Upgrading

```bash
npx @next/codemod upgrade minor                        # the default; or patch, major, a version
npx @next/codemod middleware-to-proxy . --dry      # a single codemod, without editing
```

In CI, or when a coding agent runs it, `upgrade` asks nothing and accepts every default, such as the
React upgrade. Commit before running, read the diff, then type-check, build and run the browser tests. Some
codemods are separate:

| Codemod | Does |
|---|---|
| `next-async-request-api` | adds `await` to request APIs; `upgrade` does not run it |
| `middleware-to-proxy` | renames the file and the function |
| `remove-unstable-prefix` | `unstable_cacheLife` and similar |
| `next-lint-to-eslint-cli` | replaces `next lint` |
| `cache-components-instant-false` | marks routes that still block, to move to Cache Components step by step |

A wrong path can report `0 ok` instead of failing. Check the count, and pass `./src/app` when the
project has a `src/` folder.

In 16 every parallel route slot needs a `default.js`, or the build fails. Turbopack is the default
for `next dev` and `next build`.

## Official skills

Vercel publishes skills for specific jobs. Use them for those jobs; they are not repeated here.
Install one with `npx skills add vercel/next.js --skill <name>`.

- [next-performance](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/skills/next-performance/SKILL.md): finding and fixing slow pages
- [next-bundle-optimizer](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/skills/next-bundle-optimizer/SKILL.md): client bundle size
- [next-dev-loop](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/skills/next-dev-loop/SKILL.md): checking changes in a running dev server
- [next-cache-components-adoption](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/skills/next-cache-components-adoption/SKILL.md): turning on Cache Components in an existing app
- [next-cache-components-optimizer](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/skills/next-cache-components-optimizer/SKILL.md): growing the static shell
- [next-partial-prefetching-adoption](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/skills/next-partial-prefetching-adoption/SKILL.md): turning on Partial Prefetching
- [next-partial-prefetching-optimizer](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/skills/next-partial-prefetching-optimizer/SKILL.md): tuning it

## Sources

Next.js docs at `e3a124e` (MIT), compared with the docs inside `next@16.5.3`:

- [testing](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/testing/index.mdx): async Server Components
- [vitest](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/testing/vitest.mdx): what it supports
- [playwright](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/testing/playwright.mdx): production build, hidden pages
- [environment-variables](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/environment-variables.mdx): test files
- [proxy](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/03-file-conventions/proxy.mdx): unit tests, matchers, versions
- [next CLI](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/06-cli/next.mdx): `typegen`
- [codemods](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/upgrading/codemods.mdx): names and behaviour
- [version-16](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/upgrading/version-16.mdx): removals, minimum versions, new functions
- [use-cache](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/01-directives/use-cache.mdx): version history
- [use-cache-private](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/01-directives/use-cache-private.mdx): version history
- [use-cache-remote](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/01-directives/use-cache-remote.mdx): version history
- [cacheComponents](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/05-config/01-next-config-js/cacheComponents.mdx): version history
- [error](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/03-file-conventions/error.mdx): `retry`
- [ensureStatic](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/03-file-conventions/02-route-segment-config/ensureStatic.mdx): version history
- [instant](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/03-file-conventions/02-route-segment-config/instant.mdx): version history
- [ai-agents](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/ai-agents/index.mdx): bundled docs
- [skills](https://github.com/vercel/next.js/tree/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/skills): the official skills
