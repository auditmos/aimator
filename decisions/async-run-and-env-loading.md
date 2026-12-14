Decided 2026-09-17. Moved here on 2026-12-14 from the shared decision log, where it was `2026-09-17-auditmos-aimator-async-run-and-env-loading.md`.

## Decision: `run(argv)` w `aimator` staje się `Promise<Result<string>>`, IO siedzi w modułach `lib/`, a `src/lib/env.ts` wczytuje `.env.local` **przed** `.env`

Wdrożone 2026-09-17 w `Auditmos/aimator` razem z etapem 0 pipeline'u animacji.

## Context

Szablon `ts-template` miał `run(argv): Result<string>` — czysto, bez IO, i `AGENTS.md` opisywał to jako kontrakt. Etap 0 zapisuje pliki, a etapy 1–8 będą wołać HTTP (OpenAI, BytePlus ModelArk), więc sygnatura musiała się zmienić.

Osobno: audyt pokazał, że **`.env` nie był w tym repo wczytywany w ogóle** — brak `dotenv`, brak `--env-file`, brak `process.loadEnvFile`. Wpis `AIMATOR_WORKSPACE` w commitowanym `.env` byłby martwą konfiguracją.

## Alternatives considered:
- **Synchroniczne `node:fs`** — utrzymałoby `Result<string>`.
- **Wstrzykiwanie portu FS** (`run(argv, {readFile, writeFile})`).
- **Czyste `run` zwracające opis efektów**, wykonywanych w `bin.ts`.
- **`Promise<Result<string>>`** (wybrane).
- Dla env: `dotenv` jako zależność, albo `--env-file` w skryptach `package.json`, albo `process.loadEnvFile` w `env.ts` (wybrane).

## Reasoning:
- Sync-fs działa dla etapu 0, ale krok 2 złamałby sygnaturę przy pierwszym wywołaniu modelu. Lepiej zapłacić raz, teraz, gdy zmiana w `bin.ts` to jedno słowo (`await`).
- Port FS wpycha troskę o IO do sygnatury CLI — dokładnie odwrotnie niż mówi tabela granic w `AGENTS.md`, gdzie `cli.ts` ma ukrywać parsowanie i dispatch. Wymusza też atrapę FS wiernie odwzorowującą `mkdir -p`, EEXIST i bajtowe odczyty, czyli więcej implementacji niż to, co udaje — a bajtowa wierność jest tu właśnie tym, co trzeba udowodnić.
- Czyste `run` zwracające efekty przegrywa, bo decyzje etapu 0 **zależą od odczytów** (czy projekt istnieje, czy numer odcinka wolny, czy hash źródła się zgadza). Wymusiłoby albo protokół wielorundowy, albo przeniesienie rozgałęzień do `bin.ts` — czyli utuczenie jedynego pliku, który celowo zostaje nietestowaną nakładką.
- Niezmiennik, który faktycznie chroni `AGENTS.md`, to „żadnego `process`, strumienia ani kodu wyjścia w `run`", a nie „żadnego `await`". Po zmianie `run` nadal testuje się wywołaniem funkcji, nie uruchomieniem procesu. Wpis w `AGENTS.md` został przepisany, żeby mówił to wprost.
- Testy nie zależą od `AIMATOR_WORKSPACE` z powłoki: doszła globalna flaga `--workspace`, a każdy test dostaje własny `mkdtemp`. To jednocześnie realna funkcja (kilka katalogów roboczych na maszynie) i dźwignia testowalności — `createEnv` czyta `process.env` w chwili importu, więc `vi.stubEnv` i tak nic by nie dało.
- Dla env wybrano `process.loadEnvFile` zamiast `dotenv`, bo repo ma dwie zależności produkcyjne i nie ma powodu dokładać trzeciej do czegoś, co Node ma natywnie.

## Kolejność wczytywania — zmierzona, nie założona

`process.loadEnvFile` **nie nadpisuje** klucza już ustawionego w `process.env`. Sprawdzone empirycznie na Node 24: po ustawieniu `FOO` w procesie kolejne `loadEnvFile` go nie ruszyło, a przy dwóch plikach wygrał ten wczytany **pierwszy**.

Wniosek jest kontrintuicyjny: żeby `.env.local` nadpisywał `.env` — czyli żeby zachodziła kolejność udokumentowana w skillu `environment-variables` — `.env.local` trzeba wczytać **jako pierwszy**. Efektywne pierwszeństwo to powłoka > `.env.local` > `.env`. Zapisane w `AGENTS.md` z komentarzem „nie naprawiaj tej kolejności", bo wygląda na odwróconą.

`AIMATOR_WORKSPACE` jest w schemacie **opcjonalny**. Wymagany rzucałby wyjątek w `createEnv`, czyli w chwili importu, zanim `run` zdąży cokolwiek wyjaśnić. Brak katalogu roboczego to stan odwracalny i podlegający działaniu użytkownika, więc należy do `Result`, nie do stack trace'u.

## Trade-offs accepted:
- `run` jest „pokolorowane" async na zawsze; każdy test CLI musi `await`.
- `Promise<Result<T>>` zamiast `Result<Promise<T>>` znaczy, że nieoczekiwane błędy FS nadal lecą jako wyjątki — świadomie, zgodnie z regułą `AGENTS.md` o propagowaniu nieoczekiwanych błędów.
- Wczytywanie `.env` w `env.ts` odpala się przy każdym imporcie modułu, także w testach. Nieszkodliwe, bo testy zawsze podają `--workspace`, ale to efekt uboczny w module, który poza tym jest deklaratywny.
- Zapis nie jest atomowy: awaria w połowie `init` zostawia częściowy projekt. Łagodzone kolejnością operacji (`project.json` jako ostatni, więc jego obecność jest znacznikiem istnienia projektu). Pełne temp-file + rename odłożone.
