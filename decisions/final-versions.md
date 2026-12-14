Decided 2026-10-13. Moved here on 2026-12-14 from the shared decision log, where it was `2026-10-13-auditmos-aimator-final-versions.md`.

## Decision: FINAL EN i FINAL PL etapu 12 (`versions final`, issue #47) leżą na jednym obrazie `versions/episode.mp4`, którego zgodność parametrów (kadr, kodek, tempo klatek) czyta się z boksów MP4, a nie z `producer.model`; tryb `dialogue-and-narration` zostaje odrzucony w całości, a `reject` nie obejmuje filmów

## Context: implementacja #47 (PRD #36). Issue kazało odmawiać „niezgodnych parametrów klipów (jak #23)", a #23 sprawdza w etapie 8 jeden `producer.model` na tor. Ten sam akapit issue mówi, że FINAL PL niesie też narrację w `dialogue-and-narration`, choć bramka etapu 12 z #46 odrzuca cały ten tryb.

## Alternatives considered:
- **Precondition kopii strumienia:** `producer.model` jak w #23; same wymiary kadru (już czytane); kadr + tempo klatek + kodek z boksów `tkhd`/`mdhd`/`stsd`/`stts` (wybrane; użytkownik wybrał kadr i tempo, kodek doszedł przy implementacji).
- **Narracja w FINAL PL:** rozszczepić bramkę etapu 12, żeby `--language pl` przechodził w `dialogue-and-narration` na obrazie bez lip-syncu; zostawić odmowę z #46 (wybrane przez użytkownika).
- **Obraz wspólny:** jeden obraz per język; jeden obraz bez własnej zgody, składany ponownie tylko przy zmianie klipów (wybrane).
- **Checklista filmu:** osobny słownik i parser; jeden słownik `CHECKS` (suma) z dwiema jawnymi listami `FRAME_CHECKS` i `FILM_CHECKS`, a `--checks` walidowane listą zależną od `--stage` (wybrane).
- **`reject` filmów:** obsłużyć `en`/`pl` z poprawką `versions final --regenerate`; zawęzić `reject --stage versions` do kluczy klipów (wybrane, odrzucanie filmów to osobna praca).

## Reasoning:
- Klip po lip-syncu ma z definicji inny model niż klip z etapu 7, więc porównanie modeli odmawiałoby każdej wersji albo niczego nie mówiło. Prawdziwe klipy Seedance to hevc, 24/1, 1920x1080; czytnik zweryfikowany na 6 plikach z workspace'u względem ffprobe i na avc1 29.97 z ffmpeg. Różny kodek albo tempo przy `-c copy` daje zepsuty film bez błędu ffmpeg.
- Bez wersji EN w `dialogue-and-narration` nie ma lip-syncu ani obrazu wersji; „FINAL PL" byłby kopią `mixed.mp4` z etapu 10.
- Film zapisuje jako wejścia obraz i każdy jego klip, więc ponowny lip-sync klipu cofa oba filmy od razu, zanim ktoś złoży nowy obraz.

## Trade-offs accepted:
- `VideoVerdict` ma dwa nowe pola (`codec`, `frameRate`, null bez tablic próbek); plik bez `stts` (np. fragmentowany MP4) da „tempo nieznane" i odmowę przy mieszaniu z czytelnymi klipami.
- Narracja w drugim języku i polski film z narracją w etapie 12 nie istnieją.
- Filmu nie da się dziś odrzucić przez `reject`; zostaje bez zgody.

## Update 2026-10-13: `reject --stage versions` przyjmuje już film (klucz = kod języka, `--artifact en`), poprawka `versions final … --language <kod> --regenerate`; w jednym wywołaniu klipy i filmy dostają osobne poprawki. Ostatni trade-off powyżej („filmu nie da się odrzucić”) nie obowiązuje. Wspólny obraz (`episode`), twarze i kroki pośrednie nadal są odmawiane.

## Update 2026-10-14: `reject --fail` waliduje kryteria per artefakt, nie per etap: `failedOf` parsuje sumę `CHECKS`, a `reject` pyta każdy klucz o jego checklistę (klatka: `FRAME_CHECKS`, film: `finals[].checks` z `checkVersions`, czyli ta sama derywacja co przy `approve`, bez drugiej kopii reguły „który film jest w języku ust”). Odrzucony klip wersji ma uwagę w `note` i `nextStep` `lip-sync … --regenerate`, a `versions lip-sync` bez `--regenerate` na odrzuconym klipie wskazuje to samo, jak przy filmie.
