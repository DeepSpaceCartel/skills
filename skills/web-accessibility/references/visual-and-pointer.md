# Contrast, layout, motion and pointer input

## Contrast

| What | Minimum | Criterion |
|---|---|---|
| Text | 4.5:1 | 1.4.3 (AA) |
| Large text: 18 point, or 14 point bold, and up | 3:1 | 1.4.3 (AA) |
| What is needed to recognise a control or its state | 3:1 against adjacent colours | 1.4.11 (AA) |
| Parts of an icon or chart needed to understand it | 3:1 against adjacent colours | 1.4.11 (AA) |

- Don't round: 4.499:1 fails.
- Placeholder text and text shown on hover count as text. Inactive controls and logos are exempt.
- A button that can be recognised by its text needs no border. If an edge is the only sign that a control is there, the edge needs 3:1.
- Take the colours from the CSS, not from a screenshot, because smoothing changes them.
- Colour can't be the only sign (1.4.1, A). Add a word, icon or shape to red and green states.

## Keyboard focus

- **Visible** (2.4.7, AA). The browser's default indicator is acceptable. Your own one must also reach 3:1 against
  what it sits on (1.4.11).
- **Not covered** (2.4.11, AA). Sticky headers, footers and cookie banners must not entirely hide the focused control. Partly
  hidden passes AA; not hidden at all is AAA (2.4.12).
- 2.4.13 (AAA) is a useful target for size: an area at least that of a 2 CSS pixel outline, with a 3:1 change.

Run in headless Chromium 155, without a sticky header and without forced colours:

```css
:root { --bar: 4rem; }

html { scroll-padding-top: var(--bar); }  /* room for a sticky header */

:focus-visible {
  outline: 2px solid #ffffff;       /* inner, light */
  outline-offset: 0;
  box-shadow: 0 0 0 4px #1a1a1a;    /* outer, dark */
}
```

Two bands that contrast 9:1 with each other leave at least one at 3:1 on any solid background. Keep the `outline`: browsers
commonly drop `box-shadow` in forced-colours mode.

## Zoom and reflow

- **Text to 200%** without losing content or function (1.4.4, AA). Don't disable zoom in the viewport `meta`.
- **Reflow** (1.4.10, AA): at 320 CSS pixels wide, people don't have to scroll both ways. That equals a 1280 pixel window at
  400% zoom.
- Data tables, maps, diagrams and editors with toolbars are exempt, but only that part. Put a wide table in its own scrolling
  container, so that the heading, filter and pagination around it still reflow.
- **Text spacing** (1.4.12, AA): nothing is cut off with line height 1.5, paragraph spacing 2, letter spacing 0.12 and word spacing
  0.16, each times the font size. Avoid fixed heights around text (this pack's advice).
- **Orientation** (1.3.4, AA): don't lock it.
- Flexbox `order` and grid placement move things visually, not in the DOM. The focus then jumps about (2.4.3).

## Content on hover or focus

Custom tooltips and hover menus must be (1.4.13, AA):

1. **dismissible** without moving the pointer or the focus, for example with Escape. Error messages, and content that covers
   nothing, are exempt;
2. **hoverable**: the pointer can move onto them;
3. **persistent**: they stay until dismissed, left, or no longer valid.

Whatever hover shows, keyboard focus must show as well (2.1.1).

## Motion

| Situation | Criterion |
|---|---|
| Moves by itself for over five seconds beside other content | Pause, stop or hide it: 2.2.2 (A) |
| Updates by itself beside other content, such as a live feed | Pause, stop, hide, or set how often: 2.2.2 (A) |
| Flashes | No more than three times a second: 2.3.1 (A) |
| Non-essential animation started by an action | Can be turned off: 2.3.3 (AAA) |

Honouring the reduced-motion setting answers 2.3.3, so AA doesn't demand it. Do it anyway: motion can make people ill, and it
is cheap (this pack's advice).

Not run in a browser:

```css
@media (prefers-reduced-motion: no-preference) {
  .panel { transition: transform 200ms ease-out; }
}
```

## Target size

2.5.8 (AA): a pointer target holds a 24 by 24 CSS pixel square. Smaller ones pass if a 24 pixel circle centred on each touches no
other target and no other small target's circle. Other exceptions: an equivalent control that is big enough, links within a
sentence, unmodified browser controls, and essential placement such as map pins.

Zooming in doesn't help to pass, since CSS pixels scale along. For main actions W3C suggests considering 44 by 44, the AAA
size (2.5.5).

## Dragging and swiping

Two criteria, easily confused:

- **2.5.7 Dragging Movements (AA)**: pick up, move, drop. Only the start and end matter. Sorting a list, a board, a slider.
- **2.5.1 Pointer Gestures (A)**: the path or direction matters, or several fingers are needed. Swiping a card left or right, pinching.

Both ask for a **single pointer** way: a click or a tap. A keyboard equivalent is needed too, under 2.1.1, but doesn't replace it, as
people on a touchscreen may have no keyboard. A swipe doesn't count as the alternative to a drag, nor a drag for a swipe.

| Interaction | Alternative |
|---|---|
| Sort a list | Up and down buttons, or a field with the position number |
| Move a card between columns | A "Move to" menu on the card |
| Slider | Click on the track, or a number field |
| Swipe a card to accept or decline | Accept and Decline buttons |
| Swipe between slides | Previous and Next buttons |

Make them real buttons and the same control also serves the keyboard. After a move, say where the item went in a
`role="status"` element (4.1.3) and keep the focus on the moved item (this pack's advice).

**Cancelling** (2.5.2, A): act on `click`, not on `pointerdown`. For a drag, dropping outside a target puts the item back, or
an undo is offered.

The browser's own scrolling isn't covered by either criterion, including a region made scrollable with CSS `overflow`. Your own
scrolling script is.

## Sources

WCAG at commit `0d5a559` (W3C Document License), paraphrased.

- Understanding: [contrast](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/20/contrast-minimum.html), [non-text contrast](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/21/non-text-contrast.html), [use of color](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/20/use-of-color.html), [focus visible](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/20/focus-visible.html), [focus not obscured](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/22/focus-not-obscured-minimum.html), [resize text](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/20/resize-text.html), [reflow](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/21/reflow.html), [hover or focus](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/21/content-on-hover-or-focus.html), [animation](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/21/animation-from-interactions.html), [target size](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/22/target-size-minimum.html), [dragging](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/22/dragging-movements.html), [pointer gestures](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/21/pointer-gestures.html), [pointer cancellation](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/21/pointer-cancellation.html)
- Criteria text: [text spacing](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/guidelines/sc/21/text-spacing.html), [focus appearance](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/guidelines/sc/22/focus-appearance.html), [pause, stop, hide](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/guidelines/sc/20/pause-stop-hide.html); [large-scale text](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/guidelines/terms/20/large-scale.html)
- Techniques: [C40](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/css/C40.html) (two-colour focus), [C43](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/css/C43.html) (`scroll-padding`), [C45](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/css/C45.html) (`:focus-visible`), [C39](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/css/C39.html) (reduced motion), [C31](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/css/C31.html) and [C32](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/css/C32.html) (reordering), [G219](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/general/G219.html) (drag alternatives)
- [axe rules](https://github.com/dequelabs/axe-core/blob/a2d21d2becd4d3c6fe391b5b54f48b71119e744d/doc/rule-descriptions.md): `meta-viewport`, disabled zoom mapped to 1.4.4
