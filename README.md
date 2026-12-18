# Turtleneck

**Every pixel needs a reason.**

Use Turtleneck to get feedback on a design before you build it or to find problems in an app you’re about to ship. Share a Figma frame, a screenshot, a source file, or a running preview.

- **`turtleneck` — Usability review.** Find where users might get stuck and what to fix first. Covers flows, copy and accessibility basics.
- **`turtleneck-ui` — Visual polish.** Check spacing, alignment, typography and how layouts hold up on phones and desktops.
- **`turtleneck-deslop` — Make the design feel specific to your product.** Spot generic card grids, template copy and decoration, then decide what to cut or change.

[Quick start](#quick-start) · [Choose a skill](#choose-a-skill) · [Example review](#example-review) · [Changelog](CHANGELOG.md)

![Ink portrait of the Turtleneck mascot in round glasses and a black turtleneck](./assets/turtleneck-portrait.png)

> You know him. Black turtleneck. Round glasses. Spots a 0.5px misalignment from across the room.
> Quotes Dieter Rams. Despises Inter.
>
> He looks at your screen, points at a divider and asks what it's for.

## Quick start

### 1. Install the skills

In your project directory, run the command for your agent. The installer requires Node.js 22.20 or later and Git.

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

**Antigravity**

```bash
npx --yes skills add zooperfun/turtleneck \
  --skill turtleneck turtleneck-ui turtleneck-deslop \
  --agent antigravity --yes
```

Add `--global` to install for all projects, or list fewer skills after `--skill`. [Skills CLI options](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

**Antigravity CLI (`agy`)** installs all three skills as a plugin:

```bash
agy plugin install https://github.com/zooperfun/turtleneck
```

### 2. Run a review

Open a new session in that project. Type `$turtleneck` in Codex or `/turtleneck` in Claude Code, or ask Antigravity to use turtleneck. Then say who's using the screen, what they're trying to do and what success looks like.

> Review this Figma frame: [paste frame link]. Can a workspace admin tell which invite role lets a contractor comment without editing?

| You share | It checks |
|---|---|
| Figma frame link | Layout, copy and designed states. Connect Figma to your agent or share a screenshot of the frame. |
| Frontend source file, such as `src/InviteForm.tsx` | Behavior visible in the code, with file and line references. |
| Screenshots | Hierarchy, copy and the states you captured. |
| Preview URL | The real flow: completing, going back, retrying after errors. |

[Input guide](skills/turtleneck/references/inputs.md)

### 3. Pick what to fix

Findings are numbered. To apply fixes in code, reply `Fix 1 and 3`. The agent can then recheck each **Done when** condition.

## Choose a skill

| Skill | Question it answers | Try asking |
|---|---|---|
| [`turtleneck`](skills/turtleneck/SKILL.md) | Can people complete the task? | “Use turtleneck on `src/InviteForm.tsx`. If an invite fails, can an admin tell how to retry?” |
| [`turtleneck-ui`](skills/turtleneck-ui/SKILL.md) | Is the layout readable and consistent across screen sizes? | “Use turtleneck-ui on these Figma frames. Check whether spacing and type are consistent on mobile and desktop.” |
| [`turtleneck-deslop`](skills/turtleneck-deslop/SKILL.md) | What feels generic or adds clutter? | “Use turtleneck-deslop on this landing page preview. Which cards and badges could we cut? Keep our brand assets.” |

Accessibility checks cover labels, contrast, target size, focus and keyboard. Use a dedicated audit for full WCAG coverage.

`turtleneck-ui` defaults to about 390px and 1280px when a rendered page is available. It labels screenshot values **estimated from pixels** and source-only reviews **layout not measured**. [What it checks](skills/turtleneck-ui/references/craft-checks.md)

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

> Use turtleneck-ui on the compose sheet. Check how the action row fits at phone and desktop widths.

| | Finding |
|---|---|
| **Fix first** | The Send button is clipped on phones. |
| **Where** | The action row in `Compose.tsx:88`, at 390px wide. |
| **Measured** | The action row has a 400px minimum width inside a 358px content area. |
| **Fix** | Remove the fixed minimum width and let the action row wrap. |
| **Done when** | Both actions are fully visible at 390px and 375px. They still fit on one row at 1280px. |

## Data handling

Turtleneck includes Markdown instructions and local browser measurement and contrast scripts. Turtleneck itself collects no telemetry. Your agent and any tools you use, such as a browser or Figma connector, handle what you share under their own policies.

## Credits

Turtleneck's checks draw on public design guidance, including Vercel Labs' web-interface-guidelines, Paul Bakaus's impeccable and Marie-Claire Dean's designer-skills. See [NOTICE.md](NOTICE.md) for sources and licences.

## License

MIT. See [LICENSE](LICENSE).
