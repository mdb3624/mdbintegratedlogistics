# Decisions Log

Append-only record of meaningful decisions and why they were made. `/level-up` Phase 2 (Method interview) writes scoped automation specs here. You can also append manually whenever you decide something worth remembering.

**Format per entry:**

```
## YYYY-MM-DD — Short title

**Decision:** what was decided.

**Why:** the reasoning, constraints, and what would change your mind.

**Alternatives considered:** what else was on the table.

**Owner:** who's accountable.
```

Keep it terse. Future-you will thank present-you for capturing the *why*, not just the *what*.

---

## 2026-10-01 — Accept interview with Salma (book on agentic software development)

**Decision:** Accepted a 30-minute video call with Salma (author researching a book on how AI changes software development) for Wed 2026-10-07, 1:00 PM CT, via Google Meet. Quotes are reviewed by Mike before use, with named or anonymous chosen at that point.

**Why:** Free exposure to a book audience that matches the vibe-coding series (engineering leaders adopting AI). She picked up the builder/reviewer split from the published article. Attribution control stays with Mike, so there is little downside. Would reconsider if the quote-review promise is dropped.

**Alternatives considered:** Decline, or defer until the series is further along. Offered Oct 5 at 10 AM as another slot, not used.

**Owner:** Mike

## 2026-10-05 — Casual voice guide for /content-pipeline drafts (level-up spec)

**Decision:** Build `references/voice-casual.md` as a prompt-only voice guide (autonomy L2: AI drafts, Mike edits). The drafter loads it alongside `references/voice.md`.

**Why:**
- Constraint: series drafts come out stilted and need many edit passes (Post 3 took 7+). Published articles all felt stiff to Mike, so they are not valid voice samples.
- EAD: Automate the rules (contractions, short paragraphs, ban list). Eliminate nothing. Delegate nothing.
- Process map: trigger = drafting a series piece. Data = Mike's real sent mail (2025-2026) plus rewrites he supplies. Transformation = draft must match the guide. Decision = Mike approves every draft. Destination = `projects/<project>-marketing/<series>/`.
- KPI: bucket = less cost. Metric = edit passes per post. Baseline 7+ (Post 3). Target 2 or fewer.
- Gmail sent folder starts Dec 2017 and has nothing from 2009-2011, so no 2010 recruiter mail was available. Best samples are short logistics emails.
- Still open: no long-form technical sample. Plan is a 3-minute voice memo on the next post, transcribed.
- Separate problem logged, not solved here: first-pass factual accuracy. Candidate for a later run: fact-sheet-first drafting from the current clone.

**Alternatives considered:** Fact-sheet-first pipeline (deferred to a later run). Spec analysis (Mike's stated top pain, not chosen this week). Feeding published articles as samples (rejected, Mike finds them stilted).

**Owner:** Mike

## 2026-10-08 — Salma interview becomes the spoken technical voice sample

**Decision:** Use the transcript of the 2026-10-07 Salma interview as the long-form technical voice sample. Distilled into `references/voice-spoken.md` (Mike's lines only, approved). Raw transcript kept in `references/voice-samples/` and gitignored. `/content-pipeline` drafters now load `voice.md`, `voice-casual.md`, and `voice-spoken.md`.

**Why:**
- Closes the open gap from the 2026-10-05 voice guide decision: no long-form technical sample existed, and the published articles are not valid samples.
- It is the closest thing to Mike explaining the method in his own words, unscripted.
- Spoken is not written. The guide says to use it for logic and word choice and to cut filler.
- The transcript has a third party's words and Salma's redactions, so only the distilled file is meant to be tracked.

**Alternatives considered:** Wait for a 3-minute voice memo on the next post (still useful, not blocked on). Track the raw transcript in git (rejected for privacy).

**Open:** Verify story count, timeline, and cost claims against the repo before quoting them. Don't quote Salma. Her book content that mentions Mike comes to him for review before publishing, per her promise. Measure edit passes per post on the next series piece (baseline 7+, target 2 or fewer).

**Owner:** Mike

## 2026-10-16 — Close the three structural audit gaps

**Decision:** Add a weekly cadence skill (`weekly-content-check`), promote the three `/content-pipeline` reviewers to `.claude/agents/`, and add `templates/` (post, decision entry).

**Why:**
- Baseline audit scored 72.5/100. Cadence was the weakest C (10/25) with no recurring trigger.
- Reviewers as agents make them reusable outside the pipeline.
- Templates cut retyping the post skeleton and decision format.

**Alternatives considered:** A settings.json hook or scheduled run for true automation (not done; the weekly skill still runs only when invoked). Editing `/content-pipeline` to call the new agents (deferred, file has uncommitted edits).

**Open:** Decide whether to schedule `weekly-content-check`. Wire `/content-pipeline` Step 4 to the agents. Reference guides for Gmail, Calendar, Drive still missing.

**Owner:** Mike

## 2026-10-26 — Be named in Salma Saad's book

**Decision:** Agree to be named ("Mike Barnes, a software consultant who built a product entirely with AI agents") in Salma Saad's book on how teams decide whether AI-written software is ready to ship. Recording of the Oct 7 interview approved.

**Why:**
- My method is already public on LinkedIn, so anonymity would not hold.
- Naming me builds credibility for the roles-and-gates approach.

**Alternatives considered:** Anonymous attribution ("a software consultant who built a product entirely with AI agents").

**Open:** She sends the final wording in context before print. I approve or edit it then. Both quotes confirmed as written, with one fix: the coder runs only tests for changed code, the reviewer runs the full suite.

**Owner:** Mike

## 2026-10-27 — Build /sprint-run to move EAM stories through the SDLC

**Decision:** Build `/sprint-run`, an AI-assisted skill that plans a sprint, drafts stories through the BA role, and advances stories through the project's role gates. Lives in this repo at `.claude/skills/sprint-run/` with one adapter per project. EAM adapter first, FreightClub second.

**Why:**
- Constraint: Danny has been slow on specs, so Mike is the spec bottleneck and also hand-routes every SDLC phase, one story at a time.
- EAD: not eliminable (specs drive the build), delegation already tried. Automate.
- 60/30/10: ~60% deterministic (read story map, dependency order, Definition of Ready, gate log rows), ~30% AI (role work, gap and ambiguity review, market check), ~10% manual (Gate 1, Tier A, CHG decisions, REVIEWER fails).
- Skill lives in the AIOS repo so the EAM repo (shared with Danny) stays untouched and projects stay separate.

**Process map:**
- Trigger: `/sprint-run <project> status|plan|draft|next`.
- Data: Story_Map, Sprint_Log, backlog, gate_log.csv, role files, DoR/DoD.
- Transform: dependency order, DoR check, role work per gate.
- Decisions: hard stops at Gate 1, Tier A, CHG-###, REVIEWER fail, irreversible actions.
- Destination: story files, gate log, sprint backlog proposal. LIBRARIAN-owned files only via the LIBRARIAN step.

**Autonomy:** L2 to start (Bike Method Phase 1, one step per "go"). L3 only after a clean sprint. L4 not used: Gate 1 and Tier A are never delegated.

**KPI:** Bucket: less cost (Mike's hours). Metrics: manual handoffs per story (target: Gate 1 and Tier A only) and stories reaching DONE per sprint, both from `gate_log.csv` and Story_Map. Baseline: Sprint 01.

**Alternatives considered:** Review-only skill for gap and ambiguity analysis (folded in as a pre-Gate-1 step instead). Putting the skill in the EAM repo (rejected: shared with Danny, not reusable). Sub-agent for the whole sprint (rejected: too much autonomy for a first build).

**Open:** Prove on Sprint 01 first, then add the FreightClub adapter after checking it has a story map, sprint log and gate log in a compatible shape. Market and competitor check (Pass B) is described but not yet automated.

**Owner:** Mike

## 2026-11-06: EAM visual gate staleness (option B)

**Decision:** Fix the Visual Evidence Gate instead of re-capturing old stories. File an INF so a story's evidence goes stale only when files that story touches change, not on any `frontend/src` commit.

**Why:** US-002 added a nav item, which staled US-001's DONE evidence. Re-capturing old stories (option A) repeats for every future UI story.

**Consequence:** US-002 cannot merge with a green Visual Evidence Gate until the INF lands, or Mike accepts a one-off US-001 re-capture. INF is Tier A (harness edit), owner approves the design.

**Owner:** Mike
