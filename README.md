# The Last Train

CS-1002 Programming Fundamentals (AI & DS) - Semester Project
Group: i262534, i262505
Release tag: `v1.0.262534`

A deterministic, text-based rescue game in C++17. The player explores a 5-floor, 20-room building, rescues an injured passenger and a stranded cat, finds clue digits (4, 2, 7) to open the security cabinet for the Train Key, restores Lift 2, and boards the train before Energy or Time reaches 0.

The code is procedural (functions, arrays, `char` data and pointers; no OOP classes).

## Directory structure

| Path | Contents |
|------|----------|
| `include/` | Header files: `config.h`, `state.h`, `level.h`, `simulator.h`, `physics.h`, `switches.h`, `logger.h`, `util.h`, `viewer_iface.h` |
| `src/core/` | Sources: `main_core.cpp`, `level.cpp`, `simulator.cpp`, `physics.cpp`, `switches.cpp`, `logger.cpp`, `util.cpp`, `viewer_iface_core.cpp` |
| `data/` | `building.txt` (static map), `initial-state.txt` (start values), test input files |
| `out/` | `savegame.txt` and `game_summary.txt` written here (a completed sample run is committed) |
| `docs/` | `Project_Diagram.jpg`, `Flowchart.png`, `ConsoleUI.png` |

## Build

Requires `g++` with C++17. From the repository root:

```bash
g++ -std=c++17 -Wall -Wextra -Iinclude src/core/*.cpp -o last_train
```

The build should finish with no warnings. (CMake alternative: `cmake -S . -B build && cmake --build build`.)

All file paths are relative (`./data/...`, `./out/...`), so **always run the program from the repository root**.

## Run

### Interactive play

```bash
./last_train
```

1. Enter a starting floor (1-5) and room (1-4).
2. Each turn the program shows the dashboard (position, Energy, Time, Score, inventory, emergency trips), the room contents, the ASCII building and the objective checklist.
3. Commands:

| Command | Prompts for | Effect |
|---------|-------------|--------|
| `move` | target floor, target room | Move through a door, window, stairs or lift |
| `inspect` | - | Search the room; reveals clue digits |
| `collect` | item symbol (e.g. `<`) | Pick up an item |
| `use` | item symbol | Use a key, kit, carrier, fuse or the Train Key |
| `unlock` | 3-digit code | Open the security cabinet (F5-R1, code 427) |
| `save` | - | Write `out/savegame.txt` |
| `load` | - | Restore from `out/savegame.txt` |
| `exit` | - | Quit and write `out/game_summary.txt` |

`out/game_summary.txt` is also written automatically when the mission ends in victory or defeat.

### Scripted run (non-interactive)

The program reads commands from standard input, so a test script can be piped in:

```bash
./last_train < data/test_win.txt
```

Linux / macOS: add `> out/run1.log` to save the console output. On Windows (PowerShell) use `Get-Content data\test_win.txt | .\last_train.exe`.

## Verifying deterministic output

Given the same initial state and the same command sequence, the program must produce identical resource values, game states and summary files every time.

```bash
# Run 1
./last_train < data/test_win.txt > out/run1.log
cp out/game_summary.txt out/summary_run1.txt
cp out/savegame.txt     out/save_run1.txt      # only if the script saves

# Run 2
./last_train < data/test_win.txt > out/run2.log
cp out/game_summary.txt out/summary_run2.txt
cp out/savegame.txt     out/save_run2.txt

# Compare - no output from diff means identical
diff out/run1.log out/run2.log         && echo "console output identical"
diff out/summary_run1.txt out/summary_run2.txt && echo "summary identical"
```

Expected result for `data/test_win.txt`:

- Mission Status: **Victory**
- Final Score: **520** (the maximum)
- Both runs produce byte-identical console logs and `game_summary.txt`.

You can also compare checksums: `sha256sum out/run1.log out/run2.log`.

## Test input files (`data/`)

| File | Purpose |
|------|---------|
| `test_win.txt` | Full winning playthrough starting at F5-R1: rescues passenger and cat, finds all clues, installs fuse, opens cabinet, boards the train (score 520) |
| *(add more here)* | e.g. a run that ends in defeat, invalid commands/inputs, and a save/load round trip |

## Rules summary

- Energy and Time start at 100 and 50 and are clamped to 0-100. If either hits 0 before the train is boarded, the mission fails.
- Rejected or invalid actions cost nothing.
- Costs: door/stairs -2E/-1T; window -3E/-2T; lift -4E/-3T; inspect, pickup and use -1E/-1T each.
- Bonuses: Energy Pack +25E (x2), Emergency Toolkit +15E, Observation Token +15T.
- Locked door F3-R1 to F3-R2 needs the Master Key. Lift 2 needs the Fuse installed plus the Lift Pass, or up to 3 emergency trips with the Emergency Access Card.
- Maximum score: 520.

## Files written

- `out/savegame.txt` - snapshot of position, resources, inventory, emergency trips, objective flags and remaining room contents.
- `out/game_summary.txt` - final score, remaining resources, mission result and objective checklist.