Decided 2026-09-17. Moved here on 2026-12-14 from the shared decision log, where it was `2026-09-17-auditmos-aimator-artifact-layout.md`.

## Decision: artefakty `aimator` leżą poza repo, w drzewie `projects/<projekt>/{character,episodes}/`, gdzie tor modelu obrazu (`gpt-image`, `seedream`) jest **poziomem katalogu**, a stan każdego etapu to jeden `<etap>.stage.json` o wspólnym kształcie

Wdrożone 2026-09-17 w `Auditmos/aimator` jako krok 1 migracji procesu z `~/Documents/Video/lets-start`.

## Context: `lets-start` to działający, merytorycznie dopracowany proces (pomysł → scenariusz → lista ujęć → prompty → referencje → pierwsza klatka → klipy Seedance 2.5 → montaż), ale strukturalnie rozjechany: 5,4 GB, bez gita i `package.json`, ~40 plików w katalogu głównym. Tor modelu był zakodowany w prefiksach nazw (`byteplus-images/` obok `references/`, `gpt-prompts/` obok `byteplus-prompts/`), więc gdy potrzebna była izolacja, doklejono równoległe drzewo `output/production-sets/<set>/` duplikujące całą strukturę. Archiwa prób rekurencyjnie kopiowały drzewo projektu (`runs/<id>/inputs/output/.../runs/<id>/inputs/…`) — stąd te 5,4 GB. Stanem faktycznym było 144 KB `progress.md` i 84 KB `pipeline.md` narastających notatek z datami. Postać leżała globalnie w `output/hero.png`, nie w projekcie. Wymaganie użytkownika: jeden projekt może mieć assety w dwóch modelach, ale to dwa niezależne byty pod dwie różne animacje.

## Alternatives considered:
- **Prefiksy nazw plików** (stan zastany w `lets-start`) — `byteplus-*` obok kanonicznych.
- **Równoległe drzewo zestawów produkcyjnych** (`production-sets/<set>/`) — sposób, w jaki `lets-start` faktycznie rozwiązał problem izolacji.
- **Płaski projekt bez odcinków** (projekt = jeden film) — o poziom prościej.
- **Artefakty w repo**, w gitignorowanym `workspace/`.
- **Stan w jednym pliku na odcinek** zamiast jednego na etap.
- **Tor modelu jako poziom katalogu, artefakty poza repo, stan per etap** (wybrane).

## Reasoning:
- Prefiksy nazw nie skalują się na trzeci model i wymuszają duplikat każdej nazwy w każdym katalogu. `production-sets/` jest objawem, nie lekarstwem: to ta sama struktura drugi raz. Przy torze jako poziomie katalogu ścieżka wewnątrz toru jest torowo-agnostyczna (`<tor>/references/R01.png`), a izolacja jest darmowa od początku.
- Hierarchia projekt → odcinki zachowana, bo sens serii z `lets-start` jest realny: zasady wspólne i postać są współdzielone przez odcinki („48 praw władzy" to 48 odcinków). Płaski projekt wymuszałby duplikowanie zasad i bohatera.
- Etapy tekstowe (scenariusz, lista ujęć, pakiet promptów) opisują historię, nie obrazy, więc zostają wspólne dla obu torów. Rozejście zaczyna się przy pierwszym obrazie. Jedna historia, dwie animacje.
- Artefakty poza repo, bo projekt to setki MB obrazów i wideo; repo zostaje czystym narzędziem. Ścieżka z `AIMATOR_WORKSPACE`, z rozwijaniem `~/`.
- Jeden `<etap>.stage.json` na etap, z kluczem `artifacts` obejmującym zbiór wyników (R01–R10, C01–C06), zastępuje sześć niespójnych plików stanu z `lets-start`. Odtworzenie stanu produkcji to odczyt plików, nie lektura changelogu. Usunięcie katalogu etapu usuwa też twierdzenie, że jego wyniki istnieją — czego jeden plik na odcinek nie daje.
- Ścieżki zna wyłącznie `src/lib/workspace.ts`. Żaden inny moduł nie składa ścieżek, więc układ jest jednym faktem, nie konwencją.

## Trade-offs accepted:
- Ścieżki są dłuższe i bardziej zagnieżdżone niż w `lets-start`.
- Dwa tory znaczą dwa komplety postaci i referencji, więc podwójny koszt generacji, jeśli ktoś prowadzi oba do końca. To jawna cena za „dwa niezależne byty", nie efekt uboczny.
- Pakiet promptów (etap 4) jest formalnie tekstowy, ale widzi zatwierdzonego Hero, który jest per tor. Ta jedna nieszczelność granicy zostaje do rozstrzygnięcia w kroku 5 migracji; dzisiaj nie ma kodu, który by ją wymuszał.
- Katalogi torów nie powstają przy `project init` — pusty katalog jest obietnicą, której narzędzie nie dotrzymuje. Cena: układ widać w `docs/pipeline.md`, a nie w `ls` świeżego projektu.
- `docs/pipeline.md` wymaga dyscypliny: opisuje stan bieżący, jest przepisywany w miejscu i nie wolno do niego dopisywać wpisów z datami. To reguła utrzymywana przez człowieka, nie przez CI — dokładnie tam, gdzie `lets-start` przegrał.
