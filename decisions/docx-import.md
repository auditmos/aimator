Decided 2026-10-14. Moved here on 2026-12-14 from the shared decision log, where it was `2026-10-14-auditmos-aimator-docx-import.md`.

## Decision: Import of a `.docx` treatment into a staging area `imports/<id>/`, beside `projects/`

1. `aimator import add <id> --source <plik.docx>` (free) copies the docx (sha256 + origin), converts it deterministically to `material.md` (sections from Word heading styles, images in place) and `images/I01.png…` (original bytes, never re-encoded).
2. `aimator import group <id>` (one paid text call, `--dry-run` + bill, `AIMATOR_IMPORT_MODEL`) — the model **routes, never writes**: it returns only a table section/image → `series` / `style` / `character:<id>` / `episode:NN-slug` / `other`; code renders `grouped/**` verbatim in document order; a validator refuses unrouted sections, invented ids, character names absent from the text.
3. The import never creates a project. `/prepare-project` reads `imports/<id>/` (pointer in SKILL.md, details in `references/import.md`).
4. Converter: own OOXML walker, zip read through `node:zlib` `inflateRawSync`, **no new dependency**; guarded by "every `w:t` text of `document.xml` appears in `material.md`, else refuse".
5. Sections are derived from `material.md` headings on every read (`T01…`), never stored, so a hand fix in `material.md` re-derives them.
6. UI takes a **path** to the file (no upload), consistent with "UI nie przyjmuje plików"; images served by a new route via `workspace.ts`.
7. `runTextStage`'s `call.episode` narrowed to `{ runs }` so a non-episode text call can archive its run.
8. No `blocks-release` issue for this PRD (user's choice, 2026-10-14).

## Context: User had a 28.8 MB director's treatment (Word, Title/Subtitle/H1/H2, 11 PNG incl. 8 storyboard 2×2 grids) and wanted it turned into md + images grouped for a new series, without starting the project.

## Alternatives considered:
- Grouping: purely deterministic by heading keywords; model rewriting the material into project.md/source.md (rejected: rule 9 — material travels verbatim; a rewrite is a second version of the truth).
- UI: multipart upload (rejected: UI deliberately accepts no files; CLI parity).
- After import: a command that creates the project directly (rejected: stage 0 decisions are a person's, `/prepare-project` owns the interview).
- Converter: mammoth + turndown, or pandoc as a system dependency (rejected: new runtime deps / a second system tool for one command; the needed OOXML subset is small).
- Cropping storyboard grids into per-shot frames (deferred, not planned).

## Reasoning: Deterministic conversion keeps the material byte-faithful and testable offline; the model's only judgement is classification, which a validator can check completely (every section routed, nothing invented). A staging area outside `projects/` cannot lapse any approval. Own walker keeps runtime deps at two (`@t3-oss/env-core`, `zod`), and the "no text lost" check turns unsupported OOXML into a loud refusal instead of a silent loss.

## Trade-offs accepted: Own parser covers headings, paragraphs, lists, tables, images; text boxes, footnotes, EMF previews may refuse or show no thumbnail until extended. Episode numbers in `grouped/episodes/` are proposed by document order and confirmed by `/prepare-project`. Storyboard grids stay whole.

## Amendment (2026-10-14, phase 3b): images are not routed on their own
## Decision: The grouping answer routes sections only (`characters[{id,name}]`, `sections[{id,routes}]`); an image goes wherever the section it stands in goes. The grouping state file is `grouped/import.stage.json` (stage `import`, record `grouping`), lock `import.lock`, archive `runs/`. Grouped files are sections copied verbatim with only image links re-pointed.
## Context: The plan said "every section and image routed at least once", and left open whether an image may go to several characters.
## Alternatives considered: Separate image routes (rendered as appended links or kept in a manifest); attaching images to the call (text-model carries no attachments).
## Reasoning: The call is text-only, so the model never sees an image; its only evidence for an image is the section around it, which already gets routed. Separate image routes would be a guess presented as a judgement, and the open question disappears with them.
## Trade-offs accepted: A character portrait that sits in a style section lands in style.md, not in the character's file; `/prepare-project` with a person picks character photos from `images/`.

## Amendment (2026-10-14, later): a paid rules draft from the import, reversing "model writes project.md: rejected"
## Decision: `aimator project draft <project> --import <id>` (one paid text call, `AIMATOR_RULES_MODEL`, `--dry-run`/`--regenerate`/`--instruction`/`--republish` like every text stage) fills `project.md` from the import's grouping (series, style, characters, other; never episodes). The model answers one value per template field or `null`; code renders the document from the same template as `init` (template refactored into a field list; scaffold byte-identical). Code writes "Przygotowano" itself; "Zatwierdzone przez użytkownika" always stays `TODO(etap-0)`, so `check` blocks until a person writes it; `approve` unchanged. Record in `projects/<id>/rules.stage.json` (new stage name `rules`), archive `projects/<id>/runs/`, lock `rules.lock` — NOT in `prepare.stage.json`, because stage 0 verifies every output digest named there and a draft exists to be hand-edited. Writes only over the untouched scaffold or its own untouched draft; refuses over a hand edit (override: delete project.md).
## Context: User wants the whole flow import → stage 0 in the local UI with as little manual work as possible, and explicitly chose the paid draft ("b") over a UI editor alone or the skill interview.
## Alternatives considered: (a) project.md editor in the UI only; (c) keep writing project.md in an external editor with grouped files shown beside; the original choice that /prepare-project's interview owns project.md (still available).
## Reasoning: The rejection was about a model rewriting material as decisions. A draft keeps decisions human by construction: the model fills fields only (structure cannot break), null is the honest answer where the material is silent, the approval line is never filled by a model, and approval stays bound to digests. Keeping the record outside prepare.stage.json means hand edits never break stage 0.
## Trade-offs accepted: A model's paraphrase can read as settled when it is not — mitigated by provenance line + mandatory human line, not eliminated. A UI editor (planned next) is needed for the remaining TODO lines without an external editor. No validation of Style Bible language/studio names beyond the prompt.

## Amendment (2026-10-14, later still): the draft proposes every field, behind the marker
## Decision: `project draft` (prompt v2) answers every field as `{grounded, text}`; grounded → written in; a proposal → `TODO(etap-0) propozycja: …`, so it still blocks `check` until a person accepts it (removes the marker) or changes it. The model also reads the grouped episodes (only for what recurs; plot forbidden by the prompt) and the project's facts (title, aspect ratio, declared cast). UI: a "Zaproponuj odpowiedzi" button on the rules counter card runs the free dry-run and opens the paid block on "Kup".
## Context: User wanted a button that proposes a solution for every TODO "based on project knowledge"; v1 returned null where the material was silent, leaving those TODOs unanswered.
## Alternatives considered: null where silent (v1); proposals written in without a marker; one paid call per TODO line.
## Reasoning: A proposal with the marker kept gives the user an answer for every line while rule 7 still holds: an inferred answer cannot pass stage 0 unseen, each needs a person's touch. One call for all fields keeps the bill at one.
## Trade-offs accepted: Episode text in the prompt risks plot leaking into the rules (prompt forbids it; no validator). Accepting a proposal is a manual edit until the UI editor exists.
