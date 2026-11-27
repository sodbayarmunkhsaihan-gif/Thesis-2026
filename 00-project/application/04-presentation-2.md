# Implementation of a Consistent Dynamic Game World in a Text Adventure Based on Large Language Models

Author: Sodbayar Munkhsaikhan\
Neptun: KO4NHK\
Supervisor: Gábor OLÁH\
Project ID: 2026-OG-02

---

[prmd.atom-forge.eu/docs](https://prmd.atom-forge.eu/docs)

---

## Specification summary

**Problem and motivation**
- LLM-generated narratives may contradict previous events.
- Maintaining consistency becomes harder during longer sessions.

**Project objective**
- Develop a dynamic AI-based text adventure.
- Manage important world information separately from the narrative.

**Planned scope**
- Predefined game world with a main quest.
- Player action choices and manual save/load.
- Comparison of two context-management approaches.

---

## Main user journeys and requirements

**Start and play an adventure**
- Start a new game and initialise the world state.
- Read the generated story and select an available action.
- Validate the action and update the world state.
- Generate the next narrative using updated information.

**Save and load a game**
- Manually save the current game state.
- Load saved progress and continue the adventure.

**Error handling**
- Reject invalid actions and allow failed LLM requests to be retried.

---

## Functional requirements

- **Game management:** Start a new adventure and initialise the world state.
- **Player interaction:** Select actions that influence the game world.
- **State management:** Maintain structured world information and important events.
- **Narrative generation:** Generate stories using relevant world-state information.
- **Consistency:** Validate actions and prevent invalid state changes.
- **Persistence and feedback:** Manually save/load progress and display understandable feedback.

---

## Business rules and quality requirements

**Business rules**
- The application controls the authoritative world state.
- Player actions must be validated before state changes.
- Characters and objects must have logically consistent states.
- Generated narrative must not override stored game facts.

**Quality requirements**
- Usability through a first-time player test.
- Reliability through state-management and save/load tests.
- Efficiency through context size and token usage comparison.

---

## Initial technical proposal

**Proposed technology stack**

- **Python:** Game logic and world-state management.
- **Streamlit:** Browser-based game interface.
- **JSON:** Structured representation of game information.
- **SQLite:** Persistent storage for manual save/load.
- **LLM API or local model:** Dynamic narrative generation.
- **pytest:** Automated testing of game rules.
- **Git and GitHub:** Version control and documentation.

The final LLM selection depends on cost, quality, and feasibility.

---

## Initial system architecture

```mermaid
flowchart TD
    P[Player] <--> UI[Streamlit Interface]
    UI <--> GE[Python Game Engine]
    GE <--> WS[World State]
    WS <--> DB[(SQLite Database)]
    GE <--> LI[LLM Integration]
    LI <--> LM[Language Model]
```

- The game engine controls rules and state changes.
- The LLM generates narrative using relevant game context.

---

## World-state management and responsibilities

**Structured world state**
- Player location, inventory, and quest progress.
- Character states, object ownership, and important events.

| Application (deterministic) | LLM (delegated) |
|---|---|
| Validate player actions | Generate narrative |
| Update world state | Generate dialogue |
| Apply game rules | Describe environments |
| Determine quest completion | Describe accepted events |

The application controls game facts, while the LLM generates the story.

---
