# CS 457 Project Statement of Work (SOW) & Protocol Specification Template

**Student Name:** Gale Wing
**Date:** 2026-10-14
**Course:** CS 457 - Computer Networks
**Target Server Domain:** `server.wing.edu`

---

## 1. Game Selection & Scope (Sprint 0)

> Planning is going to be an iterative process through the sprints so you don't have to have all the details now. Focus on big overview concepts. You will be updating the SOW as we plan.
> You have a lot of freedom to choose a game. There are a couple caveats.

> - It must run in the console. The lab nodes won't be able to handle extensive graphics.
> - It has to be self-contained. You can use a internet-connector to download you code, but because the architecture must run 5 nodes you won't be able to run
> - You are encouraged to use python, but I'm not going to make it a strict requirement. The instructor and TA's ability to help with C or Rust, etc will be diminished in other languages.

### 1.1 Game Overview
- **Chosen Game:** Battleship
- **Player Capacity:** 2 Players (Simulated via 2 CML Client nodes)
- **Game Summary:** Each player has a 10x10 board that only they can see. Each player has 5 ships that they place on their board either vertically or horizontally, and they cannot overlap. The rows of the board are A-J and columns 1-10, with a Carrier ship taking 5 slots, a Battleship takes 4, a Cruiser takes 3, a submarine takes 3, and a Destroyer ship takes 2 slots. Players alternate taking turns firing a single shot at a coordinate attempting to hit a slot on a ship, either getting a hit or miss in response. Once all slots on a ship have been hit, the ship sinks, if all 17 slots are eventually hit, that player loses.

### 1.2 Core Game Rules & Win/Draw Conditions
- **Turn Mechanics:** The first client who connects will be player one, while the second becomes player 2. Each will be assigned them when the game starts, each player will receive their layout and their five ships, with the option to place their ships or have them randomly assigned. Player 1 will fire first, with one shot per turn, after the shot is launched, it will switch to the next player. Additional actions taken by a player outside of their turn will be rejected.
- **Victory Condition:** Once all 17 ship slots are hit, the server will send a game over alert with the winner displayed to both clients, if a player disconnects then the other player will with by forfeit.
- **Draw/Tie Condition:** A 50 shot limit will be implemented, if all shots are exhausted and both players still have standing ships, the person with the most hits landed on ships wins, otherwise if it is even a tie will be called. For a draw, players can submit a draw request that the other player will receive, with an accept or deny option.

---

## 2. Application-Layer Messaging Protocol Blueprint (Sprint 1 Deliverable)

### 2.1 Message Transport & Serialization Format
- **Transport Protocol:** TCP
- **Serialization Format:** Structured JSON
- **Framing Rule Requirement:** Every JSON object is UTF-8 encoded and terminated by a newline character \n (0x0A). The receiver accumulates incoming bytes into a stream buffer until a \n is encountered, extracts the complete line, and deserializes the JSON object. Any bytes after the last \n remain in buffer until the rest of the message is received.
- *Wire Stream Example:* `{"msg_type":"CONNECT","player_id":"UNASSIGNED","payload":{"alias":"Edgar"},"timestamp":1920000000}\n{"msg_type":"SHOT","player_id":"Player_1","payload":{"row":"E","col":7},"timestamp":1920000005}\n`
- *JSON Schema Definition (SHOT):*
```json
  {
    "msg_type": "SHOT",
    "player_id": "Player_1",
    "payload": {
      "row": "E",
      "col": 7
    },
    "timestamp": 1920000005
  }
```
- `msg_type`: a string naming the message type.
- `player_id`: an identifier or the player, if they are assigned player 1 or 2, or unassigned if they have not started a game yet.
- `row`: string, Letter A-J.
- `col`: Integer, 1-10.
- `timestamp`: an integer Unix time.
- `payload`: object whose field depends on msg_type.

### 2.2 Message Schema Definitions

#### Message Types:
1. `CONNECT` (Client -> Server): Request to join the game room.
2. `DISCONNECT` (Client -> Server): Notice of leaving the game room.
3. `LOBBY_WAIT` (Server -> Client): Notification that server is waiting for Player 2.
4. `GAME_START` (Server -> Clients): Game initiated, assigns roles Player 1 or Player 2.
5. `SHOT` (Client -> Server): Player action, provide target coordinates to shoot at.
6. `STATE_UPDATE` (Server -> Clients): Alerts if there is a HIT, MISS, or SUNK SHIP after the shot, and remaining target cells count left, then whose turn is next.
7. `GAME_OVER` (Server -> Clients): Victory, declaration of winner, announcement of shot limit tie, draw, forfeit, with final hit counts.
8. `ERROR` (Server -> Client): Invalid shot or malformed packet error, an unaccepted placement, actions taken outside of turn.
9. `DRAW_OFFER` (Client -> Server, relays to opponent): Player asks for a draw.
10. `DRAW_RESPONSE` (Client -> Server, relayed to offering player): Accept or deny the draw.
11. `PLACE_SHIPS` (Client -> Server): Player places ships, or selects a random placement.
12. `PLACEMENT_ACK` (Server -> Client): Confirms layout for players, displays ship placements for selected ships and random placement.

---

### 2.3 Game State Machine (FSM) Design (Sprint 1 Deliverable)
- **State Transitions:**
<img width="4082" height="6995" alt="Game Session Lifecycle Flow-2026-10-15-053854" src="https://github.com/user-attachments/assets/77d6a003-3c1e-4df6-b7cd-f501c0e87cbe" />

---

## 3. Game Behavior & Server Concurrency Architecture (Sprint 2 Deliverable)

### 3.1 Server Concurrency Strategy
- **Architecture Choice:** Non-blocking I/O multiplexing with selectors.
- **Synchronization Logic:** All game states are owned by the event-loop thread, so each message handler will run to completion before the next event is processed. This way the two players' messages with not overlap and eliminates the need for locks.

### 3.2 State & Score Synchronization Across Clients
- **Turn Enforcement:**Every SHOT is checked in the order taken for: FSM state, sender identity (from connection), active turn, coordinate range, and check for repeated cells. Any failures return an ERROR to the sender and no state change will occur.
- **Score & Board Synchronization:** After a valid shot is received, the server queues a STATE_UPDATE to both clients in a handler call. GAME_OVER carries the final hit counts and leaderboard in the same way, but ship locations will never be broadcasted.
- **Mermaid Sequence Diagram:** In concurrency_design.md

---

## 4. Coding & AI Implementation Plan (Sprint 3)

- **Permitted AI Tools:** [e.g., GitHub Copilot, ChatGPT, Claude]
- **AI Prompting & Constraint Strategy:** The protocol and FSM were planned by hand in order to set specific guidelines for AI to follow, and working incrementally to finish the tasks involving them in order to ensure the AI did not overreach, and only having it provide specific product, while overseeing and testing all code as it was written. 
- **Implementation Risk Management:** Timeline and estimated time to do each tasks is planned out in order to divide work up into clusters to not overwhelm and make sure things are able to be double checked in depth. 

---

## 5. CML Multi-Subnet Topology & Wireshark Deployment Plan (Sprint 4 & 5 Deliverable)

The deployed topology uses a single router, GW-R1, as the default gateway for all three subnets. Full verification output is in [`sprint_4_network_report.md`](sprint_4_network_report.md), and the CML lab export is `sprint_4_topology.yaml`.

### 5.1 Subnet & Router Design
- **Subnet A (Client 1):** `192.168.10.0/24` (Interface `Gi0/1` on R1, `192.168.10.1`)
- **Subnet B (Client 2):** `192.168.11.0/24` (Interface `Gi0/2` on R1, `192.168.11.1`)
- **Subnet C (Game Server):** `192.168.20.0/24` (Interface `Gi0/3` on R1, `192.168.20.1`)
- **Uplink:** `Gi0/0` on R1 takes a DHCP address from the External Connector and is the NAT outside interface. All three LAN subnets are directly connected to R1, so no static routes are needed between them.

### 5.2 DHCP Pools & DNS Configuration Plan
- **R1 DHCP Pool 1 (`CLIENT1_POOL`):** `192.168.10.0/24`, gateway `192.168.10.1`, DNS `192.168.10.1`.
- **R1 DHCP Pool 2 (`CLIENT2_POOL`):** `192.168.11.0/24`, gateway `192.168.11.1`, DNS `192.168.11.1`.
- **R1 Authoritative DNS:** `ip dns server` with static host mapping `ip host server.wing.edu 192.168.20.100`.
- **Game Server:** static `192.168.20.100/24`, default gateway `192.168.20.1`.

### 5.3 Deployment Strategy & Wireshark Trace Capture
- **CML Deployment Strategy:** `server.py` runs on GW-Server (Subnet C, `192.168.20.100`); `client.py` runs on GW-Client1 (Subnet A) and GW-Client2 (Subnet B), connecting with `-i server.wing.edu`.
- **Sprint 4 Captures:** DNS query and response for `server.wing.edu` (`sprint_4_dns_lookup.pcap`).
- **Sprint 5 Impairment Testing:** CML link condition on the R1 Gi0/3 ↔ GW-Server link (100-250 ms latency, 20 ms jitter, 5-10% loss), with a capture of gameplay and a mid-game reconnect saved as `sprint_5_degraded_network.pcap`.
- **Cisco Infrastructure Configuration:** Router R1 DHCP pools (`CLIENT1_POOL`, `CLIENT2_POOL`) and Router R2 authoritative DNS (`ip host server.[lastname].edu 192.168.20.100`).
- **Wireshark Trace Capture Plan:** Capture DHCP DORA exchange (`dhcp_negotiation.pcap`) and DNS query/response resolution (`dns_lookup.pcap`).
