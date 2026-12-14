Decided 2026-10-12. Moved here on 2026-12-14 from the shared decision log, where it was `2026-10-12-auditmos-aimator-regeneration-with-instruction.md`.

## Decision: `--instruction` records the corrected version as an input inside the attempt's own run archive, and reviews exclude it from drift by path (`archivedBy(runId, path)` in `workspace.ts`, `driftableInputs` in `lib/artifact`)

## Context: Issues #24–#26 (regeneration with a note). The issue required the previous version to appear in the record's `inputs` (path + sha256) with no copy outside `previous/`. Stages 1, 3 and 4 compare a record's inputs against the stage's current inputs, so an extra `previous/` entry would have been reported as a changed input forever, and `withInputs` on approval would have erased it.

## Alternatives considered:
- A separate record field (e.g. `instruction: { note, previous }`) instead of an `inputs` entry — rejected, the issue's acceptance criteria demanded `inputs`.
- Pointing the input at the published file (e.g. `R02.png`) — rejected, the new result overwrites it, so the input would drift the moment the attempt published.
- Each stage filtering its own way — rejected, three byte-identical `changedInputs` copies plus four image reviews would drift.

## Reasoning: Anything inside `runs/<runId>/` of the record's own attempt is written once and never rewritten, so it cannot drift by construction. One predicate in the layout module (the only module allowed to know where runs live) plus one helper in `lib/artifact` covers text, image and video stages. `withInputs` carries those entries through an approval. Also promoted: `lib/instruction.ts` (the NOTE block shared by text and image prompts), and `lib/text-model` now owns writing `previous/` (stages declare `replaced()` instead of a `preserve()` callback), so a dry run can preview the exact correction prompt.

## Trade-offs accepted: The drift exemption is path-based, so a hand-placed input under a run directory would also be exempt (none exists today). Video `run.json` does not carry `instruction` (the stage record and the archived prompt do).
