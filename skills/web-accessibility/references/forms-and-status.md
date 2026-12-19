# Forms, sign-in and status messages

## Labels and instructions

- Give every field a visible `<label for="…">`. Wrapping the input in the label also works in HTML, but some
  combinations of browser and assistive technology miss the name, so `for` is the safer form.
- Group radio buttons and related checkboxes in a `fieldset`, with the question in the `legend`.
- A placeholder is not a label: it disappears as soon as there is a value.
- State an unusual format in words before the person types, and link it with `aria-describedby`.
- Put the visible label's words in the accessible name (2.5.3, A), best at the start.
- Say which fields are required in the label itself, or in the `legend` for a group of radio buttons. If you
  use an asterisk, explain it before the first field that has one.
- Put a valid `autocomplete` token on fields about the user: `given-name`, `family-name`, `email`
  (1.3.5, AA). Fields about somebody or something else don't need one.

3.3.2 asks that the label exists; 1.3.1 and 4.1.2 ask that it is tied to the field. A form can pass one and fail the
others.

## Errors

1. Find the error. On submit, don't just show the form again.
2. Name the field and describe the problem **in text** (3.3.1, A). Red borders and icons come on top of that.
3. Say how to fix it when you know (3.3.3, AA): "Enter the date as 2026-12-18", not "Invalid".
4. Point to the message with `aria-describedby` and set `aria-invalid="true"`, but not before the field has been checked.
   WCAG leaves the place open: beside the field, in a list above the form, or both.
5. Announce it. Write it into a live region that is already in the page, or move the focus to the first field in error. Moving
   the focus says nothing if that field already has it, so use the live region there (this pack's advice).

Scanned with axe-core in headless Chromium 155, with no violations:

```html
<p id="form-errors" role="alert" aria-atomic="true"></p>

<label for="title">Document title (required)</label>
<input id="title" name="title" required aria-invalid="true" aria-describedby="title-error">
<p id="title-error">Enter a title, for example "Roadmap".</p>

<fieldset>
  <legend>Who can see it (required)</legend>
  <input type="radio" id="see-team" name="visibility" value="team">
  <label for="see-team">My team</label>
  <input type="radio" id="see-all" name="visibility" value="all">
  <label for="see-all">Everyone in the organisation</label>
</fieldset>
```

**The browser's own validation** (`required`, `type="email"`) blocks the submit, focuses the first wrong field and
shows a message. That can meet 3.3.1. Its drawbacks: messages are generic and may not meet 3.3.3, they may vanish or stay small
when the page is zoomed, and only one shows at a time. With your own messages, put `novalidate` on the form and keep
`required` for its meaning (this pack's advice).

If you correct a value yourself, such as lowering a number to the maximum, tell the person.

## Submissions that matter

For legal commitments, payments, and changing or deleting the user's data, one of these must be true (3.3.4, AA):
it can be undone, it is checked with a chance to correct, or it can be reviewed and confirmed first. W3C says this
is about losing records, not about confirming each ordinary save.

## Don't ask twice

Within one process, information already given is filled in or can be selected on the page (3.3.7, A). Examples are a
"same as billing address" checkbox, or a first step's answers shown in the third.

- The browser's autofill doesn't count. The site has to provide the information.
- It doesn't apply between sessions.
- Exceptions: re-entry is essential, it protects security (typing a new password again), or the old value is no longer valid.

Keep what was typed when a submit fails.

## Signing in

3.3.8 (AA) covers every step of signing in to an existing account, including the second factor and account recovery.
A step may not depend on remembering, solving or retyping something unless there is another method, or help
with the test. Recognising objects and personal pictures is allowed at AA, but not at AAA (3.3.9).

| Do | Don't |
|---|---|
| Let password managers fill in and people paste | Block paste or autofill by script |
| Mark up username and password fields properly (1.3.5, 4.1.2) | Ask for "the 1st, 3rd and 5th character" |
| Accept the whole pasted code | Split a code into boxes that each take one digit |
| Offer WebAuthn, an email link, or a sign-in provider | Make a text or sum CAPTCHA the only way in |
| Offer a button that shows the password | |

## Status messages

A status message tells people the result of an action, that the app is waiting, how far a process is, or that errors
exist, **without** moving the focus or changing the context. 4.1.3 (AA) requires a role or property that lets assistive
technology announce it.

| Message | Use |
|---|---|
| "Saved", "18 documents found", "3 files left" | `role="status"` (polite) |
| An error the person must know about now | `role="alert"` (assertive) |
| Something that needs an answer | A dialog. It takes the focus, so 4.1.3 doesn't apply |
| A menu or accordion opening, a tab changing | Nothing extra: `aria-expanded` and `aria-selected` say it |

- **The container comes first.** Render it empty, then change its text. Most screen readers miss an alert that arrives in the
  page together with its container.
- Add `aria-atomic="true"` so that "4 documents" is read in full, not just "4".
- Don't write to a status behind an open modal dialog: that part of the page is inert. Close the dialog first, or keep a
  status inside it (this pack's advice).
- Announce the end of waiting too. A spinner that disappears says nothing.
- New content itself, such as the list of results, isn't a status message. The count is.
- Don't announce everything: a chatty page is hard to use with a screen reader.

## Help in the same place

If pages of a set repeat a help link, contact details or a chat, keep it in the same order relative to the other
content (3.2.6, A). You don't have to offer help to meet this.

## Sources

WCAG at commit `0d5a559` (W3C Document License), paraphrased.

- Understanding: [labels](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/20/labels-or-instructions.html), [label in name](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/21/label-in-name.html), [input purpose](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/21/identify-input-purpose.html), [error identification](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/20/error-identification.html) (native validation), [error prevention](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/20/error-prevention-legal-financial-data.html), [redundant entry](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/22/redundant-entry.html), [accessible authentication](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/22/accessible-authentication-minimum.html), [consistent help](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/22/consistent-help.html), [status messages](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/21/status-messages.html)
- [ARIA19](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/aria/ARIA19.html), [ARIA21](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/aria/ARIA21.html), [ARIA22](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/aria/ARIA22.html): alert, `aria-invalid`, status
- [H102](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/html/H102.html): content behind a modal dialog is inert
- [H90](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/html/H90.html): required fields. [G218](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/general/G218.html): email link sign-in. [G221](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/general/G221.html): data from an earlier step
- [APG names and descriptions](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/practices/names-and-descriptions/names-and-descriptions-practice.html): `label for`, `fieldset`, placeholder
