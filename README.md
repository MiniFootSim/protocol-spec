# Match Simulator Protocol Specification (v1.0)

Binary network protocol specification for the 5v5 competitive match simulator.

## 1. Problem Statement & System Goals

- **What We Have**: Competitors building AI models/scripts that output predictions for 5 agents on a soccer pitch.
- **What We Want**: An isolated, fast simulation engine that hosts 5v5 matches, accepts concurrent competitor predictions, updates physics/game logic, and enforces competitive fairness without caring how competitors generate their AI decisions.
- **Core Philosophy**: Decouple agent decision-making from match execution. Each competitor controls 1 client socket, which sends 1 compact payload controlling all 5 agents on their squad per turn.

## 2. Communication Mental Model

```mermaid
graph LR
    C1["Competitor 1 Client"] <== "Socket 1" ==> MS
    C2["Competitor 2 Client"] <== "Socket 2" ==> MS

    MS["Match Simulator Engine"]

    %% SV["Spectator View<br/>(Event Listener)"]

    %% MS ==> SV
```

## 3. Server Lifecycle Expectations

- **Phase 1: Boot & Listener Setup**
  - Opens listening port 7979.
  - Initializes match registry, waiting for incoming competitor connections.
- **Phase 2: Handshake & Match Assembly**
  - Accepts raw incoming connection.
  - Expects an Introduction Request containing protocol version, client type, and request type (`CreateMatch`, `JoinMatch`, or `MatchMaking`).
  - Validates request:
    - Mismatched version $\rightarrow$ Sends Error 0x01 & closes socket.
    - Malformed enum $\rightarrow$ Sends Error 0x02 & closes socket.
    - Match missing/full $\rightarrow$ Sends Error 0x03 / 0x04 & closes socket.
  - On success: Assigns competitor to `Team 1` (Home/Left) or `Team 2` (Away/Right), returns match ID, and holds socket in ready state until both team slots are filled.
- **Phase 3: Lockstep Tick Loop (Game Execution)**
  - **Broadcast**: Sends current frame state $S_t$ (ball + 10 player states) to both clients.
  - **Await Input**: Listens for client action vectors $A_t$ for tick $t$.
  - **Timeout Handling**: If a client misses the $100\text{ ms}$ window, server applies a neutral "No-Op/Hold" action for that team.
  - **Forfeit Trigger**: If a client times out for $10$ consecutive ticks, server terminates match and awards forfeit win to opponent.
  - **Step Physics**: Evaluates actions, updates positions, scores goals, increments $t \rightarrow t+1$.
- **Phase 4: Match Teardown**
  - Triggers when match timer hits 0 or forfeit occurs.
  - Broadcasts final summary payload to clients and releases match ID from memory.

## 4. Client (Competitor) Lifecycle Expectations

- **Phase 1: Handshake & Registration**
  - Connects to `server_ip:7979`.
  - Transmits **Introduction Request**.
  - Reads server confirmation, extracts assigned `MatchId` and `TeamSide` (`1` or `2`).
- **Phase 2: Tactical Loop**
  - **Read State:** Waits for frame state $S_t$ from server.
  - **Local Inference:** Feeds $S_t$ into local AI model/heuristics to compute actions for all 5 squad agents.
  - **Transmit Action:** Sends combined action vector $A_t$ before the tick timeout deadline.
- **Phase 3: Graceful Exit**
  - Detects match end signal or socket shutdown, flushes local logs, and disconnects cleanly.
