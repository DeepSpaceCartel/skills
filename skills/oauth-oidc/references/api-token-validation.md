# Checking access tokens in an API

## Contents

The checks, full code, how keys are fetched, choosing algorithms, answers to
the client, revocation and introspection, NestJS, tests to write.

## The checks

RFC 9068 §4 lists what an API must do with a JWT access token:

| Check | `jwtVerify` option | What it stops |
|---|---|---|
| `typ` is `at+jwt` | `typ` | An ID token used as an access token |
| Issuer matches exactly | `issuer` | Tokens from another realm or server |
| Audience includes this API | `audience` | Tokens meant for another API |
| Signature, allowed algorithm, issuer's key | `algorithms`, the key set | Forged tokens |
| Not expired | always when `exp` is present | Old tokens |

`jose` checks `exp` if the token has one. Put `exp` in `requiredClaims` so a
token without it is refused. `issuer`, `audience`, `subject` and `typ` each
make their value required. Leave an option out and that check is not done.

## Full code

```ts
import { createRemoteJWKSet, errors, jwtVerify } from 'jose'

const issuer = 'https://id.example.com/realms/acme' // exact string, from discovery
const audience = 'documents-api' // this API's own identifier
const keys = createRemoteJWKSet(new URL(`${issuer}/protocol/openid-connect/certs`))

export type Caller = { subject: string; scopes: ReadonlySet<string> }

export class TokenRefused extends Error {}
export class KeysUnavailable extends Error {}

export async function verifyAccessToken(token: string): Promise<Caller> {
  try {
    const { payload } = await jwtVerify(token, keys, {
      algorithms: ['RS256'], // only what this issuer signs with
      issuer,
      audience,
      typ: 'at+jwt', // an ID token fails here
      requiredClaims: ['exp', 'sub'],
      clockTolerance: '30s',
    })
    if (!payload.sub) throw new TokenRefused('empty sub')
    const scope = typeof payload['scope'] === 'string' ? payload['scope'] : ''
    return { subject: payload.sub, scopes: new Set(scope.split(' ').filter(Boolean)) }
  } catch (error) {
    if (error instanceof TokenRefused) throw error
    if (isTokenFault(error)) throw new TokenRefused('invalid token', { cause: error })
    throw new KeysUnavailable('cannot check tokens now', { cause: error })
  }
}

function isTokenFault(error: unknown): boolean {
  return (
    error instanceof errors.JWTExpired ||
    error instanceof errors.JWTClaimValidationFailed ||
    error instanceof errors.JWTInvalid ||
    error instanceof errors.JWSInvalid ||
    error instanceof errors.JWSSignatureVerificationFailed ||
    error instanceof errors.JOSEAlgNotAllowed ||
    error instanceof errors.JOSENotSupported ||
    error instanceof errors.JWKSNoMatchingKey ||
    error instanceof errors.JWKSMultipleMatchingKeys // no `kid`, several keys
  )
}
```

`JWTExpired` is not a kind of `JWTClaimValidationFailed`, so name both. Any
other error means the check could not be made, and the request is still
refused. The split only chooses between 401 and 503.

Call it in one place that every route passes through:

```ts
export async function authorize(request: Request, needed: string): Promise<Caller | Response> {
  const match = /^Bearer ([^ ]+)$/i.exec(request.headers.get('authorization') ?? '')
  const token = match?.[1]
  if (!token) return refuse(401, 'Bearer') // no token sent: no error code

  let caller: Caller
  try {
    caller = await verifyAccessToken(token)
  } catch (error) {
    if (error instanceof TokenRefused) return refuse(401, 'Bearer error="invalid_token"')
    if (error instanceof KeysUnavailable) return new Response(null, { status: 503 })
    throw error
  }
  if (!caller.scopes.has(needed)) {
    return refuse(403, `Bearer error="insufficient_scope", scope="${needed}"`)
  }
  return caller // next: may this subject see this document?
}

function refuse(status: 401 | 403, challenge: string): Response {
  return new Response(null, { status, headers: { 'WWW-Authenticate': challenge } })
}
```

The two codes and statuses come from the OAuth 2.1 draft, "Error Codes"; the
503 is this pack's advice.

## How keys are fetched

`createRemoteJWKSet` downloads the issuer's public keys and picks one by the
token's `kid` and `alg`. The cache lives in the returned function, so create
it once per process, not per request (this pack's advice).

| Option | Default | Meaning |
|---|---|---|
| `cacheMaxAge` | 10 minutes | Fetch again after this |
| `cooldownDuration` | 30 seconds | An unknown `kid` triggers no new fetch within this time |
| `timeoutDuration` | 5 seconds | Then verification fails |

- **Rotation works by itself** if the issuer publishes a new key before it
  signs with it and keeps the old one until old tokens have expired.
- The cooldown stops an attacker from causing a fetch per request with
  invented `kid` values. Don't set it to zero (this pack's advice).
- A removed key is trusted until the cache expires. After a key leak, restart
  the API or call `keys.reload()` (this pack's advice).
- Use the key address from the issuer's metadata or your configuration.
  Never use `jku`, `x5u` or `jwk` from the token (RFC 8725 §3.10, OWASP).
- With several issuers, keep one key set per issuer and choose it by the
  allowed `iss`. Never merge them: a token could claim one issuer and be
  signed by another (OWASP).

## Choosing algorithms

List exactly what your issuer signs with (RFC 8725 §3.1, §3.2). Never mix
shared-secret (`HS256`) and public-key algorithms in one list: that mix is
how a public key gets used as a secret (§2.1).

The sources disagree on which to prefer:

- RFC 9068 §2.1 makes support for `RS256` mandatory on both sides.
- OWASP's JWT cheat sheet marks `RS256` and `ES256` "not recommended" and
  prefers `ES384`, or `PS256` and up as a fallback, with post-quantum
  ML-DSA coming.

Start from what your issuer and all your verifiers support. To change, let
verifiers accept the new algorithm first, then switch signing, then remove
the old one (OWASP).

## Revocation

A JWT is checked without asking the issuer, so the API doesn't learn that it
was revoked. Choose per API:

| Approach | Access ends after | Cost |
|---|---|---|
| Short lifetime | The rest of the lifetime | More refreshes |
| Introspection: ask the issuer about each token | At once | A network call; the issuer must be up |
| Deny list of `jti` plus `iss` | At once, where the list is read | A shared store |
| Load the user or membership from your database | At once for that user | A query you often make anyway |

- Short lifetimes plus loading the user per request covers most apps (this
  pack's advice). Use introspection for the few routes where minutes matter.
- If introspection fails or answers `active: false`, refuse.
- Don't key a deny list on the token text or its hash. The same token can be
  written in other ways that still verify (OWASP).
- Token Status List, a draft, lets an issuer publish revoked tokens as a
  compact list (OWASP).

## NestJS

`@nestjs/authentication` (0.1.x) has a `JwtBearerProvider`. To accept tokens
from another issuer, give it the issuer's `jwks` address with `issuer` and
`audience`; both are required. It accepts `RS256` and `ES256` unless you set
`algorithms`, and refuses `HS` algorithms with a `jwks`. It registers a
global guard, so a route is closed unless marked `@Public()`. Load the user
in `validate()`, so a deleted user is refused at once. The docs read for
this skill don't say whether it checks the token's `typ`.

## Tests to write

Sign test tokens with `SignJWT` and a generated key. Cover: valid; wrong
issuer; wrong audience; no audience; expired; no `exp`; wrong `typ`; unknown
`kid`; no `kid`; a second published key; another key with the right `kid`; an algorithm off the list; `none`;
missing scope; no token; and keys unreachable. Only the valid token and the
one signed with the second published key may pass. The code above passed these on 2026-12-18 with `jose` 6.3.1.
There, `typ` also accepted `at+JWT` and `application/at+jwt`.

## Sources

- RFC 9068 (https://www.rfc-editor.org/rfc/rfc9068): §2.1, §4.
- RFC 8725 (https://www.rfc-editor.org/rfc/rfc8725): §2.1, §3.1, §3.2, §3.10.
- [OAuth 2.1, an Internet-Draft](https://github.com/oauth-wg/oauth-v2-1/blob/bcaaf0fb7763ea46efbeb99671f2e91ae4ba7eb7/draft-ietf-oauth-v2-1.md):
  error codes, introspection.
- jose: [verify options](https://github.com/panva/jose/blob/58bb92ae61193d83eb6cb7dc4a538b435d9eb822/docs/jwt/verify/interfaces/JWTVerifyOptions.md),
  [remote key set](https://github.com/panva/jose/blob/58bb92ae61193d83eb6cb7dc4a538b435d9eb822/docs/jwks/remote/functions/createRemoteJWKSet.md),
  [its options](https://github.com/panva/jose/blob/58bb92ae61193d83eb6cb7dc4a538b435d9eb822/docs/jwks/remote/interfaces/RemoteJWKSetOptions.md),
  [errors](https://github.com/panva/jose/blob/58bb92ae61193d83eb6cb7dc4a538b435d9eb822/docs/util/errors/README.md).
- [OWASP JSON Web Token cheat sheet](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/JSON_Web_Token_Cheat_Sheet.md)
  (CC BY-SA 4.0): algorithms, header keys, several issuers, deny lists.
- [NestJS authentication](https://github.com/nestjs/docs.nestjs.com/blob/35fce711143a8d88e596ded3155baf455c9ea6d9/content/security/authentication.md)
  and the [nestjs-auth skill](https://github.com/nestjs/agent-skills/blob/5e70f0b0b142d79a3da6004b0e6fd09fb8c260d9/plugins/nestjs/skills/nestjs-auth/SKILL.md).
