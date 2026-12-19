# Server Actions, Route Handlers and forms

Every Server Action and Route Handler is a public endpoint. This page covers what Next.js checks
for you, what it doesn't, and how to show pending and error states.

## Which one

| Need | Use |
|---|---|
| A change made from your own UI | Server Action |
| Files, webhooks, callbacks, data the browser polls | Route Handler (`route.ts`) |
| Data for a page | neither: read it in a Server Component |

## What Next.js does for a Server Action

- Accepts only `POST`, and compares the host of `Origin` with `X-Forwarded-Host`, or `Host` when
  that is absent. A mismatch is refused. **A request with no `Origin` header skips this
  comparison.**
- Limits the body to 1 MB (`experimental.serverActions.bodySizeLimit`).
- Uses non-deterministic action IDs and drops unused actions from the client bundle.
- Encrypts the variables that an inline action closes over. The docs advise against relying on
  that alone to hide a value.

None of this authenticates anybody. A form shown only to administrators does not protect its
action, because the POST can be sent without the form.

## What every action does itself

1. **Validate all arguments**, bound ones included. `action.bind(null, id)` is a value from the
   client like any other. TypeScript types do not exist at run time.
2. **Take the identity from the session cookie**, never from an argument.
3. **Accept a reference and the change, not a whole object.** A well-formed object can still name
   a row the caller doesn't own. The API checks the right to change it.
4. **Return only what the UI shows.** Return values are serialized to the browser.
5. **Return expected failures, throw unexpected ones.** Validation errors and a refused change are
   state for the form; a broken API is an exception for `error.tsx`.

```ts
'use server'
import { revalidatePath } from 'next/cache'
import { redirect } from 'next/navigation'
import { z } from 'zod'
import { renameProject } from '@/lib/projects'

export type RenameState = { message: string; name: string }

const Input = z.object({ id: z.uuid(), name: z.string().trim().min(1).max(120) })

export async function renameProjectAction(
  id: string,
  previous: RenameState,
  formData: FormData
): Promise<RenameState> {
  const typed = String(formData.get('name') ?? '')
  const input = Input.safeParse({ id, name: typed })
  if (!input.success) {
    return { message: 'Enter a name of 1 to 120 characters.', name: typed }
  }

  const result = await renameProject(input.data.id, input.data.name)
  if (!result.ok) {
    if (result.status === 401) redirect('/login')
    return { message: 'The project was not renamed.', name: typed }
  }

  revalidatePath('/projects')
  return { message: 'Saved.', name: input.data.name }
}
```

A file with `'use server'` at the top may export only async functions (types are fine), and each
export can be called from outside. Keep helpers in the server-only layer instead.

The same care applies to a file with a `'use cache'` directive at the top: its exported functions
can be imported by a Client Component and then run on the server when called. Put the directive
inside the functions of your data layer, not at the top of the file.

## The form

```tsx
'use client'
import { useActionState } from 'react'
import { renameProjectAction } from './actions'

export function RenameForm({ id, name }: { id: string; name: string }) {
  const [state, formAction, pending] = useActionState(
    renameProjectAction.bind(null, id),
    { message: '', name }
  )
  return (
    <form action={formAction}>
      <label htmlFor="name">Name</label>
      <input id="name" name="name" defaultValue={state.name} required maxLength={120} />
      <button type="submit" disabled={pending}>
        {pending ? 'Saving…' : 'Save'}
      </button>
      <p aria-live="polite">{state.message}</p>
    </form>
  )
}
```

- With `useActionState` the previous state arrives before the form data, after bound arguments.
- React resets uncontrolled fields when the action completes. Return what was typed and use it as
  `defaultValue`, or the person types it again.
- `useFormStatus` gives the pending state to a button, from a component inside the form.
- `useOptimistic` shows the change before the server answers.
- `required` and `maxLength` help the person; only the server's check counts.
- Labels, error association and focus: [web-accessibility](../../web-accessibility/SKILL.md).

**After a change**, an action that calls `revalidatePath`, `updateTag` or `refresh`, changes a
cookie or redirects sends the new UI in the same response; no follow-up fetch is needed. Which
one to call is in [rendering-and-caching.md](rendering-and-caching.md).

**One at a time.** The client sends actions one after another, and `Promise.all` does not change
that. Do parallel work inside one action.

**After a deployment**, an open page may call an action ID that no longer exists ("Failed to find
Server Action"). Offer a retry or reload, and see [production.md](production.md).

## Route Handlers

```ts
// app/api/documents/[id]/file/route.ts
export async function GET(
  _request: Request,
  context: RouteContext<'/api/documents/[id]/file'>
) {
  const id = z.uuid().safeParse((await context.params).id)
  if (!id.success) return new Response('Not found', { status: 404 })

  const file = await openDocumentFile(id.data) // adds the session, asks the API
  if (!file.ok) {
    const status = file.status === 401 ? 401 : file.status >= 500 ? 502 : 404
    return new Response(null, { status })
  }

  return new Response(file.stream, {
    headers: {
      'Content-Type': 'application/octet-stream',
      'Content-Disposition': 'attachment',
      'Cache-Control': 'private, no-store',
      'X-Content-Type-Options': 'nosniff',
    },
  })
}
```

- Answer 401 here rather than redirecting: the caller is code, not a page (this pack's advice).
- `attachment` stops an uploaded HTML or SVG file from running as a page on your origin.
- Never send `Cache-Control: public` on something a check protects. A CDN then answers without
  calling the handler, so the check never runs.
- Don't put `error.message` from an exception in a response.
- The `Origin` comparison is documented for Server Actions, not for Route Handlers. A handler
  that changes data with a cookie session needs its own CSRF defence (this pack's advice; see
  [owasp-asvs](../../owasp-asvs/SKILL.md)).
- `request.json()` reads the whole body first. Limit size at the reverse proxy.
- Large uploads: let the browser send them straight to storage with a short-lived URL that the
  server creates after checking the person. If Proxy runs on an upload route, bodies over 10 MB
  are **truncated, not refused**: exclude the route in the matcher.
- A redirect target taken from the query must be compared with your own origin first.
- Rate limits counted in memory are per instance. Keep the counts in a shared store.

`RouteContext`, `PageProps` and `LayoutProps` are global types written by `next dev`,
`next build` or `next typegen`.

## Sources

Next.js docs at `e3a124e` (MIT):

- [server-actions](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/server-actions.mdx): protections, one response, sequential dispatch, references not objects
- [serverActions config](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/05-config/01-next-config-js/serverActions.mdx): host comparison, missing `Origin`, body limit
- [data-security](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/data-security.mdx): closures, return values, checks in each action
- [use-server](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/01-directives/use-server.mdx) and [use-cache](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/01-directives/use-cache.mdx): what file-level directives export
- [forms](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/forms.mdx) and [error handling](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/01-getting-started/10-error-handling.mdx): form state, expected errors
- [backend-for-frontend](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/backend-for-frontend.mdx): files, public caching, redirects, rate limits, truncation
- [route](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/03-file-conventions/route.mdx): handlers, `RouteContext`, body reading
