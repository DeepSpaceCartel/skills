# Production: environment, headers, containers

Running the front end yourself: what reaches the browser, the content security policy, the image,
and several copies side by side.

## Environment variables

- `NEXT_PUBLIC_` values are copied into the JavaScript **at build time** and stay frozen. One image
  promoted through several environments carries the values of the build.
- Other variables never reach the browser: reading one there gives an empty string.
- Only literal access is inlined. `process.env[name]` is not.
- To read a server variable at run time with one image for all environments, read it during request
  work, for example after `await connection()`.
- `.env` and `.env.production` are copied into the standalone output. Keep secrets out of them, list
  them in `.dockerignore`, and give secrets to the container when it starts.

## Content security policy: choose first

A strict policy uses a nonce per request. That needs request-time rendering of every page, and the
docs state that Partial Prerendering is incompatible with nonces. Cache Components renders that
way. So there is a choice to record (this pack's advice):

| | Policy | Price |
|---|---|---|
| Cache Components | static header with `'unsafe-inline'` scripts | an injected inline script would run |
| Nonces | strict, set in `proxy.ts` | no Cache Components, every page rendered per request |
| `experimental.sri` | hashes at build time | experimental |

The static one goes in `next.config.ts`:

```ts
const isDev = process.env.NODE_ENV === 'development'
const csp = [
  "default-src 'self'",
  `script-src 'self' 'unsafe-inline'${isDev ? " 'unsafe-eval'" : ''}`,
  "style-src 'self' 'unsafe-inline'",
  "img-src 'self' blob: data:",
  "object-src 'none'",
  "base-uri 'self'",
  "form-action 'self'",
  "frame-ancestors 'none'",
].join('; ')

const nextConfig: NextConfig = {
  async headers() {
    return [{
      source: '/(.*)',
      headers: [
        { key: 'Content-Security-Policy', value: csp },
        { key: 'X-Content-Type-Options', value: 'nosniff' },
        { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
      ],
    }]
  },
}
```

Even this one blocks scripts from other hosts, framing, and forms posting elsewhere.
`'unsafe-eval'` is for development only.

For nonces, `proxy.ts` makes the value and sets the policy on the **request** headers, where Next.js
reads the nonce for its own scripts, and on the response. In Proxy,
`NextResponse.next({ request: { headers } })` passes headers to the page;
`NextResponse.next({ headers })` sends them to the browser. Mixing them up leaks them.

The docs' headers page also lists `Strict-Transport-Security` and `Permissions-Policy`. Which
protections to require: [owasp-asvs](../../owasp-asvs/SKILL.md).

## The container

```ts
const nextConfig: NextConfig = {
  output: 'standalone',
  deploymentId: process.env.RELEASE_ID,
}
```

- `output: 'standalone'` writes `.next/standalone` with the traced dependencies and a `server.js`.
  Copy `public` and `.next/static` next to it yourself, or serve them from a CDN.
- Start it with `node server.js`, with `HOSTNAME=0.0.0.0` so it listens outside the container, and
  `PORT` if not 3000.
- In a monorepo set `outputFileTracingRoot` to the repository root, or files above the app are
  missing from the output.
- The official example uses several stages, the `node` user and an exec-form `CMD`, so signals
  reach Node. The rest is in [container-images](../../container-images/SKILL.md).
- Put a reverse proxy in front. The docs give it malformed requests, slow connections, body limits
  and rate limits.
- Streaming needs a proxy that does not buffer. For nginx send `X-Accel-Buffering: no`.

## Several instances, and rollouts

1. **Deploy one build.** Build once and run the same output everywhere. Separate builds have
   different action IDs and asset names.
2. **Fix the Server Actions key.** Each build makes a new encryption key unless
   `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` is set **at build time** (base64 of 16, 24 or 32 bytes). The
   key is embedded in the build output. Treat the image as holding a secret, and pass the key as a
   build secret, not a build argument (this pack's advice).
3. **Set `deploymentId`**, or `NEXT_DEPLOYMENT_ID`, which wins. When an open page meets another
   version, the client does a full page load instead of mixing two versions. Unsaved input on the
   page is lost.
4. **Keep old assets for a while**, or an open page asks for files that are gone (this pack's
   advice).
5. **Share the cache, or accept the difference.** By default each instance has its own in memory, so
   a tag expired on one stays alive on the others.

There are two similar settings:

| Setting | Handles |
|---|---|
| `cacheHandlers` (plural) | `use cache` and `use cache: remote` |
| `cacheHandler` (singular) | ISR pages, Route Handler responses, and optimized images with `images.customCacheHandler` |

A custom handler in `cacheHandlers` shares invalidation through `updateTags` and `refreshTags`. Its
`get` should return `undefined` on a store error, so an outage is a cache miss.
`cacheMaxMemorySize` (50 MB by default) limits the memory of the built-in one. If all signed-in data
is uncached, you may not need any of this.

A CDN in front does not learn about on-demand revalidation. Pages rendered per request are sent
with `private, no-cache, no-store`; don't override that for signed-in pages.

## Shutting down

On `SIGTERM` or `SIGINT` the server stops taking connections, finishes what is running, and lets
`after()` callbacks complete. Give it time: the docs suggest 10 to 30 seconds. Probes and grace
periods: [kubernetes](../../kubernetes/SKILL.md).

`after()` work is lost if the process dies. Anything that must happen belongs in the API or in a
queue (this pack's advice).

## Sources

Next.js at `e3a124e` (MIT):

- [environment-variables](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/environment-variables.mdx): prefix, inlining, run-time reads
- [content-security-policy](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/content-security-policy.mdx): nonces, PPR, static policy, SRI
- [headers config](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/05-config/01-next-config-js/headers.mdx): other headers
- [NextResponse](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/04-functions/next-response.mdx): request and response headers in Proxy
- [output](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/05-config/01-next-config-js/output.mdx): standalone, tracing root, env files
- [self-hosting](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/self-hosting.mdx): reverse proxy, instances, key, skew, streaming, shutdown
- [data-security](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/data-security.mdx): the encryption key
- [deploymentId](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/05-config/01-next-config-js/deploymentId.mdx): version skew
- [cacheHandlers](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/05-config/01-next-config-js/cacheHandlers.mdx): the plural setting and its methods
- [incrementalCacheHandlerPath](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/05-config/01-next-config-js/incrementalCacheHandlerPath.mdx): the singular one
- [cacheMaxMemorySize](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/05-config/01-next-config-js/cacheMaxMemorySize.mdx): the memory limit
- [cdn-caching](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/02-guides/cdn-caching.mdx): response headers, revalidation and CDNs
- [after](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/docs/01-app/03-api-reference/04-functions/after.mdx): callbacks
- [with-docker example](https://github.com/vercel/next.js/blob/e3a124e1f3b7d8bf37bbc615f1976ab2ca70212d/examples/with-docker/Dockerfile): stages, user, command
