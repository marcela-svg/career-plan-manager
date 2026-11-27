---
name: career-plan
description: Turn a career-track rubric (Lattice or similar) into a running promotion system - Linear project, dated learning plan, Drive evidence repository and weekly reminder cadence. Use at cycle start ("set up my career plan"), for weekly check-ins, and for the pre-submission evidence audit.
---

# career-plan — operating instructions

## Inputs
- `competencies-input.yaml` (see templates/): competencies with group (must/nice), the card bullets **verbatim**, and the manager's per-competency comments **verbatim** with their dates. The intake web form generates this file plus the kickoff command.
- `targets:` block — Linear workspace, Drive root folder name, weekly reminder day.
- Cycle dates: start, submission deadline, review window.
- Tools connected: Linear, Google Drive, a scheduler for the weekly message.

## Phase 0 — Workspace guard (always, before any write)
Run Linear `whoami`. The connected workspace MUST match `targets.linear_workspace`. If it does not, STOP and ask the user to switch the Linear connector — create nothing. (Connectors point at one workspace at a time; this guard prevents building the plan in a client's workspace.)

## Phase 1 — Setup (day 1)
1. **Transcribe first, interpret later.** Store the rubric verbatim in a Linear doc before any planning. Never work from memory of the rubric.
2. **Agreed expectations layer.** For each competency, compare the manager's comment against the card. Where they differ, THE COMMENT is what was asked; card-only bullets become "additional evidence". Record the comparison in the rubric doc.
3. Create the Linear project: one ticket per competency (English only), KPIs as acceptance criteria; plus the Consolidated Learning Plan doc (every reading/course, dated backwards from the deadline with real hour estimates).
4. Create the Drive evidence folder per competency; share the root with the manager as **reader from day 1** (no last-minute access scramble).
5. Schedule the weekly reminder (templates/weekly-reminder.md).

## Phase 2 — Weekly cadence
Each week the reminder reports: weeks to deadline · learning hours pending vs plan · claims without an openable artifact · caveats accumulating. Rule of thumb that saved this kit's first cycle: **learning debt compounds — never let it slide to the final week.**

## Phase 3 — Evidence discipline (continuous)
Apply templates/evidence-rules.md to every artifact as it is produced, not retroactively: label AI authorship at creation time; record real dates; file the artifact in its competency folder the day it exists.

## Phase 4 — Audit & submission
1. Mid-cycle and pre-submission: claim-by-claim audit (KPI verbatim → evidence → openable link → label).
2. Assemble the package per docs/submission-checklist.md ("everything in the PDF": evidence embedded, certificates full-size, links as verification).
3. Submission counts only with the completed form + the confirmation email saved.

## Hard rules (never override)
- Never claim learning not taken; use the track's N-of-M rule and declare exclusions.
- Never backdate, estimate hours as real, or present agent-executed work as manual.
- Declared caveats beat silent gaps. The reviewer verifies at source.
