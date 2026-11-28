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
`examples/dm2-to-dm3/` — a sanitized case study of the real cycle this kit comes from: timeline, what the weekly cadence caught, and the final numbers (17/17 claimed competencies fully evidenced — 8/8 must-have, 9/10 nice-to-have — submitted ahead of deadline).


## How to use this system (anyone)

**What you need:** a Claude account with the Linear and Google Drive connectors, and your career-track rubric (screenshots of the cards + your manager's "agreed expectations" comments).

### 1 · Install the skill (once)
Download this repository (**Code → Download ZIP**), zip the contents of the `career-plan-manager` folder (SKILL.md at the zip root) — or grab the ready-made `.skill` file from the latest **Release** — and upload it to Claude as a skill.

### 2 · Fill the intake form
Open the **Career Plan Intake** page (shared link in this repo's About section, or `intake/index.html`). Enter your cycle dates, your **weekly learning capacity (hours)** and the **Linear workspace** where your plan should live. For each competency, either give it the capture — **📷 button, Ctrl+V/⌘V paste, or drag & drop** — and Claude extracts the name, card bullets, manager comment and date (**verify the result is verbatim** against the capture), or paste the text by hand (the form cleans pasted author/date headers and warns about missing fields; an empty comment is treated as a STRENGTH). The form shows a quick capacity projection and generates your `competencies-input.yaml` plus the exact kickoff command. The screenshot extraction runs on the shared claude.ai page and asks your permission once; a downloaded local copy works in manual mode.

### 3 · Run it in Claude
Open a new Claude conversation with Linear + Drive connected and paste the command. The skill first verifies the workspace with `whoami` and **refuses to create anything in the wrong one** (Phase 0). It then builds: the rubric doc (verbatim) with the agreed-expectations comparison, the Linear project (one English ticket per competency), the Consolidated Learning Plan dated backwards from your deadline, the Drive evidence folder shared with your manager, and the weekly reminder; it lays the tickets out in the team's **two-week cycles** and closes with a **feasibility verdict** — planned learning hours vs your weekly capacity — so you know upfront whether the plan fits.

### 4 · Live by the weekly check-in
Every week the reminder reports: weeks to deadline · learning hours pending vs. plan · claims without an openable artifact · caveats accumulating. Follow Phase 3 (evidence rules) as you work, and run the Phase 4 audit before submitting.

> Reusable every cycle: next review, fill the form again with the new rubric and run it again.
