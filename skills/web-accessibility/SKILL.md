---
name: web-accessibility
description: Building and checking web application screens to WCAG 2.2 level AA (https://www.w3.org/TR/WCAG22/) - project-agnostic. Covers how the standard is organised (principles, criteria, levels, conformance), what 2.2 added to 2.1, the criteria that matter for forms, tables, dialogs, menus, live updates and drag or swipe, native HTML before ARIA, names, roles and states, keyboard patterns from the ARIA Authoring Practices, focus order and visibility, headings and landmarks, labels and errors, sign-in, contrast, target size, reflow, motion, status messages, and testing with axe-core, Playwright, a keyboard and a screen reader. Use when building or reviewing a form, table, dialog, menu, tabs, combobox, toast or drag-and-drop, fixing an axe violation, choosing an ARIA role, adding accessibility tests to CI, or writing down what was checked. Not for sign-in protocols (see oauth-oidc), form schemas (see zod-contracts), framework routing (see nextjs) or general test design (see engineering-practices).
---

# Web accessibility (WCAG 2.2 AA)

WCAG 2.2 is a list of testable statements called success criteria. Level AA means every
Level A criterion **and** every Level AA criterion is met, on the full page, through the
whole process. Written on 2026-12-18 against the W3C WCAG repository (2.2), the ARIA
Authoring Practices Guide (APG), axe-core 4.14.1 and the Playwright 1.66 docs.

**The rule on claims: a clean automated scan is not conformance.** A passed rule means that
rule found no failure. It doesn't mean the criterion is met, and many criteria have no rule.
Say "no automatically detectable violations", never "accessible" or "WCAG compliant", on the
strength of a scan.

## Rules

1. **Use the native element first.** A `button`, `select`, `table`, `label` or `dialog`
   brings its role and keyboard behaviour with it. An ARIA role changes only what assistive
   technology is told: the keys and the focus are then yours to write.
2. **A role is a promise.** Don't write `role="menu"` or `role="grid"` without the whole
   keyboard pattern. Wrong ARIA is worse than none.
3. **Give every control a name, from visible text where you can.** The name must contain the
   visible label (2.5.3), because people who use speech input say what they see. A placeholder
   is not a label.
4. **Make everything work from the keyboard, with nothing trapped** (2.1.1, 2.1.2). Tab moves
   between components; arrow keys move inside one.
5. **Never lose the focus.** After a dialog closes or a row is deleted, put it somewhere
   logical. Otherwise it falls back to `body` and a keyboard user starts again.
6. **Keep the focus visible and uncovered** (2.4.7, 2.4.11). Never write `outline: none`
   without a replacement. Allow for sticky bars with `scroll-padding`.
7. **Say errors in text, and link them to the field** (3.3.1, 1.3.1). Colour alone
   fails 1.4.1.
8. **Announce what changes without moving the focus** (4.1.3). Keep an empty `role="status"`
   element in the page and write into it.
9. **Give each drag and each swipe a plain click or tap alternative** (2.5.7, 2.5.1). A
   keyboard shortcut alone doesn't satisfy either one, and a swipe is no alternative to a drag.
10. **Let people paste, and let password managers fill in, passwords and codes** (3.3.8).
11. **Check at 320 CSS pixels wide, at 200% text size, and in every state.** Each responsive
    variation of a page has to conform, not only the desktop one.
12. **Test three ways**: automated rules, the keyboard, a screen reader. Each finds what
    the others can't.

## A small example

Renaming a project in a native modal dialog, with reordering that doesn't need a drag.

```html
<main>
  <h1>Projects</h1>
  <p role="status" aria-atomic="true" id="status"></p>
  <ul id="projects">
    <li>
      <span>Atlas</span>
      <button type="button" data-rename>Rename Atlas</button>
      <button type="button" data-down>Move Atlas down</button>
    </li>
  </ul>

  <dialog id="rename" aria-labelledby="rename-title">
    <h2 id="rename-title">Rename project</h2>
    <form novalidate>
      <label for="name">Project name (required)</label>
      <input id="name" name="name" required aria-describedby="name-error">
      <p id="name-error" role="alert" aria-atomic="true"></p>
      <button type="submit">Save</button>
      <button type="button" data-cancel>Cancel</button>
    </form>
  </dialog>
</main>
```

```js
const dialog = document.querySelector('#rename');
const input = document.querySelector('#name');
const error = document.querySelector('#name-error');
const status = document.querySelector('#status');

document.querySelector('[data-rename]').addEventListener('click', () => dialog.showModal());
dialog.querySelector('[data-cancel]').addEventListener('click', () => dialog.close());
dialog.querySelector('form').addEventListener('submit', (event) => {
  event.preventDefault();
  const missing = input.value.trim() === '';
  input.setAttribute('aria-invalid', String(missing));
  error.textContent = missing ? 'Enter a project name, for example "Atlas".' : '';
  if (missing) {
    input.focus();   // take the person to the problem
    return;
  }
  dialog.close();    // first: the status is behind the dialog, so inert until it closes
  status.textContent = `Project renamed to ${input.value}.`;
});
```

**Run in headless Chromium 155** with the tests in [testing.md](references/testing.md): focus movement, Escape, the error,
the status text and the inert page behind the dialog. No other browser was tried, and no screen reader, so nobody has
heard the announcements.

What each part does:

- `showModal()` moves the focus into the dialog, makes the page behind it inert, closes on
  Escape and returns the focus to the button. With `role="dialog"` on a `div` you write all four.
- Each button names its project, so "Rename Atlas" makes sense in a list of buttons.
- `aria-describedby` ties the error to the field, and `aria-invalid` is `true` only after a check.
  `role="alert"` is there because the field may already have the focus, so moving it would say
  nothing (this pack's advice).
- The status element exists, empty, before the message arrives. It is written to after the dialog closes,
  because the page behind an open modal is inert (this pack's advice).
- "Move Atlas down" is the click alternative to dragging. Its handler, and updating the list, are left out.

## Common mistakes

| Mistake | Instead |
|---|---|
| `<div onclick>` as a button | `<button type="button">` |
| `role="menu"` on site navigation | `nav` with a list of links, and a disclosure button if it collapses |
| `role="grid"` on a table that only shows data | `<table>` with `<caption>` and `<th>` |
| `aria-hidden="true"` on something that can be focused | Remove it from view and from the tab order too |
| `tabindex="1"` and up to fix the order | Fix the order in the DOM |
| An `aria-label` that differs from the visible text | Keep the visible words, at the start of the name |
| A toast inserted together with its `role="status"` wrapper | Have the wrapper in the page first |
| One input per digit that breaks pasting a code | One field that takes the pasted code |
| `wcag21aa` as the last tag in the axe configuration | Add `wcag22aa`, or `target-size` doesn't run |
| Reading only `violations` | Review `incomplete` too: axe couldn't decide those |
| Scanning only the page as it loads | Open each dialog, menu and error state, then scan again |

A component library (Radix Primitives, for example) can handle roles, focus and keys. Its docs
still leave the labels to you, and colours, text and error handling stay yours as well.

## Where to look

| Reference | Covers |
|---|---|
| [`references/criteria.md`](references/criteria.md) | How WCAG is organised, conformance, 2.1 and 2.2, criteria by type of screen with number and level |
| [`references/widgets.md`](references/widgets.md) | ARIA rules, names, landmarks, headings, keyboard patterns: dialog, menu button, tabs, combobox, listbox, table and grid, alert |
| [`references/forms-and-status.md`](references/forms-and-status.md) | Labels, required fields, errors, redundant entry, sign-in, status messages |
| [`references/visual-and-pointer.md`](references/visual-and-pointer.md) | Contrast, focus indicator, reflow, zoom, hover content, motion, target size, dragging and swiping |
| [`references/testing.md`](references/testing.md) | axe-core tags and results, Playwright, what rules can't find, the manual pass, recording the result |

Related skills: [oauth-oidc](../oauth-oidc/SKILL.md) (sign-in flows),
[zod-contracts](../zod-contracts/SKILL.md) (validation behind the error texts),
[nextjs](../nextjs/SKILL.md) (rendering and routing),
[engineering-practices](../engineering-practices/SKILL.md) (tests in general),
[github-actions](../github-actions/SKILL.md) (running them in CI).
