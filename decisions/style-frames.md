Decided 2026-10-13. Moved here on 2026-12-14 from the shared decision log, where it was `2026-10-13-auditmos-aimator-style-frames.md`.

## Decision: Style frames (issues #29, #30) — how they are accepted, gated and told to the model

1. A **supplied** style frame has no review of its own: it is a stage-0 output (record `style` in the project's `prepare.stage.json`), accepted exactly when stage 0 of the project is approved. Adding one after approval lapses stage 0, like `character add`.
2. A **generated** style frame is a per-track artifact (`style/<track>/Snn.png`, `style.stage.json`) of a new module `lib/style`, approved one image at a time (`approve --stage style --artifact Snn`); `check --stage style` was added beside it for parity with every other stage.
3. Missing decision, and any style frame that cannot be carried (absent, unaccepted), go into the send plan's **`problems`**, not only into the frame's `note`: every frame on the track carries them, so they stop the whole stage, and `status` reads `problems`.
4. The media composer went to **PROMPT_VERSION 2** with a `STYLE FRAMES` paragraph, because its `REFERENCE INPUTS` block forbids transferring texture/shading/lighting from any attachment — the exact thing a style frame is for.

## Context: Implementing #29/#30 in aimator; the issues fixed where the decision lives (`style.json`) and the attach order, but not how a brought image is accepted, where the refusal surfaces, or the contradiction in the composer's text.

## Alternatives considered:
- (1) Separate review per supplied image, or treating supplied images as always accepted.
- (3) Blocker only in each artifact's `note` (what the issue's AC literally asked).
- (4) Keep composer v1 and rely on the per-slot role line alone.

## Reasoning: (1) An attachment nobody accepted is never sent, and stage 0's approval is already the acceptance of everything stage 0 ingests — a second review would duplicate it, "always accepted" would violate it. (3) The repo invariant says a refusal that stops the whole stage belongs in `problems`; the issue itself assumed `status` would show it. (4) A prompt that forbids what it attached the image for contradicts itself; the wrapper's version must say the text changed.

## Trade-offs accepted: Any `project style` write lapses stage 0 approval (one extra `approve <id>`), also for `--none`. Composer v2 is recorded on every new frame even without style frames. An unaccepted style frame blocks clips too (via the plan gate), although clips themselves carry no style frame.
