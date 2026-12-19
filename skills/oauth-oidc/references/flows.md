# Flows

## Contents

Roles, the code flow with PKCE, `state` and `nonce`, redirect addresses,
grants not to use, several identity providers, client credentials.

## Roles

| OAuth name | In plain words |
|---|---|
| Authorization server | The identity provider, such as Keycloak |
| Client | The app that asks for tokens: a web server, a single-page app, a job |
| Resource server | Your API |
| Resource owner | Usually the user |

A **confidential** client has credentials at the authorization server. A
**public** client has none, because it runs where users can read its code.
A secret shipped to a browser is not a secret, so it proves nothing
(RFC 10017 §6.3.3.1).

## Authorization code with PKCE

1. The client makes a random `code_verifier` and sends the browser to the
   authorization endpoint with its SHA-256 hash, the `code_challenge`.
2. The user signs in at the identity provider, never in the client.
3. The browser returns to the redirect address with a one-time `code`.
4. The client sends the code and the `code_verifier` to the token endpoint.
   A confidential client also authenticates itself.
5. The client receives an access token, with `openid` an ID token, and
   perhaps a refresh token.

The OAuth 2.1 draft recommends 32 random bytes, base64url-encoded, for the
verifier. That gives 43 characters, the shortest length allowed.

```ts
import { createHash, randomBytes } from 'node:crypto'

export function startLogin() {
  const verifier = randomBytes(32).toString('base64url')
  const state = randomBytes(32).toString('base64url')
  const nonce = randomBytes(32).toString('base64url')
  const challenge = createHash('sha256').update(verifier, 'ascii').digest('base64url')

  const url = new URL('https://id.example.com/realms/acme/protocol/openid-connect/auth')
  url.search = new URLSearchParams({
    response_type: 'code',
    client_id: 'documents-web',
    redirect_uri: 'https://app.example.com/auth/callback',
    scope: 'openid documents:read',
    code_challenge: challenge,
    code_challenge_method: 'S256',
    state,
    nonce,
  }).toString()

  // Keep these on the server, under a one-time id held in this browser's cookie.
  return { url, transaction: { verifier, state, nonce } }
}
```

This shows what the parameters are. In an application, use a maintained
OpenID Connect library for the whole exchange (this pack's advice).

- Use `S256`. It is the only method that doesn't reveal the verifier in the
  request (RFC 9700 §2.1.1). The OAuth 2.1 draft removes `plain`.
- Prefer a server that requires PKCE for the client. If PKCE is optional,
  the server must refuse a verifier for a code issued without a challenge,
  or an attacker can strip it out (§4.8.2).
- Read the endpoints from the provider's metadata instead of typing them in.
  It prevents wrong addresses and helps key rotation (§2.6).

## `state`, `nonce` and PKCE

All three can stop a forged return to your callback (cross-site request
forgery, CSRF). They differ in the rest:

| Value | Who checks it | What it adds |
|---|---|---|
| `code_verifier` | Authorization server | Also stops a stolen or injected code |
| `state` | Client | Links the return to this browser; can refer to application state |
| `nonce` | Client, in the ID token | Links the ID token to this sign-in |

- You may rely on PKCE alone for CSRF only after making sure the server
  supports it. Otherwise `state` or `nonce` is required (§2.1, §4.7.1).
- Checking all three costs little, and many libraries do it (this pack's
  advice).
- `nonce` doesn't protect a public client's code: a thief can call the
  token endpoint directly (§4.5.3.2). Public clients need PKCE.
- If you rely on `nonce`, use no token from the response until it matches.
- If `state` carries data, such as the page to return to, protect it against
  tampering by binding it to the session or signing it (§4.7.1). Don't put
  private data in it.

## Redirect addresses

- The server compares the whole string (§4.1.3). Only native apps on a
  loopback address may vary the port.
- Use `https`. Plain `http` is allowed only for that loopback case (§2.6).
- Don't register `https://*.example.com/*`. One abandoned subdomain is then
  enough to collect codes (§4.1.1).
- Register each environment's address on its own client, so a development
  address never works in production (this pack's advice).
- Load no third-party content on the callback page: the address contains
  the code and can leak in the `Referer` header (§4.2.4).
- Your own "return to" parameter must accept only known targets (§4.11.1).

## Grants not to use

| Grant | Status | Use instead |
|---|---|---|
| Implicit (`response_type=token`) | SHOULD NOT (RFC 9700 §2.1.2); browser apps MUST NOT (RFC 10017 §7.2); gone from the OAuth 2.1 draft | Code with PKCE |
| Password (`grant_type=password`) | MUST NOT (RFC 9700 §2.4) | Code with PKCE; client credentials for machines |

People still reach for the password grant in tests and scripts. For a
script with no user, use client credentials.

The device grant, for TVs and command-line tools, is open to phishing: an
attacker starts it and sends the victim the code. Enable it only for clients
that can't show a browser (OWASP OAuth2 cheat sheet, rule 17).

## Several identity providers

A client that talks to more than one authorization server needs a defence
against mix-up, where one server tricks the client into handing over another
server's code (§4.4.2):

- Remember, per sign-in, which issuer you sent the user to.
- Compare it with the `iss` in the response and stop on a mismatch.
- If no issuer comes back, use a different redirect address per issuer. This
  is the weaker option.

If one Keycloak brokers Google and others, your app still has one issuer:
Keycloak.

## Client credentials

For a service acting for itself, with no user:

```http
POST /realms/acme/protocol/openid-connect/token HTTP/1.1
Host: id.example.com
Authorization: Basic <client id and secret>
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&scope=documents:read
```

- Only confidential clients may use it (OAuth 2.1 draft, "Client Credentials
  Grant").
- Prefer a signed JWT or mutual TLS to a shared secret. The server then
  stores no secret that could leak (RFC 9700 §2.5).
- There is no refresh token in Keycloak's answer. Ask again when the access
  token expires.
- Here `sub` identifies the client, not a person. The API must not confuse
  the two (§4.15).
- Give each service its own client with only the scopes it needs, so one
  leaked secret can be withdrawn alone (this pack's advice).

## Sources

- RFC 9700 (https://www.rfc-editor.org/rfc/rfc9700): §2.1 to §2.6, §4.1,
  §4.2.4, §4.4.2, §4.5.3, §4.7.1, §4.8, §4.11.1, §4.15.
- [OAuth 2.1, an Internet-Draft](https://github.com/oauth-wg/oauth-v2-1/blob/bcaaf0fb7763ea46efbeb99671f2e91ae4ba7eb7/draft-ietf-oauth-v2-1.md):
  client types, verifier length, removal of `plain` and implicit, client
  credentials. It may still change.
- [RFC 10017 source](https://github.com/oauth-wg/oauth-browser-based-apps/blob/1f55ff518e6da46d45ac13a0bc9de7089b2f04c0/draft-ietf-oauth-browser-based-apps.md):
  §6.3.3.1, §7.2, §7.3. Section numbers were counted from the headings at this
  commit.
- [OWASP OAuth2 cheat sheet](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/OAuth2_Cheat_Sheet.md)
  (CC BY-SA 4.0): device grant.
- [Keycloak service accounts](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/managing-clients/oidc/proc-using-a-service-account.adoc):
  token request, no refresh token.
