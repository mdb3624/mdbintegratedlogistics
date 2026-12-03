# Memory staleness review, 2026-11-01

Read-only. I couldn't run Bash or git here, so I checked the repo with Glob, Grep and Read. I did not check the unpushed commit `a6046924`. It isn't in `packed-refs`, but it could still be a loose ref, a local-only commit or gone.

| Memory | Status | What is wrong | Suggested fix |
|---|---|---|---|
| linkedin-series-angle | stale (index mismatch) | The index line says "audience engineering leaders". The file says the audience is executives, set 2026-10-15, with Posts 1-5 written for engineering leaders. The type is `feedback` but the content is part project context. | Reword the index line to "executives (Posts 1-5 targeted eng leaders)". |
| feedback_series-content-overlap | OK | The frontmatter `name` is hyphenated (`feedback-series-content-overlap`) but links elsewhere use underscores. `[[linkedin-series-angle]]` resolves. | Make the `name:` fields match the `[[links]]` (see the naming item below). |
| feedback_private-notes-not-shared-events | OK | `projects/freightclub-marketing/interviews/` exists and holds a prep file, as the memory says. The `name:` omits the `feedback_` prefix. | Normalize the name. |
| project_docs-marketing-convention | stale and conflict | Two problems. It says collaborators share the code repo "(e.g. Danny Chris on FreightClub)", which contradicts `feedback_danny-eam-only`. The caveat says `token-savings-governance-series/` is a copy and the canonical one stays in `projects/freightclub/docs/governance/linkedin-series/`. Both folders exist, but they differ in content (the marketing copy has `CONSOLIDATED-SERIES.md`, the code repo does not). The "copy" claim is partly right and the two have diverged. The rule itself is correctly deferred to CLAUDE.md. | Remove the Danny example. Say the folders have diverged, or drop the caveat once the source of truth is decided. |
| project_freightclub-canonical-clone | stale (mostly OK) | Verified: `C:\projects\freightclub` is gone, and `stash-save/0..13` (14 branches) exist in the nested repo. Not verified: commit `a6046924` as "local only". It's a point-in-time fact that will drift once pushed. Also, "check which clone is current" is moot with one clone. | Drop the `a6046924` sentence. Keep the verify-before-fact-checking rule. |
| feedback_danny-eam-only | stale (wording) | It says the root CLAUDE.md wording "marketing strategy with Danny Chris for mdbfreightclub" is misleading. The current CLAUDE.md line 3 and `context/priorities.md` say Danny is on the EAM MVP, and the marketing priority is listed without him. Marketing files mention Danny only in "left out on purpose" notes, which is correct. The rule is still good. | Delete the "CLAUDE.md wording is outdated" claim. Keep the rule. |
| feedback_eam-separate-from-freightclub | OK | Still accurate. CLAUDE.md lists EAM as a priority, as the memory notes. It overlaps `feedback_danny-eam-only` but covers broader scope. | Optional: merge it with `feedback_danny-eam-only` into one memory. |
| feedback_branding-lives-in-freightclub | OK | Branding is not duplicated under `freightclub-marketing/`. The `vibe-coding-series` PNGs there are series infographics, not branding. | None. |
| feedback_content-pipeline-facts-and-voice | stale | It says to use "references/voice.md" and not the published articles. The repo now has `voice-casual.md` and `voice-spoken.md` too. The memory doesn't name them, and I didn't check whether the casual one is the intended sample. It also says "neither holds", a state from 2026-10-05 that may have changed. The `/content-pipeline` skill has uncommitted edits in git status. | Check whether the skill now fixes this. Point to `voice-casual.md` if that is the sample. Soften "currently neither holds". |
| feedback_ai-roles-and-gates-not-human-authored | OK | Consistent with `linkedin-series-angle`. | None. |
| feedback_visual-check-before-complete | stale (partly) | Verified: `projects/eam/scripts/visual-check/` has capture, check and guard files. `projects/eam/.claude/hooks/visual-evidence-guard.sh` exists. `ci.yml` mentions visual evidence. The memory says `.claude/hooks/visual-evidence-guard.sh`, but the real path is under `projects/eam/`. The Docker MCP and CDP workaround is out of date, because global CLAUDE.md now mandates the `page-verification` Playwright skill. That duplicates global CLAUDE.md "UI Verification". | Fix the path. Cut the CDP workaround. Keep only the US-001 incident and the "not yet ported to FreightClub or the plugin" note. |

## Other issues
- **Link mismatch:** `[[...]]` links use filenames (`project_docs-marketing-convention`), but the `name:` fields use different slugs (`project-docs-marketing-convention`). Three files have prefix-less names (`freightclub-canonical-clone`, `linkedin-series-angle`, `visual-check-before-complete`). Links may not resolve.
- **Index:** all 11 files are listed and no index line lacks a file. There are no orphans.
- **Duplicates of CLAUDE.md:** none verbatim. The marketing-folder rule was already trimmed to a pointer.

## Needs your decision
1. Merge `feedback_danny-eam-only` into `feedback_eam-separate-from-freightclub`? Then fix the stale CLAUDE.md claim and the Danny example in `project_docs-marketing-convention`.
2. Which copy of the governance series is the source of truth, `projects/freightclub/docs/governance/linkedin-series/` or `freightclub-marketing/token-savings-governance-series/`? They have diverged.
3. Trim `feedback_visual-check-before-complete` to the incident and the "not ported" note, since global CLAUDE.md covers the how.
4. Update `feedback_content-pipeline-facts-and-voice` for `voice-casual.md` and `voice-spoken.md` and the `/content-pipeline` skill's current state.
5. Normalize the `name:` fields to match the filenames and links.
6. Reword the `linkedin-series-angle` index line to match the file (executives).
7. Drop the `a6046924` line from `project_freightclub-canonical-clone`.
