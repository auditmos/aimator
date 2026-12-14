Decided 2026-10-13. Moved here on 2026-12-14 from the shared decision log, where it was `2026-10-13-auditmos-aimator-running-list-in-two-skills.md`.

## Decision: The running list of recurring elements lives in two shorter versions, one per skill: `develop-series/references/elementy.md` keeps the interview (how to surface and describe each entry), and `prepare-project` keeps only what must be closed before `project.md` is written. `prepare-project/SKILL.md` limit: ≤ ~120 lines, test-enforced like develop-series' 100.

## Context: Issue #48 (aimator), the follow-up to #4. After #4 split `develop-series` into a skeleton plus `references/elementy.md`, `prepare-project/SKILL.md` (231 lines) still carries a full paraphrase of the same list (lines 68–95). Both skills need it, and `prepare-project` should not reach into another skill's `references/` (the same argument that kept the style fingerprint in `docs/styl.md` in #4).

## Alternatives considered:
- Move the list under `docs/` and point both skills at it — rejected: `docs/` is Polish reader-facing prose that README must reach (`docs.test.ts`), while the list is an English instruction to the agent.
- A shared non-skill directory beside the skills (e.g. `.claude/skills/references/`) — rejected: unverified how the skill loader treats a directory that is not a skill.
- `prepare-project` linking into `develop-series/references/elementy.md` — rejected: one skill depending on another's internals.

## Reasoning: The two skills do different jobs with the list: one interviews, the other checks before writing. Splitting by purpose (how to ask vs what must be closed) makes the two versions different instructions rather than two copies of one, which keeps the drift surface small without inventing a new location.

## Trade-offs accepted: Two texts about the same concept can still drift; the `prepare-project` version must stay a checklist and never regrow the interview guidance. The ~120 limit is a judgement (it carries CLI save commands develop-series has not), not a measurement.
