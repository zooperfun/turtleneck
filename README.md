# Turtleneck

![The Turtleneck mascot, a designer in a black turtleneck and round glasses](assets/turtle-neck.png)

> You know him. Black turtleneck. Round glasses. Spots a 0.5px misalignment from across the room.
> Quotes Dieter Rams. Despises Inter.
>
> He looks at your screen, points at a divider and deletes it. Conversion goes up 20%.

Turtleneck puts him inside your AI agent. He asks every border, shadow, color and screen what it's for.

**AI built your app. Turtleneck checks whether people can actually use it.**

- **Review** gives you a second opinion on your own design. See where users might struggle, what to fix first and what to keep.
- **UI** checks the craft: spacing, alignment, hierarchy, type and states at phone and desktop widths.
- **Deslop** strips the AI default look and keeps only what has a job.

You bring the screens. He brings the fixes.

[Quick start](#quick-start) · [Choose a skill](#choose-a-skill) · [Example review](#example-review) · [Changelog](CHANGELOG.md)

## Quick start

### 1. Install the skills

From your project, with Node.js 22.20+:

**Codex**

```bash
npx --yes skills add zooperfun/turtleneck \
  --skill turtleneck turtleneck-ui turtleneck-deslop \
  --agent codex --yes
```

**Claude Code**

```bash
npx --yes skills add zooperfun/turtleneck \
  --skill turtleneck turtleneck-ui turtleneck-deslop \
  --agent claude-code --yes
```

Add `--global` to install for all projects, or list fewer skills after `--skill`. [Skills CLI options](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

### 2. Run a review

Type `$turtleneck` in Codex or `/turtleneck` in Claude Code, then say who's using the screen, what they're trying to do and what success looks like.

> Review `src/InviteForm.tsx`. A workspace admin needs to invite a contractor who can comment but cannot edit.

| You share | It checks |
|---|---|
| Screenshots | Hierarchy, copy and the states you captured. |
| Figma link | Layout and designed states, via your agent's Figma connector. |
| Source file | What the code does, with file and line references. |
| Preview URL | The real flow: completing, going back, retrying after errors. |

[Input guide](skills/turtleneck/references/inputs.md)

### 3. Pick what to fix

Findings are numbered. Reply `Fix 1 and 3` to apply them and recheck each **Done when**.

## Choose a skill

| Skill | Use it when | Try asking |
|---|---|---|
| [`turtleneck`](skills/turtleneck/SKILL.md) | You're about to ship. Usability, hierarchy, copy and accessibility basics. | “Use turtleneck on onboarding. Can a team lead create a workspace and reach the invite step?” |
| [`turtleneck-ui`](skills/turtleneck-ui/SKILL.md) | It works but looks off. Spacing, alignment, type and states at phone and desktop widths. | “Use turtleneck-ui on the landing page. Check how the German text wraps on phone.” |
| [`turtleneck-deslop`](skills/turtleneck-deslop/SKILL.md) | It looks templated. Cuts decoration with no job. | “Use turtleneck-deslop on the landing page. Keep our brand assets.” |

Accessibility checks cover labels, contrast, target size, focus and keyboard. Not a full WCAG audit.

`turtleneck-ui` measures the rendered page at ~390px and ~1280px. From screenshots, values are marked **estimated from pixels**; from source alone, **layout not measured**. [What it checks](skills/turtleneck-ui/references/craft-checks.md)

### Review depth

- **Lite**: blockers on one screen, smallest fixes.
- **Full** (default): follows the task to its outcome and its likeliest failure.
- **Ultra**: also asks whether each step and field earns its place.

Ask for a **heuristic evaluation** to add passes against Nielsen's ten heuristics. [Method](skills/turtleneck/references/heuristics.md)

## Example review

> Use turtleneck on `checkout.html`. A returning buyer wants to subscribe to two bags of coffee a month. Check what happens if they enter an invalid card number.

| | Finding |
|---|---|
| **Fix first** | A card validation error wipes the form, including the buyer’s delivery details. |
| **Where** | The failed-submit branch calls `form.reset()` at `checkout.html:135`. |
| **Fix** | Preserve the buyer’s entries and show a useful error beside the card field. |
| **Done when** | After an invalid entry, the buyer can correct the card number and retry without retyping the delivery details. |
| **What to keep** | The order summary stays in view and names exactly what the buyer will receive. |

## Example UI finding

> Use turtleneck-ui on the compose sheet. Check spacing and alignment at phone and desktop widths.

| | Finding |
|---|---|
| **Fix first** | The Send button sits under the keyboard on phone. |
| **Where** | `Compose.tsx:88`, at 390px wide. |
| **Measured** | The button's bottom edge is at 812px; the sheet ends at 760px. |
| **Fix** | `.sheet` bottom padding `16px` becomes `calc(16px + env(safe-area-inset-bottom))`. |
| **Done when** | The button is fully visible at 390x844 with the keyboard open. |

## Data handling

Turtleneck is Markdown skills only, with no telemetry. Your agent, and any browser or connector it uses (like Figma), handles what you share under its own policy.

## Credits

Turtleneck's checks draw on public design guidance, including Vercel Labs' web-interface-guidelines, Paul Bakaus's impeccable and Marie-Claire Dean's designer-skills. See [NOTICE.md](NOTICE.md) for sources and licences.

## License

MIT. See [LICENSE](LICENSE).
