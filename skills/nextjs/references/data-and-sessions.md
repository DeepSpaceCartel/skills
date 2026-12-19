# Data access, sessions and access checks

How signed-in pages read data from a separate API: where files go, what reaches the browser,
one server-only layer, the session cookie, and which checks count.

## Project layout

A folder under `app/` becomes a public route only once it has a `page` or a `route` file, so
other files can sit next to them safely. `(group)` folders organize without changing the URL,
and `_folder` opts out of routing. Next.js has no opinion on the rest. One layout that fits a
separate API (this pack's advice):

```text
app/
  (app)/layout.tsx              root layout of the signed-in part
  (app)/projects/page.tsx  error.tsx
  (app)/projects/[id]/page.tsx  actions.ts  rename-form.tsx  not-found.tsx
  (auth)/layout.tsx             root layout of the sign-in pages
  (auth)/login/page.tsx
  api/documents/[id]/file/route.ts
lib/                            server-only: session.ts, api.ts, projects.ts
proxy.ts                        optional
```

Two root layouts have a side effect worth having: moving between them is a full page load, not
a client navigation. The cost is that no single layout is left for an app-wide 404 page; the
docs' answer, `global-not-found.js`, is still experimental.

## What crosses to the browser

| | Runs on the server | Runs in the browser |
|---|---|---|
| Server Component (default) | yes | no |
| Client Component (`'use client'`) | yes, to produce HTML | yes |

- **Code crosses through imports.** Everything a `'use client'` file imports joins the client
  bundle, so put the directive on the small interactive part, not on the page.
- **Data crosses through props**, and they must be serializable. Props are written into the RSC
  payload, which is inlined in the HTML. A prop the component never shows is still readable in
  the page source. Pass `name={project.name}`, not `project={project}`.
- A Server Component can sit inside a client one when passed as `children`: only its output
  crosses.
- A Client Component can receive a promise and read it with React's `use()`, inside `<Suspense>`.

`import 'server-only'` makes the build fail if a client file imports the module. Put it in every
file of the data layer. React's taint APIs (`experimental.taint`) are an extra net, still
experimental, and lose track of copies and derived values.

## The data access layer

The docs name two approaches and advise against mixing them: existing HTTP APIs with a Zero
Trust model, or a data access layer (DAL). With a separate API the DAL is thin: it attaches the
session, calls the API and returns the few fields the page needs. The API decides who may see
what (see [access-control](../../access-control/SKILL.md)).

```ts
// lib/api.ts
import 'server-only'
import { readSessionToken } from './session'

export type ApiResult =
  | { ok: true; body: unknown }
  | { ok: false; status: number }

export async function callApi(
  path: `/v1/${string}`,
  init: { method?: 'GET' | 'POST' | 'PATCH' | 'DELETE'; json?: unknown } = {}
): Promise<ApiResult> {
  const token = await readSessionToken()
  if (!token) return { ok: false, status: 401 }

  const response = await fetch(new URL(path, process.env.API_ORIGIN), {
    method: init.method ?? 'GET',
    headers: {
      Authorization: `Bearer ${token}`,
      ...(init.json !== undefined && { 'Content-Type': 'application/json' }),
    },
    body: init.json === undefined ? undefined : JSON.stringify(init.json),
    cache: 'no-store',
    redirect: 'error', // never carry the token to another host
  })
  if (!response.ok) return { ok: false, status: response.status }
  return { ok: true, body: response.status === 204 ? null : await response.json() }
}
```

- **Only this layer reads `process.env` and the token.** It is then the one place to audit.
- **Send the API only what it needs.** Copying all incoming headers also forwards the visitor's
  `Cookie` and `Authorization`.
- **The caller must not steer the path.** Validate an id before putting it in a URL, and never
  forward a whole path from the request.
- **Return plain minimal objects.** A schema that drops unknown keys does it (schemas shared with
  the API: [zod-contracts](../../zod-contracts/SKILL.md)).
- **Wrap reads in React's `cache`**, so a layout and a page can both ask for the user in one
  render. It lasts for one render pass and does nothing in Server Actions and Route Handlers.
- **Call the DAL from Server Components directly**, never through your own Route Handler: that
  is an extra HTTP round trip, and it fails at build time, when no server is listening.

## The session cookie

```ts
// lib/session.ts (server-only)
const store = await cookies()
store.set('session', token, {
  httpOnly: true, secure: true, sameSite: 'lax', path: '/', expires,
})
```

`path` is the only option with a default: forget `httpOnly` and scripts can read the cookie.
On HTTPS a `__Host-` name prefix also stops a sibling subdomain from overwriting it (OWASP).
`Lax` is what the Next.js docs use. RFC 10017 prefers `Strict`, which needs a second cookie for
the return from the identity provider: see
[oauth-oidc](../../oauth-oidc/references/browser-apps.md#the-session-cookie). Keep personal details out of the cookie's payload. How the token is obtained and refreshed
belongs to [oauth-oidc](../../oauth-oidc/SKILL.md).

- `cookies()` and `headers()` are async. Synchronous access was removed in 16.
- Rendering can read cookies but not set or delete them, because headers are gone once streaming
  starts. Change them in a Server Action, a Route Handler or Proxy.
- Reading either one ties the component to the request; see
  [rendering-and-caching.md](rendering-and-caching.md).

## Where checks belong

| Place | Use it for | Why it is not enough, or is |
|---|---|---|
| The API | every decision about data | the only check that covers all callers |
| DAL function | session present, 401 and 404 handling | runs wherever the data is read |
| Server Action, Route Handler | again, in each one | each is its own public entry point |
| Page or leaf component | what to show | a page's check does not cover the actions defined in it |
| Layout | nothing that protects | does not re-render on navigation, and hiding `children` does not stop them from running or from appearing in the RSC payload |
| `proxy.ts` | redirecting visitors without a session | optimistic only |

**Proxy** is the name since 16.0; `middleware.ts` is deprecated. It runs before routes, also for
prefetches, so read the cookie there and make no database or API calls. Server Actions are POST
requests to the page they are used on: a matcher that skips a path skips its actions too, and
moving an action to another route can silently remove the coverage.

Do not let Proxy send visitors with a cookie away from `/login` unless it can tell that the
session still works (this pack's advice). Otherwise an expired session loops: the API answers
401, the page redirects to `/login`, and Proxy sends the visitor back.

## Fetching from the browser

Most pages need none. When data depends on browser APIs or is polled often, call a Route Handler
on your own origin, so the token stays on the server, and use a library such as SWR or TanStack
Query. Don't read data through Server Actions: the client sends them one at a time.

## Sources

Next.js docs at `e3a124e` (MIT):

- [data-security](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/data-security.mdx): the approaches, DAL, DTOs, `process.env`, taint
- [authentication](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/authentication.mdx): cookie options, optimistic checks, layouts, `cache`
- [backend-for-frontend](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/backend-for-frontend.mdx): calling a backend, headers, no self-calls
- [proxy](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/03-file-conventions/proxy.mdx): the rename, matchers and Server Functions
- [layout](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/03-file-conventions/layout.mdx): no re-render, several root layouts
- [not-found](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/03-file-conventions/not-found.mdx): `global-not-found.js`
- [project structure](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/01-getting-started/02-project-structure.mdx): routing files, groups, private folders
- [server-and-client-boundary](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/server-and-client-boundary.mdx) and [server and client components](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/01-getting-started/05-server-and-client-components.mdx): what crosses, `server-only`
- [cookies](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/04-functions/cookies.mdx), [taint](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/05-config/01-next-config-js/taint.mdx), [version-16](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/upgrading/version-16.mdx): option defaults, where cookies can be set, async access
- [client-side data fetching](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/client-side-data-fetching/index.mdx): when a browser library helps

OWASP (CC BY-SA 4.0): [CSRF Prevention Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.md): `__Host-` prefix.
