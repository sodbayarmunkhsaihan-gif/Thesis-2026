# Implementation of a Consistent Dynamic Game World in a Text Adventure Based on Large Language Models

Author: Sodbayar Munkhsaikhan

Neptun: KO4NHK

Supervisor: Gábor OLÁH

Project ID: 2026-OG-02

---

## Specification Summary

**Problem**
- Large Language Models can generate interactive stories, but may forget previous events or produce contradictory descriptions.
- This can make the game world inconsistent, especially during longer sessions.

**Goal**
- Build a single-player text adventure with a consistent game world.
- Let the LLM generate stories while the application controls game facts.

**Main Features**
- Player actions and world-state updates.
- Hybrid interaction: predefined choices and free-text commands.
- Action validation, consistency checking, and automatic progress saving.

---

## Main User Journeys

**1. Start an Adventure**
- The player starts a new game or loads saved progress.
- The system displays the current location and story.

**2. Explore and Interact**
- The player selects an action or enters a text command.
- The application validates the action and updates the world state.
- The LLM generates a story based on the updated state.

**3. Continue the Adventure**
- The application automatically saves accepted changes.
- The player can return and continue from the saved state.

**Error Handling**
- Invalid actions do not change the world state.
- Failed LLM requests do not overwrite saved game facts.
  
---


## Main Requirements and Business Rules

**Functional Requirements**
- **FR1 — Game Management:** Start a new adventure or restore saved progress.
- **FR2 — Player Interaction:** Support predefined choices and free-text commands.
- **FR3 — State Management:** Track locations, inventory, objects, and important events.
- **FR4 — Action Validation:** Check actions against the current game rules before updating the state.
- **FR5 — Story Generation:** Generate narrative text using relevant world-state information.
- **FR6 — Persistence:** Automatically save accepted changes and restore them later.

**Business Rules**
- **BR1:** The application is the authoritative source of game-world facts.
- **BR2:** Invalid actions must not modify the world state.
- **BR3:** LLM-generated text cannot directly change stored game facts.
- **BR4:** Restoring a game must preserve previously accepted actions and events.

---


## Non-Functional Requirements and Acceptance Criteria

**Non-Functional Requirements**
- **Consistency:** Generated stories should agree with the stored world state.
- **Reliability:** Invalid actions and LLM failures must not corrupt game data.
- **Usability:** Players should easily understand available actions and game progress.
- **Persistence:** Saved progress must remain available between sessions.
- **Efficiency:** Context sent to the LLM should avoid unnecessary information.

**Acceptance Criteria — How Success Will Be Tested**
- Invalid actions leave the world state unchanged.
- Save/load restores location, inventory, object states, and important events.
- Both input methods produce the same result for equivalent valid actions.
- Contradictions are recorded during predefined test scenarios.
- Token usage is measured for both context-management approaches.

---


## Initial Technical Proposal

**Proposed Technology Stack**
- **Python:** Main programming language for game logic and state management.
- **Streamlit:** Browser-based interface for story display, player input, and inventory.
- **SQLite:** Local database for automatic saving and restoring game progress.
- **LLM API:** Generates descriptions and dialogue using the current game context.
- **GitHub:** Version control for source code and project documentation.

**Main Design Decisions**
- Separate the game rules and stored world state from LLM-generated text.
- Support both predefined actions and free-text commands.
- Use a small, predefined game world with a main quest and ending.
- Keep LLM integration separate so different models can be tested later.

---
