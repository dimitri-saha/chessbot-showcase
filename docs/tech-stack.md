# Tech stack

| Area | Technology | Used for |
|---|---|---|
| Engine | C | Native engine (UCI) |
| Engine fallback, game logic, API | Python 3, `python-chess` | Python engine, game loop, move API, gantry step planner |
| Web front end | Next.js 16, React 19, TypeScript | Browser app, built as a static export |
| Mobile | React Native 0.88, Expo SDK 58, expo-router, TypeScript | iOS / Android app; games saved on the device |
| Hosting | Vercel | Static site and Python serverless function |
| Local / Pi server | Python standard library HTTP server | Serves the UI and API on a Raspberry Pi |
| Build | Make, Zig (cross-compiling a static Linux build) | Native engine for local use and Vercel |
| Tests | pytest, Node test runner | Engine, game loop, API, gantry steps, board and premove helpers |
| Engine testing | SPRT match runner, Stockfish | Accepting engine changes; estimating ratings; calibrating levels |
| Development | Claude Code | AI-assisted, agentic development |

Planned hardware: Raspberry Pi 5, separate motor controller, X/Y gantry with an electromagnet, 64 hall-effect sensors.
