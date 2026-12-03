# ChessBot

A chess engine you can play against in the terminal, in the browser or on a phone, built to later drive a physical board that moves its own pieces.

> **Note:** This is a showcase repository. The source code is private; this repo documents the project's design, features and status.

## Overview

ChessBot pairs a native C chess engine with three ways to play it: a terminal game, a Next.js web app backed by a stateless Python move API, and a React Native (Expo) phone app that plays the same API. The game loop talks to the outside world only through move-input and move-output interfaces, so the planned physical board (hall-effect sensors to read moves, an electromagnet on an X/Y gantry to make them) can replace the terminal without changing the game logic.

## Status

Working software, hardware not started. The engine, web app and terminal game are implemented and tested; the phone app plays real games but has not yet been tested on a physical device. Last updated 2026-12-03.

## Features

| Feature | Status | Notes |
|---|---|---|
| Native C engine (UCI protocol) | ✅ Implemented | Bitboards, alpha-beta search, multi-core; see [docs/engine.md](docs/engine.md) |
| Python fallback engine | ✅ Implemented | Used where the native build cannot run |
| Pondering (thinks on the opponent's time) | ✅ Implemented | |
| Difficulty ladder: 400–2200 + Max | ✅ Implemented | Weaker levels make human-like mistakes rather than just searching less; each level calibrated against Elo-capped Stockfish |
| Web app | ✅ Implemented | Drag and drop, click and keyboard moves, premoves, arrows and circles, animations, reduced-motion support |
| Move API (`POST /api/move`) | ✅ Implemented | Stateless; deployed as a Vercel serverless function, also served by a standard-library Python server for the Raspberry Pi |
| Terminal game | ✅ Implemented | Choose level and colour |
| Gantry step planner | ✅ Implemented | Converts an engine move into magnet pick / travel / drop steps; not yet connected to hardware |
| Phone app (iOS/Android, Expo) | 🚧 In progress | Home, Play and Review screens work against the live API; untested on a real phone |
| Game review | 🚧 In progress | Replays saved games; no engine analysis yet |
| Physical board | 🗺️ Planned | See [roadmap](docs/roadmap.md) |

Full list: [docs/features.md](docs/features.md).

## Demo

![Web app: a game at the 1600 level, with the move list and the gantry steps for the engine's capture](assets/web-game.png)

*A game against the 1600 level. The gantry panel shows the planned magnet path for the engine's last move: the captured knight is carried off the board to a graveyard slot, then the pawn moves in.*

![Web app: arrows and a circle drawn on the board](assets/web-annotations.png)

*Board annotations: right-drag draws arrows (an L-shaped arrow for a knight move), right-click circles a square, and modifier keys change the colour.*

Phone app (in progress):

<p>
  <img src="assets/mobile-home.png" width="280" alt="Phone app Home screen: choose colour and opponent rating from 400 to Max">
  &nbsp;
  <img src="assets/mobile-play.png" width="280" alt="Phone app Play screen: a game against the 1600 level, with legal-move dots and the move list">
</p>

*Left: Home, where you pick your colour and an opponent rating from the 400–2200 + Max ladder. Right: Play, a game against the 1600 level with legal-move dots for the selected pawn. The "Connect to board" card is a placeholder.*

All screenshots show the current design and were taken on 2026-12-03: the web app from a local build, the phone app from its Expo web build in a phone-sized browser window (not on a device). The engine's moves come from the live engine; White's moves were picked by the engine at a higher level to give a realistic game. Still to capture: the Review screen with saved games (saved games are stored on the phone only, so they need a device) and the terminal game.

## Architecture

```mermaid
flowchart LR
    subgraph Clients
        W[Web app<br/>Next.js + React]
        M[Phone app<br/>Expo / React Native]
        T[Terminal game]
    end
    W -- "POST /api/move<br/>(full move list)" --> API
    M -- "POST /api/move" --> API
    API[Move API<br/>Python, stateless] --> E
    T --> G[Game loop] --> E
    E{Engine selector} --> N[Native C engine<br/>UCI, multi-core]
    E -. fallback .-> P[Python engine]
    G -. planned .-> B[Physical board<br/>sensors + gantry]
```

Details: [docs/architecture.md](docs/architecture.md).

## Tech stack

| Layer | Technology |
|---|---|
| Engine | C (native, UCI), Python 3 fallback using `python-chess` |
| Backend | Python, Vercel serverless functions; standard-library HTTP server for the Pi |
| Web | Next.js 16, React 19, TypeScript |
| Mobile | React Native 0.88, Expo SDK 58, expo-router, TypeScript |
| Testing | pytest, Node's built-in test runner, perft verification, SPRT engine-vs-engine matches, Stockfish-based rating estimates |
| Hosting | Vercel |
| Target hardware | Raspberry Pi 5, X/Y gantry with electromagnet, hall-effect sensors (planned) |

More: [docs/tech-stack.md](docs/tech-stack.md).

## How engine changes are tested

Every search or evaluation change is merged only after it passes an SPRT (sequential probability ratio test): the new and old engine play paired-opening games until the test accepts or rejects a real Elo gain. Changes that fail are dropped. Difficulty levels are calibrated by playing each level against Elo-capped Stockfish and adjusting it until it scores near its target rating.

## Roadmap

- 🗺️ Physical board: sensors, gantry control, Pi link, live game view on the phone
- 🗺️ App Store build
- 🗺️ Engine analysis in Review (evaluation graph, mistake labels)
- 🗺️ Playing on lichess as a bot
- 🗺️ Further engine strength work, long term a neural-network evaluation (NNUE)

See [docs/roadmap.md](docs/roadmap.md).

## How this was built

This project was developed with AI-assisted, agentic tooling (Claude Code). I defined the product direction and requirements, wrote detailed technical prompts and specifications, directed the agent through implementation, reviewed and tested its output, evaluated results, and iterated on design and behaviour. Engine changes were accepted or rejected on the results of engine-vs-engine SPRT matches and rating tests against Stockfish.

## License

Documentation in this repository is licensed under [CC BY 4.0](LICENSE). The ChessBot source code is not included and is not licensed for use; all rights reserved.
