# Names, structure and keyboard patterns

## The rules of ARIA

From W3C's "Using ARIA":

1. If a native HTML element or attribute has the meaning and behaviour you need, use it.
2. Don't change native semantics unless you have to. A heading inside a tab is
   `<div role="tab"><h2>…</h2></div>`, not `<h2 role="tab">`.
3. Every interactive ARIA control must work from the keyboard.
4. Never put `role="presentation"` or `aria-hidden="true"` on something focusable, or on its
   ancestor. People would land on nothing.

The APG adds that roles bring no behaviour: the browser gives a `div role="button"` no keys and no
styling. The APG is informative, not a standard, and its examples need testing in the browsers and
assistive technology your users have. It also warns that some ARIA features don't work in any mobile
browser.

## Names and descriptions

All focusable, interactive elements need an accessible name; so do dialogs, tables, grids and
regions.

- Prefer visible text and native naming: `label for`, `legend` in a `fieldset`, `caption` in a
  `table`, the text inside a `button`.
- `aria-labelledby` beats everything else, can join several elements, and can include the element itself.
- `aria-label` on a button, link, tab or option **replaces** its content for assistive technology. It
  also needs translating like any other text.
- Don't name paragraphs, list items or a plain `div` or `span`.
- `title` and `placeholder` are fallbacks that give poor names.
- `aria-describedby` adds a longer description, such as a format or an error. It becomes flat text.

Keep names short and distinct, and leave the role out: a `nav` labelled "Site navigation" is read as
"Site navigation navigation".

## Landmarks and headings

| Element | Landmark |
|---|---|
| `header`, `footer` in the context of `body` | banner, contentinfo |
| `main` | main: one per page |
| `nav` | navigation |
| `aside` | complementary |
| `search` | search |
| `section`, `form` with an accessible name | region, form |

Put all visible content in a landmark. When a landmark role appears more than once, label each.
A dialog's content doesn't need one.

Use `h1` to `h6` for real headings and nest them without skipping levels. Headings, landmarks or a skip
link can each serve 2.4.1. A skip link is the first focusable control, is visible at least when focused,
and moves the focus to the main content.

## Focus inside a composite widget

Menus, tab lists, listboxes and grids are **one** Tab stop. Inside, arrow keys move the focus. Two ways:

- **Roving `tabindex`**: the current item has `tabindex="0"`, the others `-1`. On an arrow key,
  swap the values and call `focus()`. The browser scrolls the item into view.
- **`aria-activedescendant`**: DOM focus stays on the container, which points to the active item's `id`.
  You draw the indicator and scroll.

Update the same state on click and tap. Focus and selection are different things and must look different.

## Patterns

### Modal dialog

Prefer `<dialog>` with `showModal()`. If you build your own: `role="dialog"`,
`aria-modal="true"`, and a name through `aria-labelledby` or `aria-label`. Set `aria-modal` only if
the page behind really is blocked for everyone and looks it.

| Key | Does |
|---|---|
| Tab, Shift+Tab | Moves within the dialog and wraps |
| Escape | Closes it |

- **On opening**, the focus goes to the first focusable element as a rule. For long or structured
  content, use a heading or first paragraph with `tabindex="-1"`. For a step that is hard to undo, use
  the least destructive button.
- **On closing**, it returns to the control that opened the dialog, or to the next logical place if that
  is gone.
- Include a visible close or cancel button.
- A confirmation that interrupts is `role="alertdialog"`, with `aria-describedby` on the message.

### Menu button

For actions. Typical site navigation doesn't need the menu role: use links in a `nav`, with disclosure buttons if
they collapse. The button has `aria-haspopup="menu"` and
`aria-expanded`; the popup is `role="menu"` with `menuitem` children.

| Key | Does |
|---|---|
| Enter, Space on the button | Opens, focus on the first item |
| Down Arrow, Up Arrow in the menu | Next, previous item |
| Enter | Runs the item and closes |
| Escape | Closes, focus back to the button |
| Tab | Leaves and closes |

Disabled items stay focusable with `aria-disabled="true"`.

### Tabs

`tablist` (named) holds `tab` elements with `aria-selected` and `aria-controls`; each `tabpanel` is named by
its tab through `aria-labelledby`.

| Key | Does |
|---|---|
| Tab | Onto the active tab, then out to the panel |
| Left, Right Arrow | Previous, next tab, wrapping |
| Space, Enter | Activates, if focus alone doesn't |

Activate on focus only when panels appear without a noticeable delay. If a panel loads over the network,
wait for Enter or Space. Give a panel `tabindex="0"` when it starts with no focusable content.

### Combobox

First ask whether a `select` will do (rule 1 above). Otherwise `role="combobox"` goes on the input, with
`aria-expanded`, `aria-controls` pointing to the popup, and `aria-autocomplete`. DOM focus stays on the input;
`aria-activedescendant` points to the active option.

| Key | Does |
|---|---|
| Down Arrow | Into the popup |
| Enter | Accepts the option and closes |
| Escape | Closes the popup |
| Printable characters | Type in an editable combobox |

The popup and its open button are not Tab stops. Don't capture the browser's own text-editing keys.

### Listbox

`role="listbox"` with a name, `option` children, `aria-selected` on each selectable option, and
`aria-multiselectable="true"` when several can be chosen. Up and Down move; Space toggles in a multi-select.
Home, End and type-ahead are advised for longer lists. Options can't hold links or buttons: assistive
technology gets one flat string. Use a grid for that.

### Table or grid

- **`<table>`** for data, including rows with links and buttons. Cells aren't focusable and each control is
  a Tab stop. Mark headers with `th`, add `scope` when they aren't simply the first row or column, name it
  with `caption`, and put `aria-sort` on the sorted header.
- **`role="grid"`** only for a spreadsheet-like widget, or when there are so many controls that tabbing is
  unworkable. Arrow keys, Home, End, Page Up and Page Down move between cells, and all cells are focusable
  or contain a focusable element (header cells without a function are exempt).

When only some rows are in the DOM, set `aria-rowcount` on the table and `aria-rowindex` on **every** row,
headers included. Inconsistent values can make screen readers skip rows.

### Alert

`role="alert"` announces a short, important message and never moves the focus. Most screen readers announce it
only if it appears after the page has loaded. Avoid alerts that vanish by themselves, and keep them rare. When
work must stop, use an alert dialog. For ordinary results use `role="status"`:
see [forms-and-status.md](forms-and-status.md).

## Component libraries

Radix Primitives, for example, says it follows the APG patterns and handles roles, focus and keys. Its docs
leave labels to you: `Dialog.Title` gives the dialog its name. Check the result on your own screens
(this pack's advice).

## Sources

APG at commit `cd214bd` (W3C Software and Document License), paraphrased.

- [read-me-first](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/practices/read-me-first/read-me-first-practice.html), [introduction](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/about/introduction/introduction.html): roles as promises, testing, mobile support, status of the APG
- [names-and-descriptions](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/practices/names-and-descriptions/names-and-descriptions-practice.html): naming
- [landmark-regions](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/practices/landmark-regions/landmark-regions-practice.html): landmarks
- [keyboard-interface](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/practices/keyboard-interface/keyboard-interface-practice.html): tab sequence, roving `tabindex`, `aria-activedescendant`, selection
- [grid-and-table-properties](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/practices/grid-and-table-properties/grid-and-table-properties-practice.html): row and column counts, sorting
- Patterns: [dialog](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/patterns/dialog-modal/dialog-modal-pattern.html), [alertdialog](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/patterns/alertdialog/alertdialog-pattern.html), [menu button](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/patterns/menu-button/menu-button-pattern.html), [menu](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/patterns/menubar/menu-and-menubar-pattern.html), [tabs](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/patterns/tabs/tabs-pattern.html), [combobox](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/patterns/combobox/combobox-pattern.html), [listbox](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/patterns/listbox/listbox-pattern.html), [table](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/patterns/table/table-pattern.html), [grid](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/patterns/grid/grid-pattern.html), [alert](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/patterns/alert/alert-pattern.html)
- [disclosure navigation example](https://github.com/w3c/aria-practices/blob/cd214bd34a458293874367971d546c7c08c0e5d7/content/patterns/disclosure/examples/disclosure-navigation.html): why site navigation avoids the menu role
- [Using ARIA](https://github.com/w3c/using-aria/blob/61311399969cffb626e6ba381b30ab362cd9159b/index.html): the rules of ARIA
- WCAG techniques [H102](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/html/H102.html) (native dialog), [H42](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/html/H42.html) and [H69](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/html/H69.html) (headings), [H63](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/html/H63.html) (`scope`), [G1](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/general/G1.html) (skip link)
- Radix [accessibility](https://github.com/radix-ui/website/blob/402e749613ab2e7ab7139c65b0029842b0360f07/data/primitives/docs/overview/accessibility.mdx) and [dialog](https://github.com/radix-ui/website/blob/402e749613ab2e7ab7139c65b0029842b0360f07/data/primitives/docs/components/dialog.mdx): what the library does and leaves to you
