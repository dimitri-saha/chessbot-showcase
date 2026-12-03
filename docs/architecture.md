# Architecture

## System overview

```mermaid
flowchart TD
    subgraph Clients
        W[Web app<br/>Next.js static export]
        M[Phone app<br/>Expo]
        T[Terminal]
    end
    subgraph Server["Move API (Python)"]
        V[Vercel serverless function]
        S[Standard-library HTTP server<br/>for the Raspberry Pi]
        H[Shared request handler]
        V --> H
        S --> H
    end
    W --> V
    W --> S
    M --> V
    H --> ENG[Engine]
    T --> GL[Game loop] --> ENG
    ENG --> NAT[Native C engine via UCI]
    ENG -.-> PY[Python engine fallback]
```

- **One handler, two hosts.** The same request handler runs as a Vercel function and inside a small Python server that uses only the standard library, so it can run on a Raspberry Pi with no extra dependencies.
- **Engine selection.** The Python side first tries a locally built native engine, then a prebuilt static Linux build (used on Vercel), and falls back to the pure-Python engine if neither can run.
- **The web UI** is a static Next.js export, served by Vercel or by the Pi server.

## Request flow

The API is stateless: each request carries the whole game so far, which keeps repetition-draw detection correct and lets any server instance answer.

```mermaid
sequenceDiagram
    participant C as Client (web / phone)
    participant A as Move API
    participant E as Engine
    C->>A: POST /api/move (moves so far, level, engine to reply?)
    A->>A: Replay moves from the start position, check legality
    A->>E: Search the position at the chosen level
    E-->>A: Best move
    A-->>C: New position, legal moves, move notation, check / game-over status, gantry steps
```

The client shows the player's move immediately and ignores late replies from an abandoned game (for example after "New game" while the engine was thinking).

## Game loop and hardware seam

The game loop owns the board and turn order and knows nothing about terminals, sensors or motors. It talks only to two interfaces:

```mermaid
flowchart LR
    IN[Move input] --> G[Game loop] --> OUT[Move output]
    G <--> E[Engine]
    TI[Terminal input] -. implements .-> IN
    SI[Sensor input<br/>planned: 64 hall sensors] -. implements .-> IN
    TO[Terminal output] -. implements .-> OUT
    GO[Gantry output<br/>planned] -. implements .-> OUT
```

Swapping the terminal for the physical board means adding two new implementations; the game loop and engine stay as they are. Legality is checked in the game loop, so every input source gets it.

## Gantry step planner

Already implemented and tested, though not yet connected to hardware: it turns an engine move into a sequence of electromagnet steps (magnet on at the source square, travel through waypoints, magnet off at the target). It covers the cases where pieces would collide or extra pieces must move: knight hops routed between pieces, captured pieces taken off the board, castling's rook move, en passant and promotion. Straight-line moves need no waypoints, since a legal non-knight move only crosses empty squares.

## Phone app

```mermaid
flowchart LR
    H[Home<br/>colour + rating] --> P[Play<br/>tap to move]
    P -- every move --> API[Move API]
    P -- save game --> F[(On-device JSON file)]
    F --> R[Review<br/>step through moves]
```

Games are saved on the device, finished or not; Review lists them and replays the moves.
