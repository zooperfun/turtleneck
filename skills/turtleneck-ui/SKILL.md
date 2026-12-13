---
name: turtleneck-ui
description: Check whether a UI is built well - spacing, alignment, hierarchy, type, component consistency, states, and how text wraps and overflows at phone and desktop widths - and give measured, exact fixes. Reviews first and changes nothing until asked. Use for 'check the spacing', 'is this aligned', 'something looks off', 'why does this look off', 'pixel check', 'polish check', 'craft review', /turtleneck-ui. For whether people can finish the task, or for contrast, focus and keyboard access, use turtleneck. Levels are lite, full (default) and ultra.
---

# Turtleneck UI

The senior designer's second pass: the flow works, so is it built well? Find where layout, spacing, type and components make the screen harder to read, scan or tap than it should be. Not taste. Not a redesign.

Usability holes belong to `turtleneck`. Generic or decorative details belong to `turtleneck-deslop`. This skill checks craft: is each thing where, at the size and in the state, a person expects it?

## 1. Read the system first

- Find the system: CSS variables or a theme or Tailwind config, a `DESIGN.md`, a component library, Figma variables (use the Figma connector for Figma links), and neighboring screens. Read the tokens and shared components before judging a value.
- The system wins on scale and look: a gap, radius or type size that matches it is not a finding, whatever the defaults below say. Three floors still apply: touch targets (44px), readable text size (12px, and 16px for mobile inputs), and contrast (`node scripts/contrast.mjs <fg> <bg>`, in this skill's folder). If the system itself breaks one, report it against the token, as a `Decision:`, not as a defect on the page.
- Nothing documented? Infer the scale from what repeats (the most common gap, radius and type steps) and say so in one line.
- State the assumption: what the screen is for and the main action on it.
- Take the level from the request ("lite", "quick", "ultra", "deep"). Otherwise use Full.
  - **Lite:** one width (the one asked about, else phone). Majors, plus the one drift with the widest root.
  - **Full (default):** phone, desktop and 320px, the stress cases, and the states you can reach.
  - **Ultra:** Full, plus neighbouring screens for consistency, dark mode if it exists, and every state the task reaches.

## 2. Look at the render

Craft cannot be judged from source alone. Flex gaps, wrapping, and long or translated text only show up when the page is drawn.

- Open the page in a browser tool if one is available (Playwright, Chrome automation), at phone (about 390px), desktop (about 1280px) and a narrow 320px for anything pushed off screen. Measure from computed styles or the DOM: gaps, padding, box edges, font sizes, radii.
- At each width, run [scripts/measure.js](scripts/measure.js) through the browser tool's JavaScript evaluate. It returns the scale in use (each gap, padding, type size and radius with its count) and leads: elements off screen, clipped text, small targets, small text and small mobile inputs. Confirm each lead on the render before it becomes a finding, and measure anything else by hand.
- Try the stress cases: the longest name, text 30% longer (de, ja, ko), an empty and a full list, the focus and disabled states you can reach.
- **Screenshot only:** label every value **estimated from pixels**. Sample pixels for any size or contrast claim, and ignore drifts under 4px, which scaling or compression can cause.
- **Code without a render:** say **layout not measured**. Review only what the code shows (tokens, classes, hardcoded values) and mark each finding as inferred.

## 3. What to check

In this order, by how much it hurts the person using it. Each item has measurable checks in the [craft checks](references/craft-checks.md); read it when you start.

1. **Layout misleads or hides:** the primary action pushed off screen or under another element; spacing that groups unrelated things or separates related ones; text clipped, overflowing or wrapping to one word per line; buttons or text touching the edge of their section or card.
2. **Hierarchy:** one clear thing to read or do first. Check what stands out against what matters, and whether secondary actions compete with the main one.
3. **Rhythm and alignment:** gaps follow one scale; edges that should line up do; tight groups and generous separation between groups; icons sit on the text baseline and centre optically, not only mathematically.
4. **Type:** a small set of sizes; same-role text looks the same everywhere; line length and line height suit the size; numbers in columns align.
5. **Components:** the same control looks and behaves one way; same-type cards and buttons share padding and radius; nested radii are concentric (inner radius is about outer minus padding); icons come from one family.
6. **States and fit:** default, hover, focus, active, disabled, loading, empty and error each exist where the task reaches them. Targets are at least 44px on touch.

Starting numbers when the product has no scale of its own (defaults, not rules): spacing steps 4, 8, 12, 16, 24, 32, 48, 64, 96; 16px side inset on mobile; type steps about 1.25 apart; body 16px (14px in dense desktop UI, 16px for mobile inputs), line height 1.5 to 1.65, 45 to 75 characters a line; radii 4 / 8 / 16. More in the [craft checks](references/craft-checks.md).

## 4. Check before you report

- Every finding needs a measured value and a place: "card gap is 12px here and 24px on the next card (`Card.tsx:40`)", not "inconsistent spacing".
- Name the cause once, at its root. A drift that appears in six places is one missing token or one one-off component, not six findings. Say which: missing token, one-off that should reuse a component, a local defect, or a gap in the system itself.
- Deliberate deviation (a hero that breaks the scale on purpose) is a keep. Drop what is only your taste, or label it a judgment call.
- Do not report accessibility or usability findings here beyond one line each. Recommend `turtleneck` for usability, and a dedicated accessibility tool or audit for a full WCAG check.

## 5. Report

Start with exactly two lines: the assumed task and what you checked (widths, rendered or estimated from pixels or source only), then the fix to make first. Then **What to keep**: one or two lines on what is built well, only if true. Then findings, most severe first, up to five in full:

```
**Assumed task:** a user sends a message. **Checked:** /compose rendered at 390 and 1280px.
Fix first: keep Send visible when the sheet actions run out of room.

**What to keep**
- One 8px-step scale, used everywhere except the sheet.

**Findings**
1. **Major: The action row clips Send on phone**
   - **Where:** `Compose.tsx:88`, at 390px wide.
   - **Measured:** the row needs 374px; the sheet gives it 358px.
   - **Fix:** Reuse the wrapping action group from the settings sheet. **Done when:** both actions fit at 390px and 400px, and stay on one row at 1280px.
```

- **Major:** layout hides or misleads the main task. **Minor:** a measured inconsistency or misalignment with no effect on the task. Put minors under **Also**, one line each, numbered on.
- Name the smallest fix at the cause and the existing token, component, or responsive rule it can reuse. For layout, try the existing CSS or component pattern first. Add a breakpoint or component state only when the layout or interaction requires it. Mark a shared-system change or component rewrite `Decision:` and explain why it is needed.
- Give every fix a **Done when** check, including one-line items under **Also**. For responsive issues, use the measured width, locale, or state to reproduce the issue and check a nearby size and an existing working case. Base the fix on what actually needs to fit or how the control should behave.
- Aim for 150 words at Lite, 500 at Full, 800 at Ultra. Cut words before findings.

End with:
- `Verdict: fix 1 and 3 first.` (or `Verdict: built well, ship.`)
- **Not checked:** what you could not render or measure (widths, languages, states).
- `Say "fix 1 and 3", "fix all" or a number to apply.` when there are findings.

Review only until the user asks for fixes. A selection like `fix 1 and 2` is enough to apply those fixes within the proposed scope. Re-measure each **Done when** and report the results. If a fix turns out to need a shared-system change or component rewrite beyond that scope, raise it as a `Decision:` and continue with the other requested fixes.
