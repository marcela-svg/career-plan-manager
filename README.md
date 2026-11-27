# career-plan-manager

A reusable kit that turns a career-track rubric (e.g., a Lattice growth plan) into a **running system**: a Linear project, a dated learning plan, an organized evidence repository in Drive, and a weekly reminder cadence — so the promotion case builds itself during the cycle instead of in a final sprint.

Built by **Marcela Rodríguez Álvarez** (Delivery Manager, Cloudnonic), distilled from her own DM II → III cycle (Sep–Nov 2026). Designed to be reapplied every promotion cycle (~6 months) by any candidate.

> **Authorship**: designed and directed by Marcela; files drafted with AI assistance under her direction and personally reviewed. The process it encodes was executed and verified in a real promotion cycle first.

## The problem it solves
A promotion case fails in predictable ways: the rubric is read from memory instead of verbatim; the manager's *agreed expectations* are discovered too late; evidence exists but is scattered and not openable; learning is left for the last week; the package overstates. This kit bakes the countermeasures in from day 1.

## What it generates from one input
Feed it `templates/competencies-input.yaml` (the rubric transcribed verbatim, including the manager's comments) and the skill produces:

1. **Linear project** — one ticket per competency (English), KPIs as acceptance criteria, plus two canonical documents: the *rubric verbatim* doc and the *Consolidated Learning Plan*. See `templates/linear-project.md`.
2. **Learning plan** — every reading/course dated **backwards from the deadline**, with hours and anchors. See `templates/learning-plan.md`.
3. **Drive evidence repository** — one folder per competency, shared with the manager as reader from day 1. See `templates/drive-structure.md`.
4. **Weekly reminder** — a scheduled message: weeks left · learning hours pending · claims still missing an openable artifact. See `templates/weekly-reminder.md`.

## The rules that make the case defensible
`templates/evidence-rules.md` — non-negotiables learned the hard way: KPI quoted verbatim + openable artifact + one line of context; the manager's comments **are** the asked expectations; AI-authorship labels per artifact; real dates always; declared caveats instead of inflation; never claim learning not taken (the N-of-M rule); "everything in the PDF".

## Quick start
1. Copy `templates/competencies-input.yaml`, fill it from your rubric screenshots (verbatim — including the manager's comments per competency).
2. Run the `/career-plan` skill (SKILL.md) with that file: it creates the Linear project, the learning plan and the Drive structure, and schedules the weekly reminder.
3. Work the cycle; the reminder tells you what is drifting.
4. At mid-cycle and pre-submission, run the skill's audit mode: every claim → openable artifact check.

## Example
`examples/dm2-to-dm3/` — a sanitized case study of the real cycle this kit comes from: timeline, what the weekly cadence caught, and the final numbers (16/16 claimed competencies fully evidenced, submitted ahead of deadline).
