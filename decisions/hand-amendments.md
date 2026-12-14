Decided 2026-10-13. Moved here on 2026-12-14 from the shared decision log, where it was `2026-10-13-auditmos-aimator-hand-amendments.md`.

## Decision: A hand-edited text output is a lapsed consent, declared per output path by the stage through a predicate on `verifyOutputs` (`amendable: (path) => boolean`), accepted by `approve` via `withAmendments`, which rebinds `outputs[].sha256` and appends `amendments: [{path, from, to, at, reviewer}]`

## Context: Issues #27/#28 (aimator). Correcting `screenplay.md` or `shot-list.md` by hand was impossible: any digest mismatch was the blocking error "zmieniony poza narzędziem", and `approve` refuses over blocking errors. The issue fixed the semantics (lapse not error, `amendments` record, `producer` unchanged, cascade through existing `inputsChanged`); the open choice was how a stage declares what is amendable.

## Alternatives considered:
- Declaring amendable outputs by artifact key — rejected: stage 4's record holds the manifest and `prompts/**` under one key, and only the prompt files are meant to be amendable (#28).
- A flag on each recorded output in the stage file — rejected: it would make a policy into stored state, and every existing record would need migrating.
- A stage-specific copy of the digest loop — rejected: the honesty gate must stay one function, or images could silently start accepting edits.

## Reasoning: A predicate over the workspace-relative path is the narrowest addition to the one honesty gate: default `() => false` keeps every image, clip and recording exactly as before, and each text stage names its own files at the call site. `verifyOutputs` now returns the amended outputs with their current digest, so `check` validates the bytes as they stand and `approve` accepts them without hashing twice.

#28 extended it to `prompts/**` (not the manifest), `narration.md` and `sound-design.md`. Stages 9 and 10 keep their own digest check rather than `verifyOutputs`, so they compute the amended output inline. `prompt-package generate --republish` refuses while any prompt has an accepted or pending correction. Stage 10 stems now record the cue sheet's digest as an input (as stage 9 lines record the script), because otherwise neither a corrected nor a regenerated sheet lapsed the stems bought from it.

## Trade-offs accepted: A corrected file that fails the validator is listed both in `amended` and as a validator error (the "approve it" sentence appears beside a refusal), consistent with how `inputsChanged` lapses are already reported. The schema gained `amendments` with a default of `[]`, so every stage file written from now on carries the field.
