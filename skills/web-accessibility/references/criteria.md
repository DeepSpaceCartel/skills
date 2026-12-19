# WCAG 2.2: structure, conformance and the criteria that matter for apps

## How it is organised

- **Four principles**: perceivable (1), operable (2), understandable (3), robust (4).
- **13 guidelines** under them, such as 2.4 Navigable. Guidelines are goals and can't be tested.
- **Success criteria** under each guideline, such as 2.4.7 Focus Visible. These are testable and
  are what you conform to.
- **Techniques** (G1, H102, ARIA22) and **failures** (F78) are advice. A technique is one way
  to meet a criterion, never the only permitted way.

Each criterion has a level: A, AA or AAA. The number says nothing about the level: 2.2 put its new
criteria at the end of each guideline, so 3.3.7 is A and 3.3.8 is AA. Look the level up.

W3C advises against requiring AAA for whole sites, since some content can't meet all of it.

## What conformance asks for

All five, for each page:

1. **A level met in full.** AA means all A and all AA criteria, or an alternate version that
   conforms. A criterion with nothing on the page to apply to counts as met.
2. **Full pages.** No part left out. Each layout shown at a different screen size counts.
3. **Complete processes.** One failing step in a checkout fails every page of the checkout.
4. **Only accessibility-supported uses of technology.** It has to work in people's browsers and
   assistive technology, not only in the specification.
5. **Non-interference.** 1.4.2, 2.1.2, 2.2.2 and 2.3.1 apply to everything on the page, even to content
   you don't rely on for conformance.

Conformance isn't the same as usable. W3C recommends usability testing that includes people with
disabilities, in addition to testing the criteria.

## 2.1 and 2.2

2.2 keeps every criterion of 2.1 except one, and adds nine:

| New in 2.2 | Level |
|---|---|
| 2.4.11 Focus Not Obscured (Minimum) | AA |
| 2.4.12 Focus Not Obscured (Enhanced) | AAA |
| 2.4.13 Focus Appearance | AAA |
| 2.5.7 Dragging Movements | AA |
| 2.5.8 Target Size (Minimum) | AA |
| 3.2.6 Consistent Help | A |
| 3.3.7 Redundant Entry | A |
| 3.3.8 Accessible Authentication (Minimum) | AA |
| 3.3.9 Accessible Authentication (Enhanced) | AAA |

**4.1.1 Parsing was removed.** If a policy holds you to 2.0 or 2.1, you may still have to test
and report it.

A page that conforms to 2.2 is intended to conform to 2.1 and 2.0 as well. The working group
recommends 2.2 as the target even when a formal obligation names an earlier version. Which version
an obligation names is a question for whoever owns it.

## Criteria by type of screen

AA work includes the Level A rows. This is a selection, not the full list: a conformance check
goes through every A and AA criterion.

### Every screen

| Criterion | Level | What to do |
|---|---|---|
| 1.1.1 Non-text Content | A | Text alternative for images and icons; empty `alt` for decoration |
| 1.3.1 Info and Relationships | A | Structure in markup: headings, lists, tables, labels, groups |
| 1.3.2 Meaningful Sequence | A | DOM order makes sense without the CSS |
| 1.4.1 Use of Color | A | Never colour alone for state, errors or links |
| 1.4.3 Contrast (Minimum) | AA | Text 4.5:1, large text 3:1 |
| 1.4.10 Reflow | AA | Works at 320 CSS pixels wide without scrolling both ways |
| 1.4.11 Non-text Contrast | AA | 3:1 for controls, their states, and meaningful graphics |
| 2.1.1 Keyboard | A | Every function works from a keyboard |
| 2.4.1 Bypass Blocks | A | A skip link, landmarks or headings past repeated blocks |
| 2.4.2 Page Titled | A | A title that describes this page |
| 2.4.3 Focus Order | A | The tab order keeps meaning and operation |
| 2.4.6 Headings and Labels | AA | They describe the topic or purpose |
| 2.4.7 Focus Visible | AA | A visible keyboard focus indicator |
| 2.4.11 Focus Not Obscured (Minimum) | AA | Sticky content never fully covers the focused control |
| 2.5.8 Target Size (Minimum) | AA | 24 by 24 CSS pixels, or enough space around |
| 3.1.1 Language of Page | A | `lang` on `html` |
| 4.1.2 Name, Role, Value | A | Every control exposes its name, role and state |

### Forms and sign-in

| Criterion | Level | What to do |
|---|---|---|
| 1.3.5 Identify Input Purpose | AA | `autocomplete` tokens on fields about the user |
| 2.2.1 Timing Adjustable | A | Let people turn off, adjust or extend a time limit |
| 2.5.3 Label in Name | A | The accessible name contains the visible label |
| 3.2.2 On Input | A | Changing a field doesn't change the context without warning |
| 3.3.1 Error Identification | A | Name the field in error and describe the error in text |
| 3.3.2 Labels or Instructions | A | Labels, formats and required fields are stated |
| 3.3.3 Error Suggestion | AA | Say how to fix it when you know |
| 3.3.4 Error Prevention (Legal, Financial, Data) | AA | Reversible, checked or confirmed |
| 3.3.7 Redundant Entry | A | Don't ask twice in the same process |
| 3.3.8 Accessible Authentication (Minimum) | AA | No memory, puzzle or retyping test without a way round it |

### Tables, dialogs and menus

| Criterion | Level | Where it bites |
|---|---|---|
| 1.3.1 Info and Relationships | A | Table headers are `th`, not bold `td` |
| 1.4.13 Content on Hover or Focus | AA | Tooltips and hover menus can be dismissed, hovered, and stay |
| 2.1.2 No Keyboard Trap | A | Focus may stay inside an open modal only if a key closes it |
| 2.4.3 Focus Order | A | Focus goes into the dialog and comes back |
| 3.2.1 On Focus | A | Receiving focus never opens a page or submits |
| 4.1.2 Name, Role, Value | A | `aria-expanded`, `aria-selected` and sort state stay true |

### Live updates and motion

| Criterion | Level | What to do |
|---|---|---|
| 2.2.2 Pause, Stop, Hide | A | Control over content that updates or moves by itself |
| 2.3.1 Three Flashes or Below Threshold | A | Nothing flashes more than three times a second |
| 4.1.3 Status Messages | AA | Announced without taking the focus |
| 2.3.3 Animation from Interactions | AAA | Beyond AA: honour the reduced-motion setting |

### Drag, swipe and touch

| Criterion | Level | What to do |
|---|---|---|
| 1.3.4 Orientation | AA | Don't lock to portrait or landscape |
| 2.5.1 Pointer Gestures | A | Swipes and pinches have a simple pointer alternative |
| 2.5.2 Pointer Cancellation | A | Act when the pointer is released, or allow undo |
| 2.5.4 Motion Actuation | A | Shaking or tilting also has a control, and can be turned off |
| 2.5.7 Dragging Movements | AA | A way to do it by click or tap, without a drag |

## Sources

WCAG at commit `0d5a559` (W3C Document License), paraphrased; the linked text is what counts.

- [guidelines/index.html](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/guidelines/index.html): layers, numbering, new criteria, conformance requirements, order of the criteria
- [guidelines/sc/20](https://github.com/w3c/wcag/tree/0d5a5598eec2d3e5ed0b516b3968b841832e1340/guidelines/sc/20), [sc/21](https://github.com/w3c/wcag/tree/0d5a5598eec2d3e5ed0b516b3968b841832e1340/guidelines/sc/21), [sc/22](https://github.com/w3c/wcag/tree/0d5a5598eec2d3e5ed0b516b3968b841832e1340/guidelines/sc/22): text and level of each criterion
- [understanding/20/no-keyboard-trap.html](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/20/no-keyboard-trap.html): focus held inside a modal
- [understanding/conformance.html](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/conformance.html): criteria with nothing to apply to, usability testing, levels
