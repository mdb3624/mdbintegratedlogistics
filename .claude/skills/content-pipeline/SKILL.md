---
name: content-pipeline
description: Use when drafting the next LinkedIn post, article, or teaser in an existing series, or a specific numbered post. Drafts the piece plus a 2-line teaser, runs three parallel reviewers (fact, framing, continuity), revises until they pass (max 4 loops), and saves with a review log. Trigger on "/content-pipeline", "/draft-post", "draft the next post in the series", "write post N".
---

# /content-pipeline

Drafts one piece of series content plus a 2-line teaser, verifies every claim against sources, checks it against the series thesis and earlier pieces, and loops until all checks pass. Never publishes. Output is a DRAFT for Mike's review. `/draft-post` is an alias for this skill.

## Inputs

Ask only for what is missing:
- **topic**: what this piece covers
- **post number**: target position in the series, e.g. `5`. If the user says "next", use the next unpublished roadmap slot.
- **series** (optional): series folder name. Default `vibe-coding-series` under `projects/freightclub-marketing/`. If the post number could belong to more than one series folder, ask.
- **format** (optional): `post` (short feed post), `article` (LinkedIn long-form), or `teaser`. Default to the format the roadmap implies; otherwise ask.

## Paths (repo convention, from CLAUDE.md)

- Marketing lives in `projects/<project>-marketing/<series>/`, never inside the project's code repo, never at the repo root. Example: `projects/freightclub-marketing/vibe-coding-series/`.
- Series plan and published-posts log: `projects/<project>-marketing/<series>/SERIES.md` (intent, roadmap, pieces table with status). Some series use `STRATEGY.md` or `README.md` for the plan; read those too.
- Voice: `references/voice-casual.md`, plus `references/voice.md` and `references/voice-spoken.md` (spoken: use for logic and word choice, cut filler). Short sentences, no em dashes, bullets over paragraphs.
- Code repos are nested git repos. Verify claims with `git -C projects/<project> log ...`, not the root repo.
- The nested copy can be STALE. Before fact-checking, find every clone of the project (`C:\projects\<project>`, the nested copy, any other), compare `git log -1` date and current branch, and verify against the most recent working clone. Tell every reviewer which clone to use. Local-state claims (hooks, uncommitted config) are per clone; GitHub-side claims (branch protection, CI runs) are checked with `gh api`.

## Step 1: Load or create the registry

Read `SERIES.md` and every prior piece in the series folder in full. If `SERIES.md` is missing, build it by scanning every `.md` in the folder:
- Series intent: the angle and audience (read from the earliest teaser/post and from memory `linkedin-series-angle`).
- One row per piece: file, format, title, one-line summary, claims/incidents/bullets it already used, status.
- Mark status `DRAFT` for everything, then ask Mike ONE question: which pieces are already published (and their URLs if any). Update statuses from the answer. Do not guess published status.
- Record the planned roadmap if the teaser or posts state one.

Treat only rows marked PUBLISHED as published.

## Step 2: State the thesis

Before writing, output ONE sentence summarizing the series thesis, drawn from the plan and log. It anchors the framing check. If the plan and the prior posts disagree about the thesis, say so and ask Mike which one wins.

## Step 3: Draft (sub-agent)

Spawn a drafter. Give it: topic, post number, format, thesis, the full registry, the three voice files, and every prior piece. It writes `<series>/post-<N>-<slug>.md` with:
- `STATUS: DRAFT for Mike's review. Not published.`
- Format note and publishing note (feed posts: no link in body, article link goes in the first comment; articles: no hashtags unless Mike asks).
- The piece, then a **2-line teaser** (say whether it teases this piece or the next).
- "Notes for Mike (not for publishing)": every factual claim, its source, and what to confirm.

Drafter rules:
- Must add new material. Do not restate any bullet, incident, or line from a prior post or teaser.
- Every claim needs a source: a file path, commit, PR, or URL. Do not invent numbers, dates, PRs, or test counts.
- Open with the vibe-coding failure mode or contrast, then the agile mechanism that prevents it (when the series intent says so).
- Attribute work to roles and gates, never to Mike writing specs or tests or judging outcomes (memory `feedback_ai-roles-and-gates-not-human-authored`).
- Never mention Danny Chris or EAM in FreightClub content.

## Step 4: Review (three independent agents, in parallel)

Spawn all three in one turn. Each gets the draft, the plan, the log, and the prior pieces. Each is read-only and must not see the others' output.

**FACT-CHECKER.** Extract every number, date, PR, test count, incident, and "X caused Y" claim. Each must cite a file, commit, PR, or URL, and the source must actually support it. Anything without a source is flagged UNSOURCED. Flag any attribution that mixes up which feature or story did what. Output a table: claim | source (file:line, commit, PR, or URL) | verdict (VERIFIED / WRONG / UNSOURCED).

**FRAMING-CHECKER.** Score alignment with the series thesis from 1 to 10. Flag drift toward unrelated angles (for example "one person, six AI roles", EAM, hype framing), voice breaks (em dashes, long paragraphs), and promises the series does not deliver. Output: score, then line-level reasons for every point below 8.

**CONTINUITY-CHECKER.** Compare against every earlier post and teaser. Flag repeated bullets, incidents, or phrasing. Verify correct status handling: published pieces referred to as published, drafts not presented as live, nothing promised that the roadmap does not deliver. Output PASS or REJECT with line-level reasons.

## Step 5: Revise and re-run

Pass condition: framing score >= 8, zero UNSOURCED or WRONG claims, continuity PASS.

If any reviewer fails, spawn a fresh reviser with the failing findings, then re-run all three reviewers. Maximum 4 loops. If still failing after 4, stop and report the open flags. Do not loosen the checks to force a pass.

## Step 6: Save

- Save only inside `projects/<project>-marketing/<series>/`. Never write outside it.
- Append a **Review log** section to the post file: per loop, the framing score, count of UNSOURCED/WRONG claims, continuity verdict, and what changed.
- Add the piece to the `SERIES.md` table as `DRAFT`. Verify the file was written.

## Output to Mike

Open with one line naming the audience ("Written for: ...").
1. Thesis sentence.
2. Final draft and teaser, in full.
3. Final claim-to-source table.
4. Loop count, last scores, and unresolved flags.
5. File path.
6. Ask: "Confirm when this is published and I'll update the status." Until then it stays DRAFT.

## Hard rules

- Never mark a piece PUBLISHED without Mike's explicit confirmation. Never post or send anything externally.
- Do not edit prior pieces. Report problems found in them instead.
- Cap parallel agents at 3. Verify each file was written before moving on.
- No em dashes in anything written in Mike's voice.
