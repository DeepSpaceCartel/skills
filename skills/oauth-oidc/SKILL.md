---
name: oauth-oidc
description: Signing people in and protecting an API with OAuth 2 and OpenID Connect, with Keycloak as the worked identity provider - project-agnostic. Covers the authorization code flow with PKCE, the grants no longer allowed (implicit, password), state, nonce and exact redirect addresses; backend-for-frontend versus tokens in the browser, session cookies; access, ID and refresh tokens, rotation; API scopes and audiences; checking a JWT access token with jose (algorithm, issuer, audience, expiry, type, key rotation, failing closed); revocation, introspection, logout; client credentials between services; Keycloak realms, clients, client scopes, audience mappers, social login and account linking. Use when adding sign-in, choosing a flow or where tokens live, naming scopes, validating bearer tokens, configuring Keycloak, linking social accounts. Not for deciding which records a user may see (see access-control), Next.js session code (see nextjs) or the wider checklist (see owasp-asvs).
---

# OAuth 2 and OpenID Connect

OAuth lets a client app call an API with an access token. OpenID Connect
adds an ID token that tells the client who signed in. Written 2026-12-18
against RFC 9700 (security best practice), RFC 9068 (JWT access tokens),
RFC 8725 (JWT best practice), RFC 10017 (browser apps), `jose` 6.3.1 and
the Keycloak docs on `main`. OAuth 2.1 is still a draft and is marked so
wherever it is used.

## Rules

**Signing in**

1. **Use the authorization code flow with PKCE, method `S256`, for every
   client.** Public clients must; for confidential ones it is recommended
   (RFC 9700 §2.1.1). A stolen code is useless without the verifier.
2. **Never use the password grant** (§2.4: MUST NOT). It hands the password
   to the client and does not fit two-factor sign-in. **Don't use the
   implicit grant** (§2.1.2): it puts access tokens in URLs.
3. **Register complete redirect addresses, no wildcards.** The comparison
   is an exact string match (§2.1, §4.1.3). A loose pattern lets an
   attacker receive the code.
4. **Tie each sign-in to the browser that started it.** Make a fresh PKCE
   verifier, `state` and `nonce` each time; check them on return
   (§2.1.1, §4.7.1). Otherwise someone can sign your user in to the
   attacker's account.

**Holding tokens**

5. **Keep tokens out of the browser.** Let a backend (a
   backend-for-frontend, BFF) hold them and give the browser a session
   cookie. RFC 10017 §6.1.4.3 strongly recommends this for business apps
   and personal data, because a script injected into the page then finds
   no token to steal.
6. **Use each token for its own job.** The ID token is for the client. The
   access token is for the API, and the client must not read inside it
   (RFC 9068 §6). The refresh token goes only to the identity provider.
7. **Keep access tokens short-lived.** A JWT checked locally stays good
   until `exp`, even after logout or revocation.

**Protecting the API**

8. **Check every token on every request:** signature with an allowed
   algorithm, issuer, audience, expiry and type (RFC 9068 §4). A valid
   signature alone proves only that your identity provider made the token,
   perhaps for another API.
9. **A scope says what the client app may do, not what the user may see.**
   `documents:read` lets the app read documents on the user's behalf. Which
   documents is a second check: [access-control](../access-control/SKILL.md).
   Both must pass.
10. **Fail closed.** If the keys can't be fetched or a check throws, refuse
    the request. Never fall back to decoding the token without verifying it.

**Accounts**

11. **Identify a user by issuer plus `sub`, not by email.** Emails change.
    Don't link a social login to an existing account only because the
    addresses match: see [keycloak.md](references/keycloak.md#account-linking).

## Worked example: an API that checks its tokens

A web app asks for `openid documents:read`. The identity provider issues an
access token with `aud: "documents-api"`. The API does this:

```ts
import { createRemoteJWKSet, jwtVerify } from 'jose'

const issuer = 'https://id.example.com/realms/acme'
const keys = createRemoteJWKSet(new URL(`${issuer}/protocol/openid-connect/certs`))

export async function readScopes(token: string) {
  const { payload } = await jwtVerify(token, keys, {
    algorithms: ['RS256'],      // only what this issuer signs with
    issuer,                     // exact match
    audience: 'documents-api',  // this API, not the web app
    typ: 'at+jwt',              // refuses ID tokens
    requiredClaims: ['exp', 'sub'],
  })
  const scope = typeof payload.scope === 'string' ? payload.scope : ''
  return { subject: payload.sub, scopes: new Set(scope.split(' ').filter(Boolean)) }
}
```

`jwtVerify` throws on any failure. Then:

| Situation | Answer |
|---|---|
| No token | 401 with `WWW-Authenticate: Bearer`, no error code |
| Token fails a check | 401, `error="invalid_token"` |
| Token is fine, scope missing | 403, `error="insufficient_scope"` |
| Scope is fine, this user may not see this document | the access-control decision |

Two surprises with Keycloak's defaults:

- The token header says `JWT`, not `at+jwt`, until you turn on a client
  setting. The `typ` check above refuses those tokens.
- `aud` names your API only after you add an audience, through a mapper or
  the API's client roles.

Both are covered in [keycloak.md](references/keycloak.md). The full version,
with error handling, is in
[api-token-validation.md](references/api-token-validation.md).

## Pick the setup

| You have | Use |
|---|---|
| A web app with a server | Code flow, confidential client, session cookie |
| A single-page app with personal or business data | BFF |
| A single-page app and no backend possible | Code flow as a public client, rotated refresh tokens; write down the accepted risk (this pack's advice) |
| A mobile or desktop app | Code flow as a public client; loopback address with any port for desktop |
| A service calling a service | Client credentials, confidential client only |
| Only your own frontend and API on one domain | Perhaps no OAuth between them: OIDC sign-in plus a session cookie (RFC 10017 §7.1) |

## Common mistakes

- Sending the ID token to the API. It proves sign-in to the client, carries
  the client as its audience, and says nothing about API access.
- Checking the signature but not `aud`. A token for a low-value service
  then works on yours.
- Omitting `algorithms`. `jose` then accepts every algorithm that fits the
  key; RFC 8725 §3.2 wants your application to decide.
- Taking the key address from the token's `jku` header. The attacker writes
  that header. Use the address from your own configuration.
- Treating `admin` in a scope as a user role. Scopes limit the app; roles
  describe the user.
- Expecting logout to stop access tokens already issued. It stops refresh;
  the access token runs out on its own.
- Putting a client secret in browser or mobile code. Anyone can extract it,
  so the client is public whatever the setting says.
- Letting a login's "return to" parameter hold any address. That is an open
  redirector (RFC 9700 §4.11.1); accept only relative or allowed addresses.

## Where to look

| Reference | Covers |
|---|---|
| [flows.md](references/flows.md) | Code flow with PKCE step by step, banned grants, `state` and `nonce`, redirect addresses, several identity providers, client credentials |
| [browser-apps.md](references/browser-apps.md) | BFF, token-mediating backend or tokens in the browser; cookies, CSRF, proxy rules, session timeouts |
| [tokens-and-scopes.md](references/tokens-and-scopes.md) | Access, ID and refresh tokens, rotation, naming scopes, audiences, calls from service to service |
| [api-token-validation.md](references/api-token-validation.md) | Full `jose` verification, algorithms, key rotation, errors, revocation, introspection, NestJS |
| [keycloak.md](references/keycloak.md) | Realms, clients, client scopes, audience, roles, lifetimes, logout, social login, account linking |

Related skills: [access-control](../access-control/SKILL.md),
[nextjs](../nextjs/SKILL.md), [owasp-asvs](../owasp-asvs/SKILL.md)
(chapters V7, V9 and V10), [rfc9457](../rfc9457/SKILL.md) for error bodies.
