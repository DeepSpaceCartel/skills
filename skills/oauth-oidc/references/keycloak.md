# Keycloak

Read from the documentation on Keycloak's `main` branch on 2026-12-18. The
newest release that day was 26.8.3, so a few settings may be newer than your
server. Names in *italics* are labels in the Admin Console.

## Contents

Realms and clients, client settings to change, client scopes, audience,
roles, lifetimes, endpoints, logout, revocation, social login, account
linking, signing keys.

## Realms and clients

A **realm** is a closed set of users, credentials, roles and clients. Use the
`master` realm only to manage other realms; put your users in their own.

| You have | *Client authentication* | Flows |
|---|---|---|
| Web server or BFF | On (confidential) | *Standard Flow* |
| Single-page, mobile or desktop app | Off (public) | *Standard Flow* |
| Background service | On | *Service account roles* only |
| An API that only receives tokens | Any | None |

Make the API a client too, with every flow off. Its client ID becomes the
audience.

## Settings to change

Some defaults are looser than RFC 9700:

| Setting | Out of the box | Set it to |
|---|---|---|
| *PKCE method* | Blank: used only if the client sends it | `S256`, so it is required |
| *Valid Redirect URIs* | Allows `*` at the end | Complete addresses |
| *Full scope allowed* | On: the token carries all the user's roles | Off. Deprecated, to be removed |
| *Direct Access Grants* (password grant) | Check it | Off |
| *Implicit Flow* | Check it | Off |
| *Use "at+jwt" as access token header type* | Off: header says `JWT` | On |

The last is under *Advanced*, *Fine grain OpenID Connect configuration*, and
came with 26.2. If you can't turn it on, remove the `typ` check in the API
and rely on the audience (this pack's advice). Keycloak doesn't add the client itself to an access
token's audience, so an ID token still fails the audience check, provided the
API and the web app are separate clients.

To apply such rules to all clients, use client policies. Each realm has ready
profiles `oauth-2-1-for-confidential-client` and
`oauth-2-1-for-public-client`. OAuth 2.1 is a draft, so they can change. The
*Full Scope Disabled* executor with an *Any Client* condition also hits
`security-admin-console` and `admin-cli` and can lock you out of the Admin
Console: exclude those two.

## Client scopes

A **client scope** is a named bundle of token contents that many clients can
share. It becomes an OAuth scope when a client asks for it by name.

1. Create a client scope `documents:read`, with *Include in token scope* on.
   Otherwise the API never sees it.
2. Add the audience to it (next section).
3. Link it to the client as *Optional* or *Default*.

- **Default** scopes are always applied, whatever the client asks for.
- **Optional** scopes apply only when requested. Use these for API scopes.

If a client scope has role mappings, only users with one of those roles get
it, and it silently disappears for the rest. Keycloak ignores it rather than
failing, so check the returned scopes.

*Client scopes*, *Evaluate* shows the token a given user and client would
get. Use it before writing any API code.

## Audience

Nothing names your API in `aud` until you arrange it:

- **Audience mapper**: in the client scope's *Mappers*, add *Audience* and
  pick the API under *Included Client Audience*. A fixed value, which suits
  most cases. Use *Included Custom Audience* for an address.
- **Audience resolve**: part of the built-in `roles` scope. It adds an API
  when the user has at least one of that API's client roles, so users without
  a role get no audience.

Put the mapper in the same client scope as the permission. Asking for
`documents:read` then also brings `documents-api`.

## Roles

Realm roles arrive in `realm_access.roles`; client roles in
`resource_access.<client>.roles`. A token holds the overlap of the user's
roles and the roles the client is allowed to carry.

Roles suit coarse, rarely changing facts such as "staff". Keep membership of
a project or team in your own database, because a role in a token is as old
as the token (this pack's advice). See
[access-control](../../access-control/SKILL.md).

## Lifetimes

Under *Realm settings*, *Sessions* and *Tokens*; most can be overridden per
client.

| Setting | Effect |
|---|---|
| *Access Token Lifespan* | How long a JWT works after everything else ends |
| *SSO Session Idle*, *SSO Session Max* | The sign-in at Keycloak; refresh tokens end with it |
| *Client Session Idle*, *Client Session Max* | The same for one client; keep them shorter |
| *Revoke Refresh Token* | Turns on rotation, which public clients need unless their tokens are key-bound (RFC 9700 §2.2.2) |

Asking for `offline_access` gives a token that survives logout and the
session limits. Remove that scope from clients that don't work in the user's
absence.

## Endpoints

All under `/realms/<realm>`:

| Path | For |
|---|---|
| `/.well-known/openid-configuration` | Discovery: start here |
| `/protocol/openid-connect/auth` and `/token` | Code flow |
| `/protocol/openid-connect/certs` | Public keys |
| `/protocol/openid-connect/token/introspect` | Is this token active? Confidential clients only |
| `/protocol/openid-connect/revoke` | Revoke an access or refresh token |
| `/protocol/openid-connect/logout` | End the session |

The client that introspects must be in the access token's audience.

## Logout

1. End your app's session.
2. Send the browser to the logout endpoint with `id_token_hint`, and with
   `post_logout_redirect_uri` if you want it back. That address must be
   registered in *Valid Post Logout Redirect URIs*. Without the hint,
   Keycloak may ask the user to confirm.
3. Give each server-side app a *Backchannel logout URL*. Keycloak calls it
   when the session ends elsewhere, including by an administrator. Keycloak's
   docs call this more reliable than the front-channel kind, which needs
   frames in an open browser.

## Revocation

*Sign out all active sessions* ends sessions, but access tokens already
issued run until they expire. The *Revocation* policy ("not before") is
pushed only to apps that use Keycloak's own adapters. An API that checks
tokens with `jose` doesn't receive it. Keep *Access Token Lifespan* short.

## Social login

Keycloak can pass sign-in on to Google and others (identity brokering). Your
apps still trust only Keycloak and never see Google's tokens.

- *Trust Email* treats the provider's address as verified when the provider
  doesn't say. Leave it off unless you know the provider verifies addresses (this
  pack's advice).
- `kc_idp_hint=<alias>` in the sign-in request skips Keycloak's own page.
- Avoid *Store Tokens* unless you call the provider's API (this pack's
  advice).

## Account linking

On the first social sign-in, Keycloak may find an account with the same
email. Linking the two without proof gives that account to whoever controls
the social login. The docs call automatic linking a potential security hole.

The default *first broker login* flow asks the user to confirm, then to prove
ownership by email or by signing in again. Keep it.

- Don't use *Automatically Set Existing User* where people can register
  themselves. It links with no check.
- **The reverse attack**: someone registers first with your user's address
  and a password of their own. When the real person arrives through Google
  and the accounts are joined, both have access. NestJS's docs call it account
  pre-hijacking and link only when **both** sides have verified the address.
- The safest route is linking from inside: the user signs in, then adds the
  provider in the Account Console, or your app starts it with
  `kc_action=idp_link:<alias>`.
- If you link accounts in your own code, store provider plus subject, never
  the email, as the link.

## Signing keys

A realm signs with one active key and can keep older ones as *passive*, which
still verify. Add a new key with a higher priority, wait, then remove the old
one. The docs suggest a new key every three to six months and removing the
old one a month or two later.

## Sources

Keycloak documentation at commit `da62ea7`, Apache License 2.0:

- [Realms, concepts](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/features-and-concepts/concepts.adoc),
  [master realm](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/configuring-realms/master.adoc),
  [signing keys](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/configuring-realms/keys.adoc)
- [Client settings](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/managing-clients/oidc/con-basic-settings.adoc),
  [client scopes](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/managing-clients/con-client-scopes.adoc),
  [audience](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/managing-clients/oidc/con-audience.adoc),
  [client policies](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/managing-clients/client-policies.adoc)
- [Roles in tokens](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/managing-clients/oidc/con-token-role-mappings.adoc),
  [role scope mappings](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/roles-and-groups/con-role-scope-mappings.adoc)
- [Timeouts](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/managing-sessions/timeouts.adoc),
  [offline access](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/managing-sessions/offline.adoc),
  [sessions](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/managing-sessions/administering.adoc),
  [revocation](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/managing-sessions/revocation.adoc)
- [Flows and logout](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/sso-protocols/con-oidc-auth-flows.adoc),
  [endpoints](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/securing-apps/partials/oidc/available-endpoints.adoc),
  [OAuth 2.1 profiles](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/securing-apps/partials/oidc/oauth21-support.adoc),
  [`at+jwt` setting, 26.2 notes](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/documentation/release_notes/topics/26_2_0.adoc)
- [Provider settings](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/identity-brokering/configuration.adoc),
  [first login flow](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/identity-brokering/first-login-flow.adoc),
  [provider hint](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/identity-brokering/suggested.adoc),
  [linking from an app](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/securing-apps/identity-brokering.adoc)

Account pre-hijacking and linking rules:
[NestJS authentication](https://github.com/nestjs/docs.nestjs.com/blob/35fce711143a8d88e596ded3155baf455c9ea6d9/content/security/authentication.md),
"Add Sign in with Google".
