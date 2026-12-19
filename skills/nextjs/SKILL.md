---
name: nextjs
description: Building signed-in applications such as dashboards with the Next.js App Router as the front end of a separate API that owns the data and the access decisions - project-agnostic, from the Next.js docs (16.5). Covers what crosses from server to client, a server-only data layer that calls the API with the session, HttpOnly session cookies, where checks belong (not in layouts, not only in proxy.ts, formerly middleware), Server Actions and Route Handlers as public endpoints, forms, Cache Components and use cache without serving one person's data to another, streaming, error and not-found files, environment variables, CSP, self-hosting in containers, testing and codemods. Use when creating or reviewing a Next.js app behind a login, adding a page, action or handler, deciding what may be cached, or upgrading Next.js. Not for OAuth or OpenID Connect flows (see oauth-oidc), schemas shared with the API (see zod-contracts), who may see what (see access-control), or accessibility (see web-accessibility).
---

# Next.js in front of a separate API

Written on 2026-12-18 against the Next.js docs at commit `e3a124e` (16.6 canary), checked
against the docs shipped in stable **16.5.3**. Names changed a lot in 16. When the project has
another version, read its own docs in `node_modules/next/dist/docs/` (shipped since 16.2).

The API owns the data and decides who may see it. Next.js holds the session, asks the API, and
shows the answer. The browser never gets the token.

## Rules

1. **Let the API decide, on every call.** Pages, actions and handlers are separate ways in. Only
   the API stands behind all of them. Checks in Next.js make errors friendly; they do not protect.
2. **Call the API from one server-only layer.** Start its files with `import 'server-only'`, so an
   import from client code fails the build. Only this layer reads the token and `process.env`.
3. **Keep the token in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie.** The cookie API sets none
   of these for you. Never pass the token as a prop.
4. **Pass only the fields a client component shows.** Props are serialized into the page's HTML,
   so a field that is not displayed can still be read.
5. **No access checks in layouts.** A layout does not render again on navigation, and hiding
   `children` there does not stop them from running. Check where the data is read.
6. **Treat `proxy.ts` as convenience.** It may redirect visitors who have no cookie. It runs on
   prefetches too, so no API calls there, and a changed matcher silently drops coverage.
7. **Treat every Server Action and Route Handler as a public endpoint.** Anyone can send the
   request without your form. Each one validates all its input, bound arguments included, and takes
   the identity from the cookie, never from an argument.
8. **Leave signed-in data uncached on the server.** `'use cache'` is shared by everyone. Use no
   directive, or `'use cache: private'`, which keeps the result only in that person's browser.
   Share only what you can fetch without a token.
9. **Stream what waits.** Put request-time work inside `<Suspense>`, close to the component that
   needs it, so the rest of the page appears at once.
10. **Set `NEXT_PUBLIC_` only on what the world may read.** The value is copied into the
    JavaScript at build time.
11. **Deploy one build to all instances**, with a fixed Server Actions key and a `deploymentId`.
    Otherwise open pages call actions that no longer exist.

## A small example

The data layer. `callApi` adds the session token and is in
[references/data-and-sessions.md](references/data-and-sessions.md):

```ts
// lib/projects.ts
import 'server-only'
import { cache } from 'react'
import { notFound, redirect } from 'next/navigation'
import { z } from 'zod'
import { callApi } from './api'

// z.object drops unknown keys, so extra fields from the API stop here.
const Project = z.object({ id: z.uuid(), name: z.string() })

export const getProject = cache(async (id: string) => {
  if (!z.uuid().safeParse(id).success) notFound()
  const result = await callApi(`/v1/projects/${id}`)
  if (!result.ok) {
    if (result.status === 401) redirect('/login')
    // The same answer for "not yours" and "does not exist".
    if (result.status === 403 || result.status === 404) notFound()
    throw new Error(`Projects API answered ${result.status}`)
  }
  return Project.parse(result.body)
})
```

The page. The fallback is sent at once and the project follows:

```tsx
// app/(app)/projects/[id]/page.tsx
import { Suspense } from 'react'
import { getProject } from '@/lib/projects'
import { RenameForm } from './rename-form'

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
  return (
    <>
      <h1>{project.name}</h1>
      <RenameForm id={project.id} name={project.name} />
    </>
  )
}
```

`RenameForm` and its action are in
[references/actions-and-forms.md](references/actions-and-forms.md).

## Common mistakes

| Mistake | What happens | Instead |
|---|---|---|
| `if (!user) return null` in a layout | the page still runs and its data is in the payload | check in the data layer |
| A `middleware.ts` guard as the only check | actions outside the matcher are open; the file name is deprecated | rule 1, and `proxy.ts` |
| `<Form user={user} />` with the whole object | every field is in the HTML | pass the fields shown |
| `save(userId, data)` as an action | the caller chooses `userId` | read the session |
| The token as an argument of a `'use cache'` function | it is written in plain text into a cache key | do not cache, or `use cache: private` |
| `redirect()` inside `try` | the `catch` swallows it | call it after, or `unstable_rethrow` first |
| A Server Component fetching its own Route Handler | an extra hop, and the build fails | call the data layer |
| Actions used to load data | they run one at a time | read in Server Components |
| A nonce policy with Cache Components | the docs call them incompatible | choose one: [production](references/production.md) |
| `cookies().get()` without `await` | removed in 16 | `(await cookies()).get()` |

## Where to look

| Question | File |
|---|---|
| Layout of the project, server or client, the data layer, cookies, where to check | [data-and-sessions.md](references/data-and-sessions.md) |
| Actions, handlers, forms with pending and error states, files | [actions-and-forms.md](references/actions-and-forms.md) |
| Streaming, loading and error files, redirects, caching, invalidation, sign-out | [rendering-and-caching.md](references/rendering-and-caching.md) |
| Environment variables, CSP, container, several instances, shutdown | [production.md](references/production.md) |
| What to test, versions of each feature, codemods, the official Next.js skills | [testing-and-upgrading.md](references/testing-and-upgrading.md) |

Related skills: [oauth-oidc](../oauth-oidc/SKILL.md) gets the token,
[access-control](../access-control/SKILL.md) decides who may see what,
[zod-contracts](../zod-contracts/SKILL.md) shares schemas with the API,
[web-accessibility](../web-accessibility/SKILL.md) covers the markup, and
[container-images](../container-images/SKILL.md) the image.

Next.js is MIT licensed, © Vercel. Each reference lists its sources. Lines marked "(this pack's
advice)" are conclusions that the sources don't state.
