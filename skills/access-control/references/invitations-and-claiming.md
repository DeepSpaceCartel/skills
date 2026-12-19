# Invitations and claiming a record

None of the sources has a page on invitations or on claiming a record. This file is built from what they say
about one-time tokens, verified email addresses, pre-hijacked accounts and account enumeration. Applying those rules to
invitations and claims is a conclusion throughout (this pack's advice). Rules that a source states directly name it.

## What an invitation is

An invitation is a secret sent to an address. Whoever presents it gets access. Treat it like a password reset link, with one difference:
the person may not have an account yet.

| Property | Rule | Basis |
|---|---|---|
| Strength | Random bytes from a secure generator, 128 bits or more | Multi-tenant sheet, for API credentials |
| Storage | Only a hash. SHA-256 is enough for a random token this long, not for a short code | Same sheet; `v5.0.0-6.5.2` sets the limit at 112 bits |
| Lifetime | Always set one, and keep it as short as people can live with | Reset and verification rules; they give no number |
| Use | Once, then dead | Same |
| Link | Built from configuration, never from the `Host` header; HTTPS | Forgot Password sheet |
| Page | `Referrer-Policy: no-referrer`; limit attempts | Forgot Password sheet |
| Logs | Never the token or the full link; mask the address | Email Validation sheet |

Ten minutes, the maximum in `v5.0.0-6.5.5`, is for out-of-band sign-in codes. It isn't an invitation lifetime. Choose your own and write it down.

A token in a query string gets into logs and histories. OWASP's reset guide does use the query string, while
`v5.0.0-14.2.1` keeps secrets out of URLs. A way to reduce the exposure: the link opens a page that takes the token and sends it
on in a POST body. Opening the link must change nothing:
OWASP's CSRF sheet says never to change state on a GET request.

## Create

1. Check that the inviter may invite, and may give this role. Nobody should hand out more than they hold.
2. Store the organization, the role or the requested actions, the address, the inviter and the expiry next to the hash. The accepting
   request sends only the token, so nobody can change the role on the way.
3. Answer the same whether or not the address already has an account, in about the same time. Send the mail from a queue.
4. Limit invitations per inviter and per address, or the form becomes a way to send mail to strangers.

```ts
// invitation-token.ts
import { createHash, randomBytes } from 'node:crypto';

export const hashToken = (token: string): string =>
  createHash('sha256').update(token).digest('hex');

export function newInvitationToken(): { token: string; tokenHash: string } {
  const token = randomBytes(32).toString('base64url');   // 256 bits: mail this, never store it
  return { token, tokenHash: hashToken(token) };         // store this
}
```

```sql
-- invitation.sql
CREATE TABLE invitation (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  token_hash   text NOT NULL UNIQUE,
  org_id       uuid NOT NULL,
  role         text NOT NULL,
  email        text NOT NULL,          -- canonical form, by your comparison policy
  invited_by   uuid NOT NULL,
  expires_at   timestamptz NOT NULL,
  accepted_at  timestamptz,
  accepted_by  uuid,
  revoked_at   timestamptz
);
```

## Accept

Require all three: a signed-in account, a *verified* address on it that matches the invitation, and the token. The token alone can be
forwarded. The address alone proves nothing about this invitation. If people must be able to accept with another address,
let the inviter send a new invitation to it.

Use up the invitation in one statement, so two requests at once can't both win:

```sql
-- accept.sql
UPDATE invitation
SET accepted_at = now(), accepted_by = $2
WHERE token_hash = $1
  AND email = $3                       -- the caller's verified address, read on the server
  AND accepted_at IS NULL
  AND revoked_at IS NULL
  AND expires_at > now()
RETURNING org_id, role;
```

- One row back: create the membership in the same transaction. If that fails, the invitation stays unused.
- No row: one answer for wrong, expired, used, revoked and "other address". Don't say which.
- Because the address is in the condition, the wrong person can't use up the invitation.
- Check that the inviter may still invite, if they could have lost that right since.
- Show the person who invites them and what it opens *before* they accept.

Joining an organization and opening one's own data to it are two decisions. An invitation that asks for
access to the person's data must show the actions, and the person's yes creates the grant described in
[`models-and-roles.md`](models-and-roles.md).

## Compare addresses with one policy

- Lowercase the domain. Leave the part before `@` alone unless you own that mail system.
- Don't apply one provider's rules, such as removing dots.
- Keep the address as typed for display, and the canonical form for comparing.
- Use the same function in sign-up, sign-in, invitations and claiming. Two versions can let one person in as another.

## Claiming a record that came first

An organization creates a record for a person who has no account: name, address, documents. Later the person signs up and should
get it. The record may hold private data, so a wrong match is a leak.

1. **Never link because the address matches.** OWASP says the same about linking a federated identity to an
   account: `email` may be reassigned and isn't a stable identifier. Finding a match may start a claim. It can't finish one.
2. **Prove it twice.** A one-time token sent to the address on the record, opened by a signed-in account with that verified
   address. It's the same statement as accepting an invitation, so use the same code.
3. **If the address on the record is old or wrong,** don't let the person type a new one into the claim. The organization
   corrects the record, a person checks it, and a new token goes out.
4. **Claim once.** Set the owner with a condition: `UPDATE ... SET owner_id = $2 WHERE id = $1 AND owner_id IS NULL`. A second claim goes to a person to look at.
5. **Ask again about access.** Once claimed, the person owns the data. The organization's earlier access becomes
   a grant that the person sees, confirms or ends. Decide and document what applies until they answer.
6. **Reveal nothing on the way.** "We have a record for you" is said only to someone who proved the address. The sign-up form must not hint at it.
7. **Tell both sides and log it.** Notify the address on the record, so a wrong claim is noticed.

### Accounts created by someone else

An attacker can register a victim's address first and wait. When the real owner later proves the mailbox, the
attacker's password could start working. OWASP's email sheet covers this as pre-hijacking:

- Nothing may be activated, accepted or claimed by an account whose address isn't verified.
- When the owner proves the mailbox on a never-verified account, first remove what came before: its password, sessions, linked sign-ins,
  recovery details, other tokens and pending changes. Only then activate it.
- Tell a never-verified registration apart from an established account with a new, unverified address. The second must keep its credentials.

## Tests to write

| Try | Expect |
|---|---|
| The same token twice, and twice at once | One success |
| Expired or revoked token | The same refusal as an unknown token |
| Right token, another account's verified address | Refused, and the invitation still works for the right person |
| Right token, right address but unverified | Refused |
| Changing role or organization in the accept request | No effect |
| Inviting a registered and an unregistered address | Same status, same body, similar time |
| An attacker registers the address first, then the owner verifies it | The old password and sessions are dead |
| Signing up with an address that has a waiting record | No hint and no link |

## Sources

- OWASP [Forgot Password](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Forgot_Password_Cheat_Sheet.md): token properties, trusted link host, referrer policy, rate limits, same answer and timing.
- OWASP [Email Validation and Verification](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Email_Validation_and_Verification_Cheat_Sheet.md): canonical form, ownership, pre-hijacking, logging.
- OWASP [Authentication](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Authentication_Cheat_Sheet.md): no account linking by matching address, generic answers for registration too.
- OWASP [Multi-Tenant Security](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.md): 128 bits, hash only, return a credential once.
- OWASP [CSRF Prevention](https://github.com/OWASP/CheatSheetSeries/blob/ad0e0e691f66a6cfb85f6146ce51174e770ceefc/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.md): no state change on GET.
- ASVS 5.0.0 [V6](https://github.com/OWASP/ASVS/blob/5cf9b032440be53ce345ab3c130fda46ba1ce7a2/5.0/en/0x15-V6-Authentication.md): `6.3.8` (enumeration), `6.4.1` (activation codes expire), `6.5.1`, `6.5.2`, `6.5.3`, `6.5.5`.
- ASVS 5.0.0 [V14](https://github.com/OWASP/ASVS/blob/5cf9b032440be53ce345ab3c130fda46ba1ce7a2/5.0/en/0x23-V14-Data-Protection.md) and [V2](https://github.com/OWASP/ASVS/blob/5cf9b032440be53ce345ab3c130fda46ba1ce7a2/5.0/en/0x11-V2-Validation-and-Business-Logic.md): `14.2.1` (no secrets in URLs), `2.3.3` (all or nothing).
