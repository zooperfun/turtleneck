---
name: turtleneck-deslop
description: Audit a UI for AI-slop design patterns (generic gradients, card grids, template copy, decoration with no job) - decide what has no purpose and should go, and what should be made specific to the product. Reviews and proposes cuts; it does not restyle or build pages until asked. Use for 'deslop', 'looks AI-made', 'looks generic', 'looks like every other AI app', 'make it less templated', /turtleneck-deslop. Levels are lite, full (default) and ultra.
---

# Turtleneck Deslop

Ask every detail one question, like a senior designer would: what is this for?

Slop is design by default: what a model or template produces when nobody made a decision. Swapping a purple gradient for a teal one is new slop. Every detail that stays needs a job, and the look has to come from this product, not from the average of all products.

## 1. Read the product

- Read the brand, tokens, domain, audience and tone. Use the Figma connector for Figma links.
- Existing brand assets are constraints, not slop. Keep them.
- With no context, state your assumption in one line: what it is and who uses it.
- Take the level from the request ("lite", "quick", "ultra", "deep"). Otherwise use Full.
  - **Lite:** the named screen. The five suspects that most hurt the task or the product's identity.
  - **Full (default):** every suspect on the screen.
  - **Ultra:** Full, plus neighbouring screens, to find patterns repeated across the product.

## 2. Spot the suspects

Scan with the [pattern list](references/patterns.md). Common suspects:
- Purple gradients and glow
- Glassmorphism
- Three equal icon cards
- Hero metrics nobody acts on
- Emoji icons
- Template copy ("Supercharge", "Seamless")
- Made-up stats and testimonials
- Every button styled as primary
- Hover motion on everything

A suspect is not automatically guilty.

## 3. The purpose test

Name each suspect's job: grouping, hierarchy, action, state, meaning, feedback, or a deliberate brand choice. "Looks nice", "modern" and "fills space" are not jobs. Delete it in your head. If the user loses nothing, it has no job. One job needs one carrier: if spacing already groups it, the border goes.

Verdicts:
- **Cut:** no job.
- **Merge:** several details doing one job. Keep the quietest one that works.
- **Demote:** a real job, but too loud.
- **Replace:** a simpler carrier does the job.
- **Make specific:** a real job with generic execution. Redo it from the product.
- **Keep:** has a job. Name it.

Never cut focus indicators, labels, error and state signals, contrast, or confirmations for destructive actions.

## 4. Make it specific

- Before changing anything, write a three-line direction: who it's for, three concrete adjectives, and one move taken from the product itself (its domain, material, data, audience or brand). Mark that move `Decision:`; the author picks the look.
- Every choice traces back to the direction. If you can't say why a color or font fits this product, it's still a default.
- **Swap test:** if the screen could belong to another product by changing the logo, it's still slop.
- Use real content, or mark what the user must supply. Never invent stats or testimonials.
- Stay in the design system. Distinctive means using it with intent.

## 5. Report

1. One line: what the screen is and how sloppy it is, in plain words.
2. A findings table, ordered by what most hurts the task or the product's identity:

   | # | Detail | Pattern | Job? | Verdict |
   |---|---|---|---|---|

3. One fix per row that isn't Keep, for example `#2 · .stats (l.73–77): delete. Done when: no "10x" or "99.9%" on the page.` Use exact values and the real location, reuse tokens, and mark brand calls `Decision:`.
4. The three-line direction.
5. `N details checked, X cut, Y merged, Z made specific. Nothing cut that carries state or accessibility.`, plus what you couldn't check.

Aim for 150 words at Lite, 500 at Full, 800 at Ultra, table included. Cut words before rows. Group repeats of one pattern into one row.

When a problem found on the way stops people finishing the task, name it in one line and recommend turtleneck. When it is spacing, alignment or layout, recommend turtleneck-ui.

End with:
- `Verdict: specific enough, ship.` or `Verdict: fix 1 and 3 first.`
- `Say "fix 1 and 3", "fix all" or a number to apply.` when there are findings.

Review only unless the user asked for a fix. When asked, apply the fixes in order and re-check each **Done when**.
