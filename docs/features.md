# Features

Status labels: ✅ Implemented (built and covered by tests or used in the live app) · 🚧 In progress · 🗺️ Planned.

## Engine

| Feature | Status | Notes |
|---|---|---|
| Native C engine speaking UCI | ✅ Implemented | Move generation verified with perft on standard test positions |
| Multi-core search | ✅ Implemented | Threads share one transposition table |
| Pondering | ✅ Implemented | Keeps searching on the opponent's time; reuses the search when the predicted reply is played |
| Python engine fallback | ✅ Implemented | Same interface, used where the native build cannot run |
| Rating ladder 400–2200 + Max | ✅ Implemented | Lower levels add controlled error to move choice, so they blunder like people instead of only seeing less; calibrated against Elo-capped Stockfish |
| Search and evaluation techniques | ✅ Implemented | See [engine.md](engine.md) |

## Web app

| Feature | Status | Notes |
|---|---|---|
| Play as White or Black at any level | ✅ Implemented | |
| Drag and drop, click to move, keyboard | ✅ Implemented | Mouse and touch |
| Premoves | ✅ Implemented | Played automatically if still legal after the engine's reply |
| Arrows and circles | ✅ Implemented | Right-drag for arrows (L-shaped for knights), modifier keys pick the colour |
| Original SVG piece set and animations | ✅ Implemented | Sliding moves including the castling rook; all motion off under reduced-motion settings |
| Move list, check / mate / draw status | ✅ Implemented | |
| Gantry step panel | ✅ Implemented | Shows the planned magnet steps for the engine's last move |

## Backend

| Feature | Status | Notes |
|---|---|---|
| Stateless move API | ✅ Implemented | Deployed on Vercel |
| Pi-ready local server | ✅ Implemented | Python standard library only |

## Terminal

| Feature | Status | Notes |
|---|---|---|
| Terminal game | ✅ Implemented | Level, colour, and optional search depth / time overrides |

## Phone app (iOS / Android)

| Feature | Status | Notes |
|---|---|---|
| Home: colour and rating picker | 🚧 In progress | Works; app not yet tested on a real phone |
| Play against the live API | 🚧 In progress | Tap to move, legal-move dots, move list, promotion piece picker, resign, new game |
| Review saved games | 🚧 In progress | Games saved on the device; replays moves, no engine analysis yet |
| "Connect to board" | 🗺️ Planned | Placeholder banner only |

## Hardware

| Feature | Status | Notes |
|---|---|---|
| Gantry step planner (software) | ✅ Implemented | Tested; not connected to hardware |
| Sensor-based move input (64 hall sensors) | 🗺️ Planned | |
| Gantry motor control | 🗺️ Planned | Raspberry Pi 5 with a separate motor controller |
