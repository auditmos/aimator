Decided 2026-10-12. Moved here on 2026-12-14 from the shared decision log, where it was `2026-10-12-auditmos-aimator-kling-and-language-versions.md`.

## Decision: `aimator` dostaje Kling 3.0 jako wybieralny drugi model wideo (nieme klipy), a wersje językowe powstają z zatwierdzonego skryptu EN, TTS ElevenLabs i Kling Lip Sync; FINAL PL to obraz po lip-syncu EN z polskim dubbingiem

Zapisane w issues auditmos/aimator #22–#47 (PRD dialogu: #36). Nic jeszcze nie jest zaimplementowane.

## Context: użytkownik opisał docelowy flow: pomysł → scenariusz → klatki → QC → Kling (animacja i angielski lip-sync) → FINAL EN → dubbing Google TTS → FINAL PL. Aimator miał wtedy jednego dostawcę wideo (Seedance przez BytePlus ModelArk, klipy jawnie nieme), samego narratora (ElevenLabs, jeden głos w `project.json`) i jeden język na odcinek. Porównanie: `plans/porownanie-flow-produkcyjny.md` w repo (lokalne, gitignored).

## Alternatives considered:
- **Wybór modelu wideo:** decyzja odcinka w `episode.json`; osobna zmienna per tor obrazu; zmienna i flaga jak dotąd, z dostawcą wynikającym z identyfikatora modelu (wybrane).
- **Dźwięk z Klinga:** natywny dźwięk od razu (aktorstwo, głos i lip-sync w jednym wywołaniu, jak w opisie); najpierw nieme klipy (wybrane).
- **Końcówka klipu z Klinga** (Kling nie ma `return_last_frame`): rysowana klatka END wysyłana jako `last_frame`; obie drogi; wycinanie ostatniej klatki przez ffmpeg przy publikacji, przed oceną (wybrane).
- **Wersja EN:** natywny dźwięk Klinga z tłumaczeniem robionym przez Klinga; TTS EN stałym głosem + endpoint Kling Lip Sync na niemym klipie (wybrane).
- **Tłumaczenie:** Kling tłumaczy sam; etap tekstowy aimatora pisze zatwierdzany skrypt EN (wybrane).
- **FINAL PL:** separacja mowy ze ścieżki Klinga; obraz + dubbing PL + muzyka i efekty z etapu 10 (wybrane).
- **Głosy postaci:** Google TTS (jak w opisie); wybieralny dostawca; ElevenLabs (wybrane).
- **Wideo dla Lip Sync** (API przyjmuje tylko `video_id` albo URL): wyłącznie klipy z Klinga; zawsze R2; `video_id` dla świeżych klipów z Klinga, a dla reszty tymczasowy podpisany URL z prywatnego R2 (wybrane).

## Reasoning:
- Zmienna i flaga zachowują istniejący kontrakt „zmienna idzie za miejscem wywołania, klucz za dostawcą". Spójność toru pilnuje montaż, który odmawia mieszanych modeli, bo kopia strumienia wymaga identycznych parametrów.
- Natywny dźwięk Klinga nie gwarantuje tego samego głosu postaci w kolejnych klipach, a tłumaczenie robione przez Klinga nie zostawia tekstu EN do zatwierdzenia przed zakupem. TTS stałym głosem plus lip-sync daje stałą obsadę i zatwierdzalny tekst, a ten sam mechanizm pozwoli kiedyś zrobić lip-sync PL.
- Klip z dźwiękiem ma jedną zmiksowaną ścieżkę, więc zdjęcie samego dialogu EN wymagałoby separacji (nowy dostawca, artefakty). Muzyka i efekty z etapu 10 są wspólne dla obu wersji.
- ElevenLabs już jest w potoku: klucz, walidator WAV, ustawienia czytania. Google byłby czwartym dostawcą bez nowej zdolności.
- Wycinanie końcówki przez ffmpeg zachowuje zasadę „bajty przyjmowane przez człowieka powstają przed oceną" i działa z każdym przyszłym modelem.
- Głos postaci leży w `characters/<c>/voices/<język>/`, nie w `project.json`, bo zmiana `project.json` cofa zgody na obrazach i klipach (ta sama logika co `narration.json`).

## Trade-offs accepted:
- Kling na początku nie daje niczego ponad Seedance poza innym wyglądem ruchu i zakresem 3–15 s. Natywny dźwięk, elementy postaci i `last_frame` zostają nieużyte.
- Etap 7 na Klingu wymaga ffmpeg, choć dotąd potrzebowały go tylko etapy 8–10.
- Aktorstwo twarzy w wersji EN pochodzi z niemego klipu; lip-sync dopasowuje tylko usta. FINAL PL ma usta EN, jak klasyczny dubbing.
- Lip Sync synchronizuje jedną twarz na zadanie, więc klip z dwiema mówiącymi postaciami to dwa zadania w łańcuchu; kwestie krótsze niż 2 s trzeba dopełniać ciszą.
- Nowa infrastruktura: osobny prywatny bucket R2 z kluczami S3 API, podpis SigV4 pisany ręcznie (bez zależności).
- Dwa tory obrazu × dwa języki = cztery filmy na odcinek.
