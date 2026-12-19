# Browser apps and sessions

## Contents

Three architectures, what a BFF does, cookies, CSRF, proxy rules, session
lifetime, when tokens must live in the browser, when OAuth isn't needed.

## Three architectures

RFC 10017 §6 describes three, from safest to least safe. The question is
what an attacker gets after running script in your page (XSS).

| | BFF (§6.1) | Token-mediating backend (§6.2) | Browser is the client (§6.3) |
|---|---|---|---|
| Who holds the refresh token | Backend | Backend | Browser |
| Who holds the access token | Backend | Browser | Browser |
| Client type | Confidential | Confidential | Public |
| Attacker can steal tokens | No | Access token | Both |
| Attacker can get new tokens with a silent sign-in | No | No | Yes |
| Attacker can act through the open page | Yes | Yes | Yes |
| Cost | Every API call goes through it | Small backend | No backend |

The last attack works against any web app. A BFF limits the damage to it.

The silent sign-in in the third column is the important one (§5.1.3). The
attacker starts a new code flow in a hidden frame, using the user's existing
session at the identity provider. Hiding your tokens in a worker, shortening
them, rotating them or binding them with DPoP (tokens tied to a key) does
not stop it.

RFC 10017 strongly recommends the BFF for business apps, sensitive apps and
personal data (§6.1.4.3), and does not recommend the browser-only client for
them (§6.3.4.3).

## What a BFF does

1. `GET /auth/session`: is there a session, and who is it?
2. `GET /auth/login`: a page navigation that starts the code flow.
3. `GET /auth/callback`: exchanges the code as a confidential client, stores
   the tokens, sets the session cookie, redirects into the app.
4. `/api/...`: finds the session, removes the cookie, adds the access token,
   forwards the call.
5. `POST /auth/logout`.

The paths are examples; RFC 10017 §6.1.2.1 names the roles, not the paths.

The BFF must be a confidential client and must use the code grant (§6.1.3.1).
It refreshes expired access tokens itself. When a refresh token stops
working, end the session too (§6.1.2.2).

**Where the tokens sit** (§6.1.2.3): in a server-side store, with only an id
in the cookie, or inside the cookie itself. A store lets you end one session
at will. If the cookie carries tokens, encrypt its contents (§6.1.3.2).

## The session cookie

```http
Set-Cookie: __Host-session=<random id>; Secure; HttpOnly; SameSite=Strict; Path=/
```

| Attribute | RFC 10017 §6.1.3.2 | Why |
|---|---|---|
| `Secure` | MUST | Never sent over plain HTTP |
| `HttpOnly` | MUST | Script can't read it |
| `SameSite=Strict` | SHOULD | Not sent on requests from other sites |
| `Path=/`, no `Domain` | SHOULD | Not shared with subdomains |
| Name prefix | SHOULD | The browser enforces the attributes |

- RFC 10017 gives `__Host-Http-` as its example prefix; that one comes from a
  separate draft. OWASP recommends `__Host-`, used above.
- Make the id with a cryptographically secure generator, at least 128 bits,
  and put no meaning in it (OWASP).
- **Issue a new id at sign-in** and after any change of privilege. Otherwise
  an attacker who planted an id before sign-in shares the session (session
  fixation, OWASP).
- If someone might read your session store, keep a hash of the secret part
  instead of the value (OWASP).

**The callback needs a second cookie.** The return from the identity
provider is a navigation from another site, so a `Strict` cookie is not sent
with it. Hold the sign-in transaction in its own short-lived cookie with
`SameSite=Lax`, which is sent on such navigations, and keep `Strict` for the
session (this pack's advice, from OWASP's description of the two values).

## CSRF

The browser adds the cookie by itself, so a BFF must defend against forged
requests (§6.1.3.3). `SameSite=Strict` is not enough when other apps share
your site: `a.example.com` and `b.example.com` count as the same site, so a
taken-over subdomain can send requests with the cookie.

Ask for a fixed custom header on every API call, such as `X-App: 1`, and
refuse calls without it. Another origin can't send a custom header without a
preflight request, which your CORS policy refuses (§6.1.3.3.2). Serve the
app and the BFF from one origin and your own calls need no preflight.

Your framework's anti-forgery token is a fair alternative (§6.1.3.3.3).
Never change data on a `GET` (this pack's advice: a `SameSite=Lax` cookie is
still sent on those navigations).

## Proxy rules

A BFF attaches a user's token to outgoing calls. If a caller can choose the
destination, the token goes to them. So (§6.1.3.6):

- Keep a fixed list of target hosts and paths. Don't build a target address
  from user input.
- Limit the HTTP methods per route.
- Don't forward the session cookie.

Also check rate limits at the API: all users now arrive from the BFF's
address (§6.1.3.5).

## Session lifetime and logout

There are three lifetimes: your app's session, the identity provider's
session, and the tokens.

- Enforce an idle limit and an absolute limit on the server. A limit kept
  only in the browser can be edited (OWASP). OWASP mentions 15 to 30 minutes
  idle for low-risk apps and 4 to 8 hours absolute for an office day, as
  examples.
- Match the app session to the refresh token's maximum lifetime (§6.1.2.2).
- On logout, delete the session on the server. Clearing the cookie leaves a
  stolen copy working (OWASP).
- Then decide whether to end the identity provider's session as well. If you
  don't, the next sign-in may go through without a password. See
  [keycloak.md](keycloak.md#logout).
- Send `Cache-Control: no-store` with private session data (OWASP).

## If tokens must live in the browser

- Register a public client. Use PKCE (§6.3.2.1).
- Refresh tokens must rotate or be bound to a key. They need a maximum
  lifetime or an idle expiry, and rotation must not extend a fixed lifetime
  (§6.3.2.3).
- OWASP says never to put tokens in `localStorage` or `sessionStorage`: one
  injected script reads them all. Memory is better, and a worker isolates
  them more.
- Don't store tokens in cookies from JavaScript. The browser then sends them
  to the app's own host as well (§8.1).
- Ask for few scopes and short lifetimes, one API per token (§9.1).
- Use one origin per app (§9.4).
- Be honest in the design notes: none of this stops a silent new sign-in
  after XSS.

## When OAuth between frontend and API isn't needed

If one frontend talks to one API on one domain, sign the user in with OpenID
Connect and then use an ordinary cookie session between the two (§7.1). Add
tokens when a second client, such as a mobile app or a partner, needs the
API.

For the session code in Next.js, see [nextjs](../../nextjs/SKILL.md).

## Sources

- [RFC 10017, OAuth 2.0 for Browser-Based Applications](https://github.com/oauth-wg/oauth-browser-based-apps/blob/1f55ff518e6da46d45ac13a0bc9de7089b2f04c0/draft-ietf-oauth-browser-based-apps.md):
  all § numbers on this page. Its repository still holds the text under its
  draft name; the [README](https://github.com/oauth-wg/oauth-browser-based-apps/blob/1f55ff518e6da46d45ac13a0bc9de7089b2f04c0/README.md)
  gives the RFC number. Section numbers were counted from the headings at
  this commit.
- [OWASP Session Management cheat sheet](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Session_Management_Cheat_Sheet.md)
  (CC BY-SA 4.0): cookie attributes and prefixes, id strength and renewal,
  timeouts, web storage, caching.
