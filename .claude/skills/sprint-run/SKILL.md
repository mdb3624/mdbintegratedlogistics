---
name: sprint-run
description: Use to plan a sprint, draft a new user story, or move stories through a project's role-gated SDLC (BA, ARCHITECT, HFD, CODER, REVIEWER, LIBRARIAN) without hand-routing every handoff. Trigger on "/sprint-run", "plan the sprint", "draft a story for X", "run the next story", "what's next in the sprint". Needs a project name that has an adapter in this skill's projects/ folder.
bike-method-phase: 1  # Phase 1 — Training wheels. Run manually first.
three-ms-attribution: |
  Adapted from The Three Ms of AI™ © 2026 Nate Herk.
---

# /sprint-run

Takes a project's story backlog and moves it through that project's own role gates. It does not invent a process. It reads the project's role files and standards, follows them, and stops where they say a human must decide.

## Usage

- `/sprint-run <project> status` — where every story in the sprint stands and what is blocked. Read-only.
- `/sprint-run <project> plan` — propose the next sprint's stories.
- `/sprint-run <project> draft "<idea>"` — run the BA role to draft one story.
- `/sprint-run <project> next` — advance one story by one step (Phase 1), or one story through its non-human gates (Phase 2), or the sprint (Phase 3).

If `<project>` is missing, ask. If `projects/<project>.md` does not exist in this skill folder, stop and say the adapter is missing. Do not guess paths.

## Bike Method phase (read the frontmatter)

| Phase | Behavior |
|---|---|
| **1 Training wheels** (current) | Propose the single next step and wait for "go". Do one step. Report. Stop. |
| **2 Guided** | Run one story through every non-human gate. Stop at the end of the story and show each output for review. |
| **3 Watched** | Run the sprint. Stop only at hard stops. Keep a batch summary for review. |
| **4 Hands-off** | Not used for this skill. Gate 1 and Tier A are never delegated. |

Phase advances only when the user edits `bike-method-phase` themselves. If asked to skip ahead, ask whether the lower phase was validated on a real sprint, and do not change the field on their behalf.

## Hard stops (always the human's, in every phase)

Stop, state the decision needed, and wait. Do not choose for them.

- Gate 1: approval of a story's acceptance criteria.
- Tier A ambiguity: financial, legal or compliance, or hard to reverse. Post the 2 to 3 options.
- A CHG-### escalation. Route it to LIBRARIAN's decision step and present the options.
- A REVIEWER FAIL or KICK_BACK.
- Any gate the project's role files say needs the owner.
- Irreversible or outward-facing actions: push, open or merge a PR, delete, send anything. Ask first, every time.

## Execution

### 0. Load the project

1. Read `projects/<project>.md` (the adapter). It gives paths, status order, gates, and commands.
2. Read the project's `CLAUDE.md`, the role file for the step about to run, and the Definition of Ready and Done. Reload the role file in full for each step. Do not work from memory of an earlier read.
3. Read the story map, sprint log, backlog, and gate log.
4. Confirm the project is a git repo and check `git branch -v`. If the next step writes code and the branch is `main`, create the feature branch the project requires before anything else.

### 1. status

Per story: ID, title, status, blocking dependency, next gate, who owns it. Flag stories stuck in a status, and any hard stop waiting on the user. Lead with what needs action.

### 2. plan

1. Take stories from the backlog by dependency order. Use the order in the backlog file if one exists. Otherwise derive it from story content and say you derived it.
2. Check each against the Definition of Ready. List what fails.
3. Surface undecided blockers (for example a pilot system or a channel choice) as decisions for the user, not as assumptions.
4. Size the sprint from the stated capacity. If no velocity history exists, say so and keep scope small.
5. Output a proposed sprint: committed, stretch, decisions needed. Write it to the backlog file path from the adapter only if the user says so. LIBRARIAN owns the sprint log, so do not append there. Hand that step to the LIBRARIAN role once the sprint is accepted.

### 3. draft

1. Load BUSINESS_ANALYST. Run its Capability Duplicate Check against the story map across every status. If a match exists, stop and offer to extend it or revive it through LIBRARIAN. Do not draft a duplicate.
2. Draft the story in the project's story shape, with actor, value statement, Gherkin ACs, edge cases, INVEST check, size and risk tags, and field contract table where the project uses one.
3. Classify every ambiguity as Tier A or Tier B. Tier B: choose, and log one line in the story's decision log. Tier A: hard stop.
4. Any AC that rests on an "industry best practice" claim must cite its source in the story. If it cannot be sourced, cut the claim or flag it.
5. Add the placeholder story-map row in the same change, as the BA role requires.
6. Stop at Gate 1. Present the ACs for approval.

### 4. next

Pick the first story in dependency order whose next step is not blocked. Then run its role in this order, skipping HFD when the story has no UI:

`BA Gate 1 (hard stop)` → `ARCHITECT` → `HFD` → `CODER` → `REVIEWER` → `LIBRARIAN`

For each step:
1. Load that role file in full. Run the role's Input Acceptance Gate against the story. Reject the input if it fails. Never go backward. Escalate forward to LIBRARIAN.
2. Do the role's work to the role's own standard. After ARCHITECT writes Files in Scope, confirm the project's scope parser reads at least one path from it (EAM: `.claude/hooks/story-scope-guard.sh`, tested by `scripts/scope-guard/test.sh`). Zero paths means the guard is silent, so fix the list format before moving on.
3. Run verification. Show real output, not a claim.
4. Append the gate row to the project's gate log in its documented format. REVIEWER always logs, PASS included.
5. Update the story status only where the role file allows it. Status changes to the story map and sprint log go through LIBRARIAN, in the same change as the code.

Role separation:
- **CODER** runs only the tests for the code it changed, red-green-refactor.
- **REVIEWER** runs in a separate agent session with no memory of how the code was written. It runs the full suite and returns a verdict. Minor failures go back to CODER. Major ones go to the BA as a change request, through LIBRARIAN.
- UI stories need real screenshots that were captured and looked at before moving past CODE_REVIEW. Tests and accessibility snapshots do not count.

### 5. Close out

After a story finishes, report: what shipped, gate rows written, what is now unblocked, and the next hard stop. One screen.

## Rules

1. One accountable role per step. Do not blend roles in one pass.
2. Never skip a gate because the user is in a hurry. Cite the protocol and stop.
2a. No debt carried. Do not write "known gaps" or "debt carried" lists in designs, reviews or close-outs. Debt found for a story after the story is approved (design approved, DESIGN_APPROVED or later) becomes a CHG-### change request, routed to LIBRARIAN. Before that, while the story is still in its design step, close the gap inside the story or name the existing story that owns it. Anything else goes to the user as a decision or a new story.
3. Never edit files the project marks protected, except through the owning role's own step.
4. Never claim a PR merged, a test passed, or a status changed without checking it.
5. Do not touch another project's files. Each project's rules stay its own.
6. Chat output is terse. File writes the protocol requires still happen every time.
7. Windows: use the project's documented commands. Check for locked JARs and stale Java processes before Maven runs. Stop test containers before `mvn clean`.

## Output of every run

- What step ran, on which story, under which role.
- The gate row written, or the hard stop reached.
- What the user needs to decide, if anything.

---

> *The Three Ms of AI™ is a trademark of Nate Herk. © 2026 Nate Herk. All rights reserved.*
