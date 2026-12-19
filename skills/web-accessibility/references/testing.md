# Testing and writing down the result

## What automated rules can tell you

- A failed rule is a real finding, with rare exceptions. A **passed** rule means no such failure was found. W3C's page on test
  rules says a pass doesn't necessarily mean the criterion is satisfied, and that checking all of it typically takes people.
- axe-core's README says it finds 57% of WCAG issues on average. That is Deque's figure for its own tool.
- Playwright's docs recommend automated tests, manual assessment **and** testing with users.

| Rules can find | People have to judge |
|---|---|
| A missing name, label, `alt`, title or `lang` | Whether the name, label or `alt` is the right one |
| Invalid ARIA attributes, roles and parents | Whether the widget's keys do what the role promises |
| Text contrast on plain backgrounds | Contrast of icons, borders and focus indicators |
| Small, crowded targets | Whether a drag or swipe has an alternative |
| A focusable element inside `aria-hidden` | Whether the focus goes to the right place and stays visible |
| `autocomplete` values that don't exist | Whether an error message helps, or is announced |

For example, a field whose only name is a `placeholder` passed axe-core 4.14.1's WCAG rules when we tried it in jsdom.

The right column is this pack's reading of the rule list: axe-core 4.14 has no default rule for those. Its only 2.2 rule is
`target-size`. Counting the success-criterion tags in its rule list, 21 of the 55 A and AA criteria have at least one default rule (this pack's
count), and a rule covers only part of its criterion.

## axe-core tags

| Tag | Runs |
|---|---|
| `wcag2a`, `wcag2aa` | 2.0 level A and AA |
| `wcag21a`, `wcag21aa` | 2.1 additions |
| `wcag22aa` | 2.2 AA additions. The docs list no `wcag22a` tag |
| `best-practice` | Not required by WCAG: `heading-order`, `region`, `landmark-*`, `page-has-heading-one`, `aria-dialog-name`, `tabindex` |
| `wcag258` and so on | One criterion |
| `experimental` | Off by default |

Limiting a scan to WCAG tags switches off the best-practice rules. Run them as a second, separate check, so that advice isn't
reported as a WCAG failure (this pack's advice).

## Results

`axe.run(context, options)` gives four arrays:

- `violations`: elements that failed;
- `incomplete`: axe couldn't decide. **Somebody has to look**;
- `passes`;
- `inapplicable`: nothing on the page to check.

Each entry has `id`, `impact` (minor, moderate, serious, critical), `help`, `helpUrl`, `tags` and `nodes`, with a CSS `target` per node.
The impact is axe's general estimate; weigh it in your own context.

In a page or a unit test, without a builder:

```js
const results = await axe.run(document.querySelector('main'), {
  runOnly: ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'],
  rules: { 'color-contrast': { enabled: false } },   // only under jsdom
});
```

Under jsdom, support is limited and `color-contrast` doesn't work. Use a real browser for the checks that count.

## With Playwright

`@axe-core/playwright` follows axe-core's major and minor version, and axe-core minors can report new issues. Pin it, and plan
the upgrades. `analyze()` scans the page **in its current state**, so open things first. This example passed in headless
Chromium 155 with `@axe-core/playwright` 4.14.1 and `@playwright/test` 1.66.1, on the page from [SKILL.md](../SKILL.md). Set `baseURL` in the Playwright configuration so that `/projects` resolves.

```ts
import { test as base, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

const WCAG_AA = ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'];

const test = base.extend<{ scan: (state: string) => Promise<void> }>({
  scan: async ({ page }, use, testInfo) => {
    await use(async (state) => {
      const results = await new AxeBuilder({ page }).withTags(WCAG_AA).analyze();
      await testInfo.attach(`axe-${state}`, {
        body: JSON.stringify({ violations: results.violations, review: results.incomplete }, null, 2),
        contentType: 'application/json',
      });
      const found = results.violations.map((v) => ({ rule: v.id, targets: v.nodes.map((n) => n.target) }));
      expect.soft(found, `detectable violations: ${state}`).toEqual([]);
    });
  },
});

test('renaming a project: no detectable violations, and the keyboard works', async ({ page, scan }) => {
  await page.goto('/projects');
  await scan('list');

  const open = page.getByRole('button', { name: 'Rename Atlas' });
  await open.focus();
  await page.keyboard.press('Enter');
  const dialog = page.getByRole('dialog', { name: 'Rename project' });
  await expect(dialog).toBeVisible();
  await scan('dialog');

  const name = dialog.getByLabel('Project name');
  await expect(name).toBeFocused();
  await name.fill('');
  await page.keyboard.press('Enter');
  await expect(name).toHaveAccessibleDescription(/Enter a project name/);
  await scan('error');

  await page.keyboard.press('Escape');
  await expect(dialog).toBeHidden();
  await expect(open).toBeFocused();
});

test('the list has no page-level sideways scroll at 320 pixels', async ({ page }) => {
  await page.setViewportSize({ width: 320, height: 640 });
  await page.goto('/projects');
  const overflow = await page.evaluate(
    () => document.documentElement.scrollWidth - document.documentElement.clientWidth,
  );
  expect(overflow).toBeLessThanOrEqual(0);
});
```

The second test is a rough check of 1.4.10 (this pack's advice): exempt content may scroll, and cut-off text goes unnoticed.

Useful besides: `toHaveAccessibleName`, `toMatchAriaSnapshot` for the structure of a region, and
`page.emulateMedia({ reducedMotion: 'reduce' })`.

**Known issues.** `exclude()` skips an element, everything inside it, and every rule. `disableRules()` drops a rule everywhere. A snapshot of
rule ids plus targets is narrower. Don't snapshot the whole `violations` array: it holds HTML that changes. Record each exception with
an owner and a date (this pack's advice).

## The manual pass

Put together by this pack from W3C's test procedures and the APG. Do it for each screen, and each state of it.

**Keyboard only**

1. Tab from the top. The first stop is a skip link, if that is how you meet 2.4.1, and it moves the focus.
2. At each stop: can you see the focus, is it uncovered, does the order make sense?
3. Operate everything, using the keys in [widgets.md](widgets.md).
4. Open and close each dialog and menu. Focus goes in, stays in a modal, and comes back.
5. Delete something and submit a wrong form. Where is the focus now?

**Pointer, zoom and settings**

1. Do each drag and swipe with single clicks or taps.
2. Zoom a 1280 pixel window to 400%, then check text at 200%.
3. Apply the 1.4.12 text spacing, turn on reduced motion, and try forced colours.
4. Measure contrast of borders, icons, states and focus indicators.

**Screen reader**

1. Move by headings and by landmarks. Do they describe the page?
2. Go through each control: name, role, state, description.
3. Read a table: are headers announced with cells?
4. Trigger each status and error. Is it spoken, once, in full?

Choose combinations your users have. axe-core tests its support with, among others, NVDA and Firefox, JAWS and Chrome, VoiceOver and Safari on macOS
and iOS, and TalkBack and Chrome on Android. Test on a phone as well: the APG warns about gaps there.

## Writing down the result

Keep a record per screen: the criterion, the result (met, not met, nothing to apply to, **not checked**), how it was checked, and the
evidence. Leave "not checked" in place; it isn't a pass. (This pack's advice.)

```text
Screen: project list, with rename dialog and error state     Date: 2026-12-18
Target: WCAG 2.2 level AA        Build: 1.8.0
Automated: axe-core 4.14.1, tags wcag2a wcag2aa wcag21a wcag21aa wcag22aa
           0 detectable violations, 2 to review (color-contrast over an image)
Manual:    keyboard, whole screen; NVDA with Firefox, whole screen
2.4.7  met          every stop, light and dark theme
2.5.7  not met      no click alternative to sorting; issue 412
1.4.12 not checked
Conclusion: does not conform yet (2.5.7). 1.4.12 is open.
```

A conformance claim is optional. If you make one, W3C requires: the date; the title, version and URI of the guidelines; the level; which pages are
covered; and the technologies relied on. Listing the browsers and assistive technology tested is recommended. Claim only when every A and AA criterion has
been evaluated and met on full pages and complete processes.

For third-party content you don't control, a **statement of partial conformance** can say that the page doesn't conform, but would if the named
parts were removed.

## Sources

- axe-core at `a2d21d2` (4.14.1, MPL-2.0): [API.md](https://github.com/dequelabs/axe-core/blob/a2d21d2becd4d3c6fe391b5b54f48b71119e744d/doc/API.md) (tags, options, results), [rule-descriptions.md](https://github.com/dequelabs/axe-core/blob/a2d21d2becd4d3c6fe391b5b54f48b71119e744d/doc/rule-descriptions.md), [README](https://github.com/dequelabs/axe-core/blob/a2d21d2becd4d3c6fe391b5b54f48b71119e744d/README.md) (57%, jsdom), [issue_impact.md](https://github.com/dequelabs/axe-core/blob/a2d21d2becd4d3c6fe391b5b54f48b71119e744d/doc/issue_impact.md), [accessibility-supported.md](https://github.com/dequelabs/axe-core/blob/a2d21d2becd4d3c6fe391b5b54f48b71119e744d/doc/accessibility-supported.md) (screen readers), [release-and-support.md](https://github.com/dequelabs/axe-core/blob/a2d21d2becd4d3c6fe391b5b54f48b71119e744d/doc/release-and-support.md) (upgrades)
- [@axe-core/playwright README](https://github.com/dequelabs/axe-core-npm/blob/ff3a772dac499478fb0c312c8dbeaceb3dd31562/packages/playwright/README.md): builder methods, versioning
- Playwright at `e9e9edc` (Apache-2.0): [accessibility testing](https://github.com/microsoft/playwright/blob/e9e9edc4517c0c26113861c59b1a0708f7998671/docs/src/accessibility-testing-js.md), [aria snapshots](https://github.com/microsoft/playwright/blob/e9e9edc4517c0c26113861c59b1a0708f7998671/docs/src/aria-snapshots.md), [locator assertions](https://github.com/microsoft/playwright/blob/e9e9edc4517c0c26113861c59b1a0708f7998671/docs/src/api/class-locatorassertions.md), [soft assertions](https://github.com/microsoft/playwright/blob/e9e9edc4517c0c26113861c59b1a0708f7998671/docs/src/test-assertions-js.md), [fixtures](https://github.com/microsoft/playwright/blob/e9e9edc4517c0c26113861c59b1a0708f7998671/docs/src/test-fixtures-js.md), [`baseURL`](https://github.com/microsoft/playwright/blob/e9e9edc4517c0c26113861c59b1a0708f7998671/docs/src/test-webserver-js.md), [locator](https://github.com/microsoft/playwright/blob/e9e9edc4517c0c26113861c59b1a0708f7998671/docs/src/api/class-locator.md), [keyboard](https://github.com/microsoft/playwright/blob/e9e9edc4517c0c26113861c59b1a0708f7998671/docs/src/api/class-keyboard.md), [page API](https://github.com/microsoft/playwright/blob/e9e9edc4517c0c26113861c59b1a0708f7998671/docs/src/api/class-page.md)
- WCAG at `0d5a559`: [understanding test rules](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/understanding-act-rules.html) (what a pass means), [conformance](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/understanding/conformance.html), [conformance claims and partial conformance](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/guidelines/index.html); test procedures in techniques [G1](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/general/G1.html), [H102](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/html/H102.html), [C43](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/css/C43.html), [C45](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/css/C45.html), [ARIA19](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/aria/ARIA19.html), [ARIA22](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/aria/ARIA22.html), [G219](https://github.com/w3c/wcag/blob/0d5a5598eec2d3e5ed0b516b3968b841832e1340/techniques/general/G219.html)
