# Heuristic lens

Use this checklist when the user asks for a heuristic evaluation, expert review or usability audit, or when a Full or Ultra review needs to check a scope systematically. A heuristic evaluation is an expert inspection, not user evidence. Findings still follow the review's report format and severity.

## Scope and passes

- List 2 to 5 core tasks and go through each heuristic task by task, so nothing is skipped and two versions can be compared.
- Make two passes and say so in the report. One evaluator finds only part of the problems.
  1. **First-time user:** no prior knowledge, reads every label literally, does not know the jargon.
  2. **Returning expert:** knows the product, wants speed, repeats the task daily.
- Note where you hesitate, guess or would give up.

## The ten heuristics

1. **Visibility of system status:** no feedback after an action, missing loading or progress, unclear what is selected or saved, no sign of where you are in a flow.
2. **Match with the real world:** internal jargon, system codes, unfamiliar icons, order that follows the database instead of the user's task.
3. **User control and freedom:** no undo, no cancel or back, trapped in a modal or wizard, unsaved input lost on exit.
4. **Consistency and standards:** the same thing named or styled two ways, platform conventions broken, off-system components when a design system exists (name the existing one).
5. **Error prevention:** destructive actions without confirmation or undo, free text where a picker would prevent mistakes, constraints revealed only after submit.
6. **Recognition rather than recall:** users must remember information from a previous screen, hidden options, icon-only actions, empty fields without examples.
7. **Flexibility and efficiency:** no shortcuts, bulk actions, defaults or saved choices for frequent users; experts forced through beginner steps.
8. **Aesthetic and minimalist design:** content or decoration that competes with the main task, wrong emphasis, several equal primary actions. Visual AI slop belongs to turtleneck-deslop.
9. **Help users recover from errors:** vague errors, codes, errors far from the field, no way forward, input cleared after an error.
10. **Help and documentation:** no help where the task is hard, help that sends the user away from the task, onboarding that can't be found again.

Accessibility issues found on the way: note them briefly. The review's Access and Contrast checks cover the basics.

## Reporting with this lens

- Every finding needs a concrete case: "a first-time user who does X sees Y and then Z". No case, no finding.
- Tag each finding with its main heuristic, plus others it breaks: `H5 Error prevention (also H3)`. List it once.
- Nielsen severity maps to review severity: 4 Catastrophe = Blocker, 3 Major = Major, 2 Minor and 1 Cosmetic = Minor.
- Only when the user asked for a heuristic evaluation or audit, add a coverage table after the findings so nothing looks skipped. In a normal review, leave it out:

| Heuristic | Findings | Worst severity |
|---|---|---|
| H1 Visibility of system status | 2 | Major |
| H2 Match with the real world | 0 | none found |

- Put findings that need real users to confirm under **Not checked** with the smallest test that would settle them.
