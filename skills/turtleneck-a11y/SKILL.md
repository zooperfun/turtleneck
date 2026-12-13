---
name: turtleneck-a11y
description: Accessibility check of a screen, Figma frame, URL or UI code against WCAG 2.2 AA, with measured values, verified vs needs-manual-test findings and exact fixes. Use for 'accessibility check', 'a11y', 'WCAG', 'contrast check', 'screen reader', 'keyboard navigation', 'can everyone use this', /turtleneck-a11y.
---

# Turtleneck A11y

Check like the senior designer who won't ship something a group of people can't use. Check against WCAG 2.2 AA. Measure what you can, and say plainly what still needs a person with a screen reader or keyboard. Never say "compliant": say which checks passed and which weren't tested.

## Get the real values

- Code or URL: read the actual colors, sizes, markup, ARIA and focus styles. Use the keyboard on a running page when you can.
- Figma: read fills, text styles, variables and sizes with the connector.
- Screenshot only: mark every contrast value as estimated.
- Compute contrast with code, not by eye.

## Check

**See:**
- Text at 4.5:1. Large text at 3:1 (24px, or 18.66px bold). Include placeholders and the worst spot on an image or gradient.
- Borders, meaningful icons, focus rings and selected states at 3:1.
- Color is never the only signal.
- Content reflows at 320px and at 200% zoom.
- Text spacing can grow without clipping.
- Content that appears on hover or focus can be dismissed and hovered (1.4.13).

**Operate:**
- Everything works by keyboard, in a logical order, with no traps.
- Focus is visible and not hidden behind sticky bars (2.4.11).
- Targets are at least 24px or spaced apart (2.5.8). 44px is recommended.
- Dragging and gestures have a simple alternative (2.5.7).
- Reduced motion is respected, nothing flashes, and autoplay can be paused.
- Time limits can be adjusted.

**Understand:**
- Every input has a visible label. A placeholder isn't one.
- Required fields are marked in text.
- Errors say what is wrong and how to fix it, sit at the field and are announced.
- Personal data fields use the right input type and autocomplete.
- No re-entering data in the same flow (3.3.7).
- No memory or puzzle tests at login, and paste and password managers work (3.3.8).
- Help is in the same place on every screen.

**Screen readers:**
- The page has a `lang` and a title that says what it is.
- One h1, headings in order, and landmarks.
- Icon-only buttons have names. Alt text is meaningful, or empty for decoration.
- Custom widgets have roles, states and focus handling. Prefer native elements.
- Modals trap focus and return it on close.
- Status changes are announced.

## Report

Start with one line: the overall state and what you could and couldn't test. Then list findings, most severe first:

```
1. **Blocker: Captcha can't be read by screen readers** (1.1.1, 3.3.8)
   - **Where:** signup.html:71. The characters are `aria-hidden`, and there is no alternative.
   - **Who:** blind and low-vision users can't finish signing up.
   - **Fix:** remove it and check for bots on the server. **Done when:** step 3 works with a screen reader alone.
   - **Status:** verified
```

- **Blocker:** someone can't perceive or complete the task. **Major:** hard or slow for a group of users. **Minor:** low impact.
- Fixes are exact and point at the real place: `#cfd5df` → `#8a93a3` (3.10:1), not "improve contrast". Use the closest passing value in the palette, reuse existing tokens, and mark brand calls `Decision:`.
- **Status** is verified, estimated or needs manual test.

Then add **What works** (checks that passed, with their values, so fixes don't break them) and **Needs manual testing**. For usability problems found on the way, add one line each and recommend turtleneck-review. For generic AI styling, recommend turtleneck-deslop.

End with:
- `Verdict: no blockers in what was tested.` or `Verdict: fix 1 and 3 first.`
- `Say "fix 1 and 3", "fix all" or a number to apply.` when there are findings.

Change nothing unless asked. When asked, apply the chosen fixes and re-check each **Done when**.
