Decided 2026-10-13. Moved here on 2026-12-14 from the shared decision log, where it was `2026-10-13-auditmos-aimator-status-excluded-state.md`.

## Decision: `status` ma szósty stan komórki, `excluded` („nie dotyczy”), wyprowadzany z zapisanych decyzji odcinka (tryb audio i `lip-sync.json`) przed odpytaniem etapu; liczy się jako zamknięty

Zaimplementowane w auditmos/aimator: `8a47c4f feat(status)`, `2ac363e feat(ui)`. Reguły: etap 9 nie dotyczy odcinka bez narratora (`music-and-effects`, `dialogue`), etap 11 odcinka bez dialogu, etap 12 każdego trybu poza `dialogue` i odcinka z `lip-sync.json` równym `none`. Brak `lip-sync.json` nadal blokuje (reguła 7).

## Context: Dodanie etapów 11 i 12 do drabiny. Dotąd etap, którego odcinek nie potrzebuje (etap 9 przy `music-and-effects`), pokazywał się jako `blocked` z powodem etapu. Z etapami 11 i 12 dotknęłoby to prawie każdego odcinka: prawdziwy odcinek `dzielna-ewa/01-burza` (sama narracja) zostałby na zawsze „wymaga pracy · 11 z 13”, a jednocześnie „Odcinek zamknięty”.

## Alternatives considered:
- **Szósty stan `excluded`** (wybrane, decyzja użytkownika).
- **`blocked` jak dotąd:** bez zmiany kontraktu, ale „gotowy” nieosiągalny dla odcinków bez dialogu albo bez drugiego języka.
- **Pominąć komórki wykluczonych etapów:** „gotowy” osiągalny, ale drabina ma zmienną liczbę etapów, a UI nie zawsze mówi o trzynastu.

## Reasoning:
- `none` i tryb audio to decyzje człowieka; pokazywanie ich jako blokady przeczy drugiej połowie reguły 7 (decyzja zapisana to odpowiedź).
- Stała liczba etapów zostaje, a powód wykluczenia jest widoczny.
- Zasady czyta `status` z decyzji, które etapy i tak czytają (`carriesNarration` w etapie 10), więc to nie jest druga kopia grafu bramek, tylko lista wierszy odcinka.

## Trade-offs accepted:
- Kontrakt pięciu stanów w `docs/pipeline.md` i w UI urósł o szósty; konsumenci `status --json` muszą znać `excluded`.
- Reguły wykluczeń są w `status.ts` jako trzecia kopia lektury trybu audio (obok bramek etapów 9/11/12). Jeśli tryby się zmienią, trzeba poprawić wszystkie trzy.
- Komórka `excluded` nie niesie obiektu etapu (`status: null`), więc kto chce raportu etapu, woła jego `check`.
