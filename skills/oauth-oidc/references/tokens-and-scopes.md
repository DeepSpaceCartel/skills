# Tokens, scopes and audiences

## Contents

Three tokens, refresh and rotation, what a scope means, naming scopes,
least privilege, audiences, calls from one service to another.

## Three tokens

| Token | Made for | Read by | Goes to |
|---|---|---|---|
| ID token | Telling the client who signed in | The client | Nobody else |
| Access token | Calling an API | The API | The API, in the `Authorization` header |
| Refresh token | Getting a new access token | The authorization server | Only the authorization server |

- The client must not read inside an access token, even when it is a JWT.
  The server may change the format at any time (RFC 9068 §6). For the user's
  name, use the ID token or the UserInfo endpoint.
- A signed JWT is not secret. Anyone holding it can read the claims (OWASP),
  so leave personal data out.
- Never put a token in an address: it ends up in history and logs (OAuth 2.1
  draft, "Don't Pass Bearer Tokens in Page URLs").
- An API must treat access tokens like passwords: don't log or store them in
  plain text (RFC 9700 §4.9.3).

## Refresh tokens and rotation

A refresh token represents everything the user granted, so it is the best
one to steal (RFC 9700 §4.14.1).

- For public clients, the server must either tie the refresh token to a key
  the client holds, or rotate it (§2.2.2, §4.14.2).
- **Rotation**: each refresh returns a new refresh token and cancels the old
  one. If an old one is used again, someone has a copy. The server can't tell
  who, so it revokes the active one and the user signs in again.
- Confidential clients authenticate when they refresh, so a stolen refresh
  token is not enough alone. RFC 9700 does not require rotation there.
- Let refresh tokens expire after a period without use (§4.14.2).

Rotation has two practical traps:

- **Two refreshes at once.** Two tabs or two server processes send the same
  token; the second looks like theft and the user is signed out. Allow one
  refresh at a time per session and let the others wait for its result
  (this pack's advice).
- **A lost answer.** If the network drops the response, the client holds only
  the cancelled token. The user must sign in again. The OAuth 2.1 draft names
  key-bound refresh tokens as the way to avoid it.

Store the new refresh token before using the new access token (this pack's
advice).

## What a scope means

A scope limits what the **client app** may do with the user's permission.
The OAuth 2.1 draft says tokens normally carry fewer privileges than the user
has, and that an API may refuse a request even when the scopes are right,
because the user lacks the permission.

So two questions are asked on every call, and both must be yes:

1. May this app do this kind of thing? The scope in the token answers it.
2. May this user do it to this record? Your data answers it. See
   [access-control](../../access-control/SKILL.md).

| Request | Scope | User's own permission | Result |
|---|---|---|---|
| App with `documents:read` reads the user's document | yes | yes | allowed |
| Same app reads a document of another team | yes | no | refused |
| Same app deletes the user's own document | no | yes | refused |

Don't encode records or teams in scopes to avoid the second check. Membership
changes while the token stays the same until it expires (this pack's advice).

## Naming scopes

OAuth defines no scope names. The rules it does give (OAuth 2.1 draft,
"Access Token Scope"):

- Names are case-sensitive and separated by spaces. Order has no meaning.
- Printable ASCII without spaces, `"` and `\`.
- Don't reuse names from known extensions, such as OpenID Connect's
  `openid`, `profile` and `email`.
- If the server grants something other than what was asked, its response must
  state the `scope`. Read it instead of assuming.

A convention that works (this pack's advice):

- `<resource>:<action>`: `documents:read`, `documents:write`, `teams:read`.
- Start with read and write per resource. Split further when a real client
  needs less.
- Give dangerous actions their own scope: `documents:delete`.
- Name the capability, not the screen or the app that uses it.
- Never reuse a name with a wider meaning. Apps already granted it would
  silently gain access.
- Write the consent text at the same time. If you can't explain the scope in
  a sentence, it is too broad.

Keycloak's own guide for MCP servers uses plain names such as `mcp:tools`.
Watch out for its parameterized scopes, a technology preview where `name:value` passes a value. Don't create a parameterized scope
called `documents` next to a plain one called `documents:read` (this pack's
advice).

## Least privilege

- The client asks for the smallest set it needs now (OAuth 2.1 draft).
- The server decides what each client may ask for at all.
- A refresh request may ask for fewer scopes, never more than were granted.
- The API checks the scope on every route, including reads. It is the only
  party that can enforce it.
- Make the check impossible to forget: routes without a declared scope should
  be refused (this pack's advice).

## Audiences

`aud` names the API a token is for. Without the check, any API that receives
a token can replay it at another one that trusts the same issuer.

- Give every API its own identifier (RFC 9068 §5). Reject tokens that don't
  name it (RFC 9068 §4, RFC 8725 §3.9).
- Prefer one API per token. RFC 9700 §2.3 allows a small set where one is
  not feasible.
- `aud` can be a string or a list. Check that your identifier is in it.
- The ID token's audience is the client, so an API's audience check normally
  refuses ID tokens too. Keep the two identifiers different.
- A client can name the API with the `resource` parameter, if the server
  supports it, or the server can work it out from the scopes
  (RFC 9068 §3). Keycloak uses client scopes for this: see
  [keycloak.md](keycloak.md#audience).

Every scope in a token must make sense for its audience (RFC 9068 §2.2.3).
If two APIs both define `read`, a token for both is ambiguous. Names that
start with the resource avoid this.

## Calls from one service to another

`teams-api` receives a user's token and needs data from `documents-api`. The
options, as Keycloak's audience guide describes the first two:

1. **Both audiences in the first token.** Simple. The frontend can then also
   call `documents-api` directly.
2. **Token exchange.** `teams-api` swaps the token for one meant for
   `documents-api`, still for the same user. More set-up, tighter limits.
3. **Client credentials.** `teams-api` calls as itself. The user is then
   unknown to `documents-api`, so `teams-api` must do the user check before
   it calls.

Don't forward a token to an API that isn't in its audience, and don't turn
off the audience check to make forwarding work.

## Sources

- RFC 9700 (https://www.rfc-editor.org/rfc/rfc9700): §2.2.2, §2.3, §4.9.3,
  §4.10.2, §4.14.
- RFC 9068 (https://www.rfc-editor.org/rfc/rfc9068): §2.2.3, §3, §4, §5, §6.
- RFC 8725 (https://www.rfc-editor.org/rfc/rfc8725): §3.9.
- [OAuth 2.1, an Internet-Draft](https://github.com/oauth-wg/oauth-v2-1/blob/bcaaf0fb7763ea46efbeb99671f2e91ae4ba7eb7/draft-ietf-oauth-v2-1.md):
  "Access Token Scope", "Access Token Privilege Restriction", "Refresh Token
  Recommendations".
- [OWASP JSON Web Token cheat sheet](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/JSON_Web_Token_Cheat_Sheet.md)
  (CC BY-SA 4.0): signed tokens are readable.
- [Keycloak audience support](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/managing-clients/oidc/con-audience.adoc)
  and [client scopes](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/server-admin/partials/managing-clients/con-client-scopes.adoc):
  service chains, parameterized scopes. [MCP guide](https://github.com/keycloak/keycloak/blob/da62ea71b8f677f1b2f3a845024f6ac0f8f00f5b/docs/guides/securing-apps/mcp-authz-server.adoc):
  plain scope names with a colon.
