# Rendering and caching for signed-in pages

How a request-time page streams, which states have files, and how to cache without giving one
person another person's data. Written for `cacheComponents: true` (stable since 16.0).

## Turn it on explicitly

```ts
// next.config.ts
const nextConfig: NextConfig = { cacheComponents: true, partialPrefetching: true }
```

- New apps from `create-next-app` have both. The next major is announced to make them the only
  behaviour. `partialPrefetching` needs 16.3.
- With it, the segment exports `dynamic`, `revalidate`, `fetchCache` and `runtime` are errors.
- Everything is request-time work unless you cache it. Next.js prerenders what it can into a
  static shell and streams the rest.
- Before building with it, read the limits on nonces in [production.md](production.md).

## Stream the personal part

`cookies()`, `headers()`, `params`, `searchParams` and uncached fetches must run inside
`<Suspense>`, or the build reports an error. Keep the boundary close to the component that waits,
so the rest of the page is in the shell:

```tsx
export default function ProjectPage({ params }: PageProps<'/projects/[id]'>) {
  return (
    <Suspense fallback={<p>Loading project…</p>}>
      {params.then(({ id }) => (
        <ProjectDetails id={id} />
      ))}
    </Suspense>
  )
}

async function ProjectDetails({ id }: { id: string }) {
  const project = await getProject(id)
  return <h1>{project.name}</h1>
}
```

Awaiting `params` at the top of the page instead would hold back the whole page.
`export const instant = false` (16.3) lets a route block on purpose.

Cached content without runtime input is prerendered **during `next build`**. If the build cannot
reach the API, the build fails. `await connection()` inside a `<Suspense>` boundary moves the call
to request time.

## Files for each state

They nest in this order: layout, template, error, loading, not-found, page.

| File | Covers | Watch for |
|---|---|---|
| `loading.tsx` | the page, as a Suspense fallback | not runtime reads in the layout of the same segment |
| `error.tsx` | errors thrown while rendering below it | a Client Component; not errors in its own segment's layout, nor in event handlers |
| `global-error.tsx` | errors in the root layout | renders its own `<html>` and `<body>` |
| `not-found.tsx` | `notFound()` | |

- In production, an error from a Server Component reaches the browser with a generic message and a
  `digest`. Show the digest, and find the real error in the server log by it.
- `error.tsx` gets `retry` (16.3), which fetches and renders again, and `reset`, which only
  renders again. For a failed API call `retry` is the one that helps.
- `unauthorized()` and `forbidden()` need `experimental.authInterrupts`. Until they are stable,
  redirect to sign-in on 401 and call `notFound()` on 403 and 404 alike, so the page does not
  confirm that a hidden project exists.

**Status codes.** Once streaming starts the status is already 200. `notFound()` then shows the
right page with a `noindex` tag, and `redirect()` happens in the browser. With Cache Components
this is the normal case for checks that depend on the request. Use Proxy when the status itself
matters.

**Redirects.** `redirect()` works by throwing, so call it outside `try`, or call
`unstable_rethrow(error)` first in the `catch`. It answers 307; `permanentRedirect()` answers 308.
In an event handler use `useRouter()`.

## Which cache may hold what

| | Who shares it | May read cookies | For |
|---|---|---|---|
| no directive | nobody | yes | signed-in data: the default |
| React `cache()` | one render pass | yes | asking twice in one render |
| `'use cache: private'` | one browser, in memory | yes | letting a personal read be prefetched |
| `'use cache'` | **everyone**, per instance by default | no | the same answer for all |
| `'use cache: remote'` | **everyone**, all instances | no | the same, in a shared store; self-hosted, you configure the handler |

**Do not put an API's answer for a signed-in person in a shared cache** (this pack's advice). Two
reasons. The cache key is built from arguments and captured variables and stored as plain text, so
passing the token writes it into the store. And the cached answer keeps being served after the API
would refuse it: a removed team member still sees the team. A personal read belongs in no cache, or
in the private one:

```ts
export async function getCurrentUser() {
  'use cache: private'
  cacheLife({ stale: 60 })
  const result = await callApi('/v1/me')
  if (!result.ok) redirect('/login')
  return User.parse(result.body)
}
```

In production its result is never stored on the server across requests. The browser keeps it for
`stale`, until a reload. `redirect()` throws, so it is never cached. Prefetching needs at least 30 seconds.

Shared content is fetched **without** a token, which proves that it is the same for all:

```ts
export async function listPlans() {
  'use cache'
  cacheLife('hours')
  cacheTag('plans')
  const response = await fetch(new URL('/v1/public/plans', process.env.API_ORIGIN))
  if (!response.ok) throw new Error(`Plans API answered ${response.status}`)
  return z.array(Plan).parse(await response.json())
}
```

The docs also show a per-person entry in a shared cache. If you accept the two costs above, keep
its shape: an exported function reads the session and passes the user's id to a cached function
that is **not exported**, so nobody can call it with another id. Tag it with the id.

More rules for `use cache`:

- A helper that reads cookies deep inside a cached function may pass `next build` and fail under
  `next start`. Read the cookie outside.
- Always state `cacheLife`. The default is 5 minutes stale, revalidated after 15, never expired.
  `'seconds'` is too short-lived to be prerendered.
- Keys of few values make a cache useful. A search text as an argument makes an entry per search.
- **Tags are plain text too**: no emails or tokens in them.

Without Cache Components, `fetch` is not cached by default. Keep it so for signed-in calls:
`force-cache` caches requests that carry `Authorization` or `Cookie` as well.

## After a change

| Call | From | Effect |
|---|---|---|
| `updateTag(tag)` | Server Actions only | expires now; the person sees their own change |
| `revalidateTag(tag, 'max')` | actions and Route Handlers | serves stale once while refreshing |
| `revalidateTag(tag, { expire: 0 })` | the same, for webhooks | expires now |
| `revalidatePath(path)` | actions and Route Handlers | expires a path |
| `refresh()` | Server Actions only | reruns uncached work on the current page |

- Data that is uncached on the server still lives in prefetched routes and back/forward pages in
  the browser. `updateTag` and `revalidatePath` clear those; `refresh` keeps other prefetched
  routes. So after a change that shows on other pages, prefer `revalidatePath`.
- `revalidateTag` with one argument is deprecated.
- With several instances, invalidation reaches only the instance that ran it, unless they share
  a cache handler: [production.md](production.md).

## Signing out

Pages of the last person can remain in the browser's memory. Delete the cookie, clear the client
cache, and leave through a page under another root layout, which is a full page load (this pack's
advice, put together from three documented behaviours). An unreachable API must not keep the cookie
alive:

```ts
export async function signOut() {
  try {
    await callApi('/v1/session', { method: 'DELETE' })
  } catch (error) {
    console.error('The API did not end the session', error)
  }
  await endSession()
  revalidatePath('/', 'layout')
  redirect('/login')
}
```

## Sources

Next.js docs at `e3a124e` (MIT):

- [cacheComponents](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/05-config/01-next-config-js/cacheComponents.mdx): the flag, what it replaces
- [partialPrefetching](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/05-config/01-next-config-js/partialPrefetching.mdx): its version and default
- [streaming](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/streaming.mdx): boundaries, status codes
- [connection](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/04-functions/connection.mdx): moving work to request time
- [instant](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/03-file-conventions/02-route-segment-config/instant.mdx): opting out
- [project structure](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/01-getting-started/02-project-structure.mdx): nesting order
- [loading](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/03-file-conventions/loading.mdx): what it covers, status
- [error](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/03-file-conventions/error.mdx): `digest`, `retry`, `reset`
- [not-found](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/04-functions/not-found.mdx): `notFound()`
- [redirect](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/04-functions/redirect.mdx): throwing, codes
- [unstable_rethrow](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/04-functions/unstable_rethrow.mdx): inside `catch`
- [authInterrupts](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/05-config/01-next-config-js/authInterrupts.mdx): experimental
- [use-cache](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/01-directives/use-cache.mdx): keys, limits, exports
- [use-cache-private](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/01-directives/use-cache-private.mdx): where it is stored
- [use-cache-remote](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/01-directives/use-cache-remote.mdx): when it helps
- [authentication with Cache Components](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/authentication-with-cache-components.mdx): the per-person pattern
- [cacheLife](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/04-functions/cacheLife.mdx): profiles
- [cacheTag](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/04-functions/cacheTag.mdx): tags
- [updateTag](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/04-functions/updateTag.mdx): effects after a change
- [revalidateTag](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/04-functions/revalidateTag.mdx): profiles, webhooks
- [revalidatePath](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/04-functions/revalidatePath.mdx): client cache effect
- [refresh](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/04-functions/refresh.mdx): what it keeps
- [fetch](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/04-functions/fetch.mdx): defaults, authorized requests
- [layout](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/03-file-conventions/layout.mdx): full page load between root layouts
