# Changelog

## Unreleased

- Add an Antigravity plugin manifest (`.antigravity-plugin/plugin.json`) so `agy plugin install` bundles all three skills. README lists the Antigravity install commands.
- Add `NOTICE.md` and a README Credits section naming the public work the checks draw on, with licences.
- Rename `turtleneck-review` to `turtleneck`, so `/turtleneck` (Claude Code) and `$turtleneck` (Codex) run a review directly.
- Add `turtleneck-ui`, which checks spacing, alignment, hierarchy, type, components and states at phone and desktop widths.
- Remove `turtleneck-a11y`. The `turtleneck` review keeps its Access and Contrast checks and adds a Layout check for rendered pages. For a full WCAG audit, use a dedicated tool.
- Add `code-checks` and `cognitive-load` references to the `turtleneck` review for UI source and overloaded screens, including a check for defaults that share data or spend money.
- Add the `craft-checks` reference to `turtleneck-ui`.
- Add `copy-checks` to the `turtleneck` review, with First read and Trust checks: message hierarchy, component copy, tone, AI disclosure and defaults that disagree with the wording.
- Add a States check to the `turtleneck` review, a fuller AI copy-tells list to `turtleneck-deslop`, and 320px, overlap, empty-area and hover-shift checks to `turtleneck-ui`.
- Fix the `turtleneck` description so the skill passes upload validation (no angle brackets), and sharpen all three descriptions so "UI review", "polish" and "looks generic" requests reach the right skill. Contrast, focus and keyboard requests now go to `turtleneck`; a full WCAG audit goes to a dedicated tool.
- Add `scripts/contrast.mjs` to the `turtleneck` review for exact contrast ratios.
- `turtleneck-ui` now defines its Lite, Full and Ultra levels, labels screenshot measurements "estimated from pixels", and opens its report like the review (task, what was checked, fix first, what to keep).
- Move motion easing and timing from the review's code checks to `turtleneck-ui`. The readable-text floor is now 12px, plus 16px for mobile inputs; primary-button side follows the platform rather than a fixed rule.
- `turtleneck-deslop` marks its suggested direction as a `Decision:` for the author.
- Add `scripts/measure.js` to `turtleneck-ui`: run in the browser at each width, it reports the spacing, type and radius scale in use, plus elements off screen, clipped text, small targets, small text and small mobile inputs.
- `turtleneck-ui` ships its own copy of `contrast.mjs`, so it can check a token's contrast when installed on its own.
- `turtleneck-ui` proposes the smallest fix that fits the existing design system, gives every finding a **Done when** check, and flags broader changes that emerge during implementation.
- `turtleneck-deslop` now has Lite, Full and Ultra levels and a word budget (150 / 500 / 800), like the other two skills.
- The `turtleneck` contrast check says what to do when `node` isn't available.
- All three skills walk the task before consulting checklists and use neutral report fields. UI ranks measured issues by their effect on the task. Review bases cognitive-load severity on the user's actual decision. Deslop checks a detail's purpose before recommending a cut.
- `turtleneck-ui` reuses one browser session for the review and adds targeted checks when they can change a finding, its severity or its fix.

## 0.1.0-alpha.2

- Bundle all three skills for installation through the Turtleneck marketplace in Codex and Claude Code.

## 0.1.0-alpha.1

First development snapshot ahead of the public release.

- `turtleneck-review` reviews usability, visual hierarchy, and copy. It can also run a heuristic evaluation.
- `turtleneck-a11y` checks accessibility against WCAG 2.2 AA and identifies checks that need manual testing.
- `turtleneck-deslop` flags generic visual and copy patterns for review.
