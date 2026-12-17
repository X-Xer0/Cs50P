<h1 align="center">Cs50P</h1>

<p align="center">My solutions to Harvard CS50P: Introduction to Programming with Python, plus the final project.</p>

---

[Quick start](#quick-start) · [Problem sets](#problem-sets) · [Final project](#final-project) · [Project layout](#project-layout) · [License](#license)

---

This repository holds the work completed for CS50P, Harvard's introduction to
programming with Python. Each problem set is kept in its own folder, and the
final project is in [project](project). It is kept as a record of the course
work and as a reference for revisiting each topic.

## Quick start

Most problem sets need only Python 3. Run any one file directly, for example:

```bash
python3 "Problem Set 0/indoor/indoor.py"
```

Solutions read their input from standard input and print the answer to
standard output. The final project also needs the `requests` library:

```bash
pip install requests
python3 project/project.py
```

The final project talks to the Jikan API over the network, so an internet
connection is needed for its search and recommendation features.

## Problem sets

Each folder covers one stage of the course:

| Folder | Contents |
|---|---|
| Problem Set 0 | `einstein`, `faces`, `indoor`, `playback`, `tip` |
| Problem Set 1 | `bank`, `deep`, `extensions`, `interpreter`, `meal` |
| Problem Set 2 | `camel`, `coke`, `nutrition`, `plates`, `twttr` |
| Problem Set 3 | `fuel`, `grocery`, `outdated`, `taqueria` |
| Problem Set 4 | `adieu`, `bitcoin`, `emojize`, `figlet`, `game`, `professor` |
| Problem Set 5 | Tests for earlier sets: `test_bank`, `test_fuel`, `test_plates`, `test_twttr` |
| Problem Set 6 | `lines`, `pizza`, `scourgify`, `shirt` |
| Problem Set 7 | `numb3rs`, `response`, `um`, `watch`, `working` |
| Problem Set 8 | `jar`, `seasons`, `shirtificate` |

## Final project

The project in [project](project) is MyAnimeWorld, a small command-line
program built on the Jikan API. It can search for anime, manage a personal
watchlist saved in a JSON file, get recommendations by genre, and play anime
trivia. See [project/README.md](project/README.md) for its own description,
and `test_project.py` in the same folder for its tests.

The certificate image is kept in [Certificate](Certificate).

## Project layout

```
Cs50P/
├── Certificate/       # course certificate image
├── Problem Set 0/     # first set of exercises
├── …
├── Problem Set 8/     # last set of exercises
├── project/           # final project: MyAnimeWorld
└── LICENSE
```

## License

MIT License. See [LICENSE](LICENSE) for the full text.
