---
name: career-plan
description: Turn a career-track rubric (Lattice or similar) into a running promotion system - Linear project, dated learning plan, Drive evidence repository and weekly reminder cadence. Use at cycle start ("set up my career plan"), for weekly check-ins, and for the pre-submission evidence audit.
---

# career-plan — operating instructions

## Inputs
- `competencies-input.yaml` (see templates/): competencies with group (must/nice), the card bullets **verbatim**, and the manager's per-competency comments **verbatim** with their dates. The intake web form generates this file plus the kickoff command — including from **screenshots**: upload, paste or drop each competency's capture and the form extracts name, bullets, comment and date with Claude vision (always verify the extraction is verbatim against the capture before generating). Screenshots can also be attached directly in the kickoff conversation; transcription is then Phase 1 step 1.
- `targets:` block — Linear workspace, Drive root folder name, weekly reminder day, and `weekly_capacity_hours`: the real hours per week the candidate will dedicate to learning.
- Cycle dates: start, submission deadline, review window.
- Tools connected: Linear, Google Drive, a scheduler for the weekly message.

## Phase 0 — Workspace guard (always, before any write)
Run Linear `whoami`. The connected workspace MUST match `targets.linear_workspace`. If it does not, STOP and ask the user to switch the Linear connector — create nothing. (Connectors point at one workspace at a time; this guard prevents building the plan in a client's workspace.)

## Phase 1 — Setup (day 1)
1. **Transcribe first, interpret later.** Store the rubric verbatim in a Linear doc before any planning. Never work from memory of the rubric.
2. **Agreed expectations layer.** For each competency, compare the manager's comment against the card. Where they differ, THE COMMENT is what was asked; card-only bullets become "additional evidence". Record the comparison in the rubric doc. **Classify first, always:** a card-only bullet is "additional evidence" even when the agreed comment covers it in practice — note the overlap separately; never promote it to "met" by interpretation.
3. Create the Linear project: one ticket per competency (English only), KPIs as acceptance criteria; plus the Consolidated Learning Plan doc (every reading/course, dated backwards from the deadline with real hour estimates).
4. **Lay the work out in the team's two-week cycles:** assign each competency ticket and each learning task to the existing team cycle that matches its planned dates. If the team has no cycles enabled, say so and use due dates instead — never change team cycle settings without asking.
5. Create the Drive evidence folder per competency; share the root with the manager as **reader from day 1** (no last-minute access scramble).
6. Schedule the weekly reminder (templates/weekly-reminder.md).
7. **Close Phase 1 with a feasibility verdict:** total planned learning hours vs (weeks to the deadline × `weekly_capacity_hours` — ask for it if missing). State plainly whether the plan **fits or not**; if it does not, by how many hours, with the options: more weekly hours, earlier starts, or trimming under the track's N-of-M rule.

## Phase 2 — Weekly cadence
Each week the reminder reports: weeks to deadline · learning hours pending vs plan · claims without an openable artifact · caveats accumulating — with a red flag whenever pending hours exceed remaining weeks × `weekly_capacity_hours`. Rule of thumb that saved this kit's first cycle: **learning debt compounds — never let it slide to the final week.**

## Phase 3 — Evidence discipline (continuous)
Apply templates/evidence-rules.md to every artifact as it is produced, not retroactively: label AI authorship at creation time; record real dates; file the artifact in its competency folder the day it exists.

## Phase 4 — Audit & submission
1. Mid-cycle and pre-submission: claim-by-claim audit (KPI verbatim → evidence → openable link → label). Quotes labeled "verbatim" must be character-exact; omissions declared with "(…)".
2. **Evaluator simulation**: run templates/evaluator-simulation.md with a second AI that did not build the package; close every BLOCKER before submitting.
3. **Link-access audit**: inventory every unique link destination; verify the reviewer's access per system (Drive permissions, board roles, workspace membership) and classify confirmed / inferred / not verifiable. Never assume inherited access.
4. **Counter cascade**: whenever a competency changes state, sweep every surface that prints counters (cover, overview, map, self-assessment, gallery, closing, TOC) and search the package for the stale value.
5. Assemble the package per docs/submission-checklist.md ("everything in the PDF": evidence embedded, certificates full-size, links as verification).
6. Submission counts only with the completed form + the confirmation email saved.

## Hard rules (never override)
- Never claim learning not taken; use the track's N-of-M rule and declare exclusions.
- Never backdate, estimate hours as real, or present agent-executed work as manual.
- Declared caveats beat silent gaps. The reviewer verifies at source.
