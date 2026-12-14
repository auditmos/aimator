Decided 2026-10-13. Moved here on 2026-12-14 from the shared decision log, where it was `2026-10-13-auditmos-aimator-lip-sync-chain-face.md`.

## Decision: w łańcuchu lip-syncu (klip z dwiema mówiącymi postaciami) kolejne zadanie bierze twarz o tej samej `face_id`, którą człowiek przypisał w `binding.json`, z nowej sesji otwartej rozpoznaniem na wyniku poprzedniego zadania; brak tej `face_id` w nowej sesji to odmowa

Zaimplementowane w auditmos/aimator #46 (commit d4efbe1, `src/lib/versions/generate.ts`, `buyJob`/`reopen`). Rozwija decyzję `decisions/kling-and-language-versions.md`.

## Context: Kling Lip Sync porusza jedną twarz na zadanie, a zadanie adresuje się wyłącznie `session_id`, otwartym przez `identify-face` na jednym wideo. Drugie zadanie musi więc iść na wyniku pierwszego: nowe, płatne `identify-face` po `video_id` tego wyniku daje nową sesję z własnymi `face_id`. Przypisanie twarz → postać (`binding.json`) człowiek robi raz, na twarzach z przyjętego klipu.

## Alternatives considered:
- **Ta sama `face_id`** z `binding.json` w nowej sesji; brak to odmowa (wybrane).
- **Dopasowanie po przedziale czasu:** twarz z nowej sesji, której przedział najbardziej pokrywa przypisaną; remis rozstrzyga `face_id`.
- **Człowiek przypisuje ponownie** po każdym zadaniu pośrednim (`versions faces` i `bind` na wyniku).

## Reasoning:
- Wynik lip-syncu to ten sam obraz z innymi ustami, więc rozpoznanie tego samego materiału powinno numerować twarze tak samo; to najprostsze i nie wymaga drugiej rundy ręcznej.
- Dopasowanie po przedziale to wniosek, który ociera się o regułę 7, a przy dwóch twarzach widocznych przez cały klip i tak rozstrzyga `face_id`.
- Ponowne przypisanie jest najwierniejsze regule 7, ale duet wymagałby dwóch ręcznych rund i dodatkowych plików per krok.
- Okno dźwięku względem przedziału nowej twarzy i tak sprawdza `runLipSync` przed wysyłką (co najmniej 2 s wspólne), więc błędna twarz z innym przedziałem nie przejdzie po cichu.

## Trade-offs accepted:
- Założenie, że Kling numeruje twarze tego samego obrazu stabilnie, nie jest zweryfikowane na prawdziwym API; sprawdzi je HITL z #46. Jeśli nie wytrzyma, odmowa nazywa twarz, a fallbackiem jest dopasowanie po przedziale albo ponowne przypisanie.
- Każda kolejna postać w klipie to dodatkowe płatne rozpoznanie (rachunek podaje rozpoznania i zadania osobno). Przerwa między tym rozpoznaniem a POST zadania oznacza przy ponowieniu drugie rozpoznanie, bo sesja kroku pośredniego nie jest zapisywana.
