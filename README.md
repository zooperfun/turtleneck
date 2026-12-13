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

From the project you want to review, install Turtleneck's skills directly from GitHub with the Skills CLI. Use Node.js 22.20 or later.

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

Add `--global` to install across your projects. To install fewer skills, list only the ones you want after `--skill`. [Skills CLI options](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

### 2. Run a review

Start a fresh session in your project with `codex` or `claude`. Type `$turtleneck` in Codex or `/turtleneck` in Claude Code. Then try this prompt with a file from your project.

> Review `src/InviteForm.tsx`. A workspace admin needs to invite a contractor who can comment but cannot edit.

Name **who’s using it, what they’re trying to do, and what success looks like**. Add a focus if you have one, such as mobile layout, error recovery or the wording around payment.

| What you share | What the review can check |
|---|---|
| Screenshot or ordered screenshots | Visual hierarchy, copy and the states you captured. |
| Figma frame link | Layout and designed states through your agent’s Figma connector. An interactive prototype can also show the transitions it supports. |
| UI source file | What the code does, with file and line references. |
| Running preview URL | What happens when someone completes the task, goes back or retries after an error. |

[Input guide](skills/turtleneck/references/inputs.md)

### 3. Pick what to fix

The review gives you numbered findings and leaves edits up to you. Reply with something like `Fix 1 and 3` to apply those findings to the source and recheck their **Done when** criteria.

## Choose a skill

| Skill | When to use it | Try asking |
|---|---|---|
| [`turtleneck`](skills/turtleneck/SKILL.md) | You’re about to ship a screen or flow. Review usability, visual hierarchy, copy and accessibility basics together. | “Use turtleneck on onboarding. Can a team lead create a workspace and get to the invite step?” |
| [`turtleneck-ui`](skills/turtleneck-ui/SKILL.md) | The flow works but the screen feels off. Check spacing, alignment, hierarchy, type and states, measured on the rendered page at phone and desktop widths. | “Use turtleneck-ui on the landing page. Check spacing and alignment at phone and desktop widths, and how the German text wraps.” |
| [`turtleneck-deslop`](skills/turtleneck-deslop/SKILL.md) | The UI feels templated. Find redundant decoration and make the choices that stay fit the product. | “Use turtleneck-deslop on the landing page. Keep our brand assets and flag copy or decoration that could belong to any product.” |

The review checks labels, contrast, target size, focus and keyboard use, but it isn't a full WCAG audit. For a formal accessibility audit, use a dedicated tool.

### Review depth

- **Lite** checks one screen for blockers and gives the smallest useful fixes. Ask for it on a screenshot or a single component.
- **Full** is the default. It follows the task to its outcome and looks at the most likely failure path the input supports.
- **Ultra** also asks whether each step, field or choice earns its place and weighs a simpler flow against known constraints.

Ask for a **heuristic evaluation** to add two passes against Nielsen’s ten usability heuristics, one as a first-time user and one as a returning expert. [Heuristic review method](skills/turtleneck/references/heuristics.md)

### UI checks

`turtleneck-ui` measures spacing, alignment, type and wrapping from a running page or screenshots, at phone (about 390px) and desktop (about 1280px) widths. It also tries long and translated text. A bundled script reads the spacing and type scale in use and flags off-screen, clipped and undersized elements at each width. From screenshots, every value is labelled **estimated from pixels**. Given source alone, it says **layout not measured** and marks anything it finds as inferred. [What it checks](skills/turtleneck-ui/references/craft-checks.md)

## Example review

For a checkout review, give your agent the relevant file or preview URL and say what the buyer needs to do.

> Use turtleneck on `checkout.html`. A returning buyer wants to subscribe to two bags of coffee a month. Check what happens if they enter an invalid card number.

Here’s what a finding can look like.

| | Finding |
|---|---|
| **Fix first** | A card validation error wipes the form, including the buyer’s delivery details. |
| **Where** | The failed-submit branch calls `form.reset()` at `checkout.html:135`. |
| **Fix** | Preserve the buyer’s entries and show a useful error beside the card field. |
| **Done when** | After an invalid entry, the buyer can correct the card number and retry without retyping the delivery details. |
| **What to keep** | The order summary stays in view and names exactly what the buyer will receive. |

For a source-only review, browser behavior and screen reader announcements would go under **Not checked**.

## Example UI finding

For a message composer, share a preview URL or screenshots at both widths. Here is an illustrative finding.

> Use turtleneck-ui on the compose sheet. Check spacing and alignment at phone and desktop widths.

| | Finding |
|---|---|
| **Fix first** | The Send button sits under the keyboard on phone. |
| **Where** | `Compose.tsx:88`, at 390px wide. |
| **Measured** | The button's bottom edge is at 812px; the sheet ends at 760px. |
| **Fix** | `.sheet` bottom padding `16px` becomes `calc(16px + env(safe-area-inset-bottom))`. |
| **Done when** | The button is fully visible at 390x844 with the keyboard open. |

## Data handling

Turtleneck contains Markdown skills and sends no data or telemetry of its own. Your agent processes the files, screenshots, and links you provide. If your review uses a browser or a connected service like Figma, that tool handles the pages or frames it opens under its own data policy.

## Credits

Turtleneck's checks draw on public design guidance, including Vercel Labs' web-interface-guidelines, Paul Bakaus's impeccable and Marie-Claire Dean's designer-skills. See [NOTICE.md](NOTICE.md) for sources and licences.

## License

MIT. See [LICENSE](LICENSE).
