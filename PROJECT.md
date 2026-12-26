# FiveNightsOnZSI

Autorska gra horror inspirowana FNaF („Five Nights at ZSI's”) pisana w C++ z użyciem biblioteki raylib.

---

## Stan projektu

- **Status:** Wstrzymany / Bardzo wczesny prototyp (`v0.0.0`)
- **Ostatnia aktywność:** `2026-07-06`
- **Git:** Tak — `9` commitów, **1 niecommitowany plik** (`origin`: `https://github.com/MaruDE100S/FiveNightsOnZSI.git`)
- **Ostatni commit:** `3d13fc2` — *returning after long offline*

---

## Stack technologiczny

- **Język:** C++
- **Biblioteka:** raylib (grafika, okno, audio)
- **Zasoby:** własna czcionka (`assets/fonts/mainFont.ttf`) i muzyka menu (`assets/audio/music/MainMenu_FNAZ.mp3`)

---

## Struktura

```text
FiveNightsOnZSI/
├── FNAZ.cpp          # Cała aktualna logika gry (menu + efekt szumu)
└── assets/
    ├── audio/music/
    └── fonts/
```

---

## Co działa

- Okno 1280×720, 60 FPS, przełączanie pełnego ekranu (`F11`)
- Ekran menu głównego z tytułem, napisami końcowymi, muzyką i proceduralnym efektem szumu/glitchów
- Maszyna stanów (`GameState::MENU`), reszta stanów (`GAMEPLAY`, `PAUSE`, `GAME_OVER`) na razie zakomentowana

---

## Uwagi / następne kroki

- Przejrzeć **1 zmieniony plik** (`git status`) i ewentualnie zacommitować jako snapshot przed dłuższą przerwą.
- Jeśli wracasz do projektu: odkomentować `GameState::GAMEPLAY`, rozdzielić kod z jednego `FNAZ.cpp` na moduły i dodać `Makefile`/CMake do łatwego budowania.
- Nie ma potrzeby usuwać repo z GitHuba — **zostaw je tam** (możesz w opisie repo dopisać `[ON HOLD]`).
