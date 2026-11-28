# 🐦 FretBird

**Learn the fretboard. One note at a time.**

FretBird is a gamified web app that helps guitarists memorize every note on the fretboard. It uses short visual lessons, quizzes, spaced repetition and game mechanics (XP, levels, streaks, achievements, boss challenges). No guitar, microphone or audio is needed: everything runs on an interactive on-screen fretboard.

It is a single self-contained HTML file with no build step, no backend and no API keys.

## Features

- **Fretboard engine:** every note is computed from standard tuning (E A D G B E), frets 0–12, never hardcoded. Fret 12 correctly repeats the open-string note one octave up.
- **8-world curriculum:** each world has string/fret lessons and a boss challenge.

  | World | Topic |
  |---|---|
  | 1 | The six open strings |
  | 2 | Frets 1–3 (and semitones) |
  | 3 | Frets 4–5 |
  | 4 | Frets 6–7 |
  | 5 | Frets 8–9 |
  | 6 | Frets 10–12 (the octave) |
  | 7 | Every natural note across the whole neck |
  | 8 | Sharps, flats and enharmonic equivalents |

  Worlds 2–6 quiz natural notes only; accidentals are introduced in World 8.
- **Lessons:** explanation, tappable fretboard, then 8 practice questions (80% to pass). Lesson text is generated from the engine, so it always matches the board.
- **Progression gates:** lessons unlock in order, and a world's boss challenge (80% to pass) unlocks the next world.
- **Game modes:**
  - Name That Note
  - Note Finder
  - Note Hunt
  - Speed Run (30 / 60 / 90 s)
  - Daily Recall
- **Gamification:** XP (reduced for notes you already know well), player levels, daily streaks, daily goal, 9 achievements.
- **Mastery tracking:** per string/fret attempts, accuracy, response time and review date, mapped to six states (Unlearned → Mastered). Missed notes return sooner; known notes return on a growing interval (Leitner-style boxes: 0, 1, 2, 4, 8, 16 days).
- **Progress screen:** fretboard mastery heatmap, weakest and strongest notes, time spent.
- **Local-first:** progress is saved in the browser's `localStorage`.

## Getting started

```bash
git clone https://github.com/<your-username>/fretbird.git
cd fretbird
# open the file directly, or serve it:
python3 -m http.server 8000   # then visit http://localhost:8000/fretbird.html
```

Any static host (GitHub Pages, Netlify, Vercel) works: just serve `fretbird.html`.

## How it works

Everything is in `fretbird.html`, in this order:

1. **Note engine:** `at(string, fret)` returns the pitch class (0–11) from the open-string offsets.
2. **Curriculum:** worlds, lessons and boss pools are generated from the engine.
3. **State and mastery:** the `S` object (persisted to `localStorage`) and the `rec()` / `pick()` functions for scoring and weighted question selection.
4. **Renderer:** `board()` draws the SVG fretboard for lessons, games and the heatmap.
5. **Views and game engine:** home, journey, lesson, practice and progress screens, plus the question loop and results.

## Roadmap

- Memory Flash and Missing Notes modes; a dedicated String Challenge mode
- Profile screen and streak history chart
- Animations and accessibility pass (keyboard navigation for the fretboard)
- Migration to React + TypeScript + Next.js with Supabase auth and cloud sync
- Unit tests for the note engine and scheduler

## Contributing

Issues and pull requests are welcome. If you change curriculum content, please double-check note positions against standard tuning.

## License

MIT (add a `LICENSE` file before publishing).
