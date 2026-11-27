
# Implementation of a Consistent Dynamic Game World in a Text Adventure Based on Large Language Models

## 1. Actors and permissions

| Role | Needs | Responsibility / access |
|---|---|---|
| Player | Play an interactive adventure and influence the story through decisions | Starts a game, makes decisions, views the story, and saves or loads progress |
| Game system | Maintain a consistent game world throughout gameplay | Updates the world state, manages game rules, and communicates with the LLM |
| Large language model (LLM) | Receive relevant information to generate suitable narrative content | Generates story text, dialogue, and descriptions based on the provided context |

## 2. Use cases / user stories

### Start and play an adventure

- **Actor:** Player
- **Precondition:** The game is available to the player.
- **Main flow:**
  1. The player starts a new adventure.
  2. The system creates the initial game-world state.
  3. The system provides relevant world information to the LLM.
  4. The LLM generates the opening story.
  5. The player reads the story and chooses an action.
  6. The system checks the action and updates the relevant world state.
  7. The LLM generates the next part of the story using the updated state.
  8. The player continues the adventure.
- **Alternative / error flows:** If an action is invalid, the system does not apply the invalid state change and explains the problem to the player. If the LLM request fails, the system displays an error and allows the player to retry.
- **Postcondition:** The story and game-world state reflect the player's accepted actions.

### Save and load a game

- **Actor:** Player
- **Precondition:** A game session exists.
- **Main flow:**
  1. The player chooses to save the game.
  2. The system stores the current world state and the information needed to continue the session.
  3. Later, the player chooses to load the saved game.
  4. The system restores the saved state.
  5. The player continues the adventure from the saved progress.
- **Alternative / error flows:** If saving or loading fails, the system informs the player and does not silently report success.
- **Postcondition:** The player can continue from the saved game state.

## 3. Functional requirements

| Requirement | Acceptance criteria | Priority |
|---|---|---|
| The player can start a new adventure. | Given the game is available, when the player starts a new game, then the system creates an initial world state and displays the opening story. | Must |
| The system generates narrative using an LLM. | Given a valid game state, when the system requests narrative generation, then the game displays the returned story text. | Must |
| The player can make decisions. | Given the game presents a situation, when the player selects an available action, then the system processes that action. | Must |
| Player decisions can change the world state. | Given an action causes a valid change, when the action is processed, then the corresponding state is updated. | Must |
| The system stores important world information separately from the narrative. | Given the game contains characters, locations, objects, or events, then this information is represented in structured data that the system can read and update. | Must |
| The generated narrative uses relevant world information. | Given a character, object, location, or event has a recorded state, when the system generates a new narrative, then it provides the relevant state information to the LLM. | Must |
| The system handles basic contradictions. | Given an action would create a prohibited state, when the system validates the action, then the invalid change is rejected. | Must |
| The player can save a game. | Given an active session, when the player saves it, then the system stores the current world state and required session information. | Must |
| The player can load a saved game. | Given a valid saved session, when the player loads it, then the system restores the saved state. | Must |
| The system records important events. | Given an important event occurs, when the event is processed, then the system records it for use in later gameplay. | Must |
| The game provides understandable feedback. | Given the player performs an action or an error occurs, then the interface displays the resulting story, status, or error message. | Must |

Priority: **Must** = required for the planned minimum viable product.

## 4. Business rules and constraints

| Rule or constraint | Rationale |
|---|---|
| The application, not the LLM alone, is responsible for the authoritative game-world state. | Prevents generated text from silently changing important game facts. |
| A character cannot be both alive and dead in the same world state. | Prevents a basic logical contradiction. |
| An object can have only one current location or owner at a time. | Prevents the same object from appearing in incompatible places. |
| A player action must be validated before its state changes are applied. | Prevents invalid actions from corrupting the game world. |
| Important state changes must be recorded in structured data. | Allows the system to use reliable information in later turns. |
| Generated narrative should not override a stored fact unless the game rules permit a valid change. | Maintains consistency between the story and the world state. |
| Saved sessions must contain enough information to restore the important game state. | Allows the player to continue later. |
| API keys and other credentials must not be committed to the repository. | Protects private credentials and follows secure development practices. |

## 5. User interface and workflow

The first version will use a simple interface focused on reading the story and making decisions. The player will be able to start a new game, view the current narrative, select an available action, and continue playing. Save and load controls will allow the player to continue a previous session.

The initial workflow is:

Start screen → New game or Load game → Read story → Choose action → Validate action → Update world state → Generate next story → Continue or Save.

The interface should also display helpful feedback when an action is invalid or a request fails. The exact layout and interaction details will be decided during the design phase.

## 6. Non-functional requirements

| Requirement | How it will be verified |
|---|---|
| The interface should be understandable to a first-time player. | Conduct a basic usability test with a representative user. |
| Important world-state updates should follow the defined game rules. | Run automated tests for valid and invalid state changes. |
| Saved game sessions should be restorable. | Save a session, reload it, and compare the restored state with the saved state. |
| The system should handle LLM request failures without corrupting the world state. | Simulate a failed request and verify that invalid state changes are not applied. |
| The system should avoid sending unnecessary conversation history to the LLM. | Compare the context size and token usage of the researched approaches. |
| Secret keys and credentials must remain outside version control. | Review repository files and configuration before committing changes. |
| The code and documentation should be maintained in Git. | Review the repository history and project documentation. |

Exact response-time targets and supported session sizes will be defined after the initial technology choices and feasibility research.

## 7. Open questions and risks

| Question / risk | Impact | Owner | Resolution / decision |
|---|---|---|---|
| Which LLM should be used? | Affects cost, response quality, and availability. | Student | Compare suitable API-based and local options before selecting one. |
| How should the game-world state be represented? | Affects consistency and ease of testing. | Student | Design a structured model for characters, locations, objects, and events. |
| Which context or memory-management approaches should be compared? | Affects consistency, token usage, and scalability. | Student | Research at least two approaches and compare them using the same criteria. |
| How much previous conversation should be sent to the LLM? | Too much context may increase token usage; too little may omit relevant details. | Student | Compare conversation-history-based context with structured world-state context. |
| How can contradictions be detected and prevented? | Incorrect state changes can damage the gameplay experience. | Student | Define deterministic validation rules and test important cases. |
| How should game sessions be stored? | Affects save/load functionality and data reliability. | Student | Compare simple persistent storage options and select one suitable for the MVP. |
| What should happen when the LLM returns incorrect or unusable output? | Can interrupt gameplay or produce inconsistent results. | Student | Validate the response and provide a retry or error-handling path. |


## 8. Initial technical specification proposal

### Proposed solution

The proposed system is a browser-based text adventure application developed using Python and Streamlit.

The application consists of a user interface, a game engine, a world-state management component, persistent storage, and an LLM integration component.

The player interacts with the game by selecting available actions. The game engine validates each action according to the current world state and applies valid changes.

The application maintains structured information about characters, locations, objects, inventory, and important events. This information is stored separately from the generated narrative.

The story uses the current world state. The LLM receives relevant information before generating the next part.

The application controls game rules and state changes, while the LLM generates descriptions, dialogue, and narrative content.

The player can manually save and load game progress using SQLite.

The first implementation will focus on a small, predefined game world with a main quest and a fixed ending. This provides a controlled environment for testing consistency and comparing context-management approaches.

### Technology direction

| Area | Candidate technology / approach | Reason for consideration | Open question / risk |
|---|---|---|---|
| Programming language | Python | Readable syntax and suitable libraries for LLM integration and testing | Python skills must be developed. |
| User interface | Streamlit | Supports browser-based applications without a separate frontend | Interface and session handling must be tested. |
| Game logic | Python modules | Allows game rules and validation to be tested independently | Supported actions and game rules must be defined. |
| World-state representation | Python data structures and JSON | Provides structured and readable game information | The exact data structure must be designed. |
| Data storage | SQLite | Lightweight database suitable for saving and loading game sessions | Data restoration and storage reliability must be tested. |
| LLM integration | API-based or local LLM | Supports flexible narrative generation | Model selection depends on cost, quality, and hardware requirements. |
| Automated testing | pytest | Supports repeatable tests for game rules and state changes | Test scenarios and expected results must be defined. |
| Version control | Git and GitHub | Tracks source code and documentation changes | Private credentials must remain outside the repository. |

### Initial architecture sketch

```mermaid
flowchart TD
    P[Player] <--> UI[Streamlit Interface]
    UI <--> GE[Python Game Engine]
    GE <--> WS[World State]
    WS <--> DB[(SQLite Database)]
    GE <--> LI[LLM Integration]
    LI <--> LM[Language Model]
```

The user interface displays the narrative, available actions, inventory, and save/load controls.

The game engine validates player actions, applies game rules, and controls changes to the world state.

The world-state component maintains structured information about the current game world.

The SQLite database stores saved game sessions and allows the application to restore previous progress.

The LLM integration component prepares relevant context, communicates with the selected language model, and returns generated narrative to the application.

### World-state representation

The proposed world-state model contains:

- The player's current location and inventory.
- Locations and their connections.
- Characters and their current states.
- Objects and their locations or owners.
- Important events and quest progress.

For example, when the player collects a key, the application updates the ownership of the key and adds it to the player's inventory.

The updated information is provided to the LLM before generating the next part of the story.

The exact structure of the world-state model will be defined and tested during implementation.



### Communication with the LLM

The application will communicate with the selected language model through a separate LLM integration component.

Before requesting narrative generation, the application prepares a context containing the relevant world state, previous important events, and the accepted player action.

The context is included in a prompt that instructs the LLM to generate narrative text consistent with the provided game information.

The LLM returns generated narrative content without directly modifying the stored world state.

The application checks the response for selected types of contradictions before displaying it to the player.

If the request fails or the response contains a detected contradiction, the application may request a corrected response or display an appropriate error message.

The exact model, communication interface, prompt structure, and response-validation method will be defined during implementation.


### Deterministic and delegated responsibilities

| Responsibility | Responsible component |
|---|---|
| Process selected player actions | Game engine |
| Validate actions against game rules | Game engine |
| Update the world state | Game engine |
| Record important events | World-state component |
| Check quest completion | Game engine |
| Save and restore game sessions | Persistent storage component |
| Prepare relevant game context | LLM integration component |
| Generate descriptions and dialogue | Language model |
| Handle invalid or contradictory output | Application |

Deterministic operations are controlled by the application to ensure predictable and reliable state changes.

Creative narrative generation is delegated to the LLM.

The LLM does not have direct permission to modify the authoritative world state.

### Context-management approaches

Two context-management approaches will be investigated and compared.

**Approach A — Conversation-history-based context**

The LLM receives previous conversation messages, player actions, and relevant game information.

This approach preserves earlier narrative details, but the amount of context may increase during longer sessions.

**Approach B — Structured world-state context**

The LLM receives selected structured information about the current location, inventory, characters, objects, important events, and the current player action.

This approach aims to reduce unnecessary context and provide relevant game facts more efficiently.

Both approaches will use the same game engine, world-state model, and validation rules.

The exact information included in each approach will be defined before the evaluation.

### Evaluation plan

Both context-management approaches will be evaluated using the same initial game state, predefined player actions, and comparable model settings.

The evaluation will focus on:

- **Consistency:** The number and rate of contradictions in generated narrative responses.
- **Token usage:** The amount of input and output tokens used during narrative generation.
- **Scalability:** Changes in consistency and token usage as the number of game turns increases.

Generated narrative responses will be compared with the expected world state.

Contradictions will be recorded before any correction or retry to support a fair comparison.

Automated tests will also verify action validation, state changes, and save/load functionality.

The exact number of test scenarios, session lengths, and repetitions will be defined during implementation.

### Feasibility and technical risks

| Risk / assumption | Validation planned for semester 2 | Fallback approach |
|---|---|---|
| Streamlit supports the required gameplay interface. | Build a small prototype with narrative display and action buttons. | Simplify the interface while preserving the game logic. |
| The structured world-state model supports consistent state changes. | Implement a small game world and test valid and invalid actions. | Reduce the complexity of the initial world model. |
| SQLite can reliably save and restore game progress. | Save a session, load it, and compare the restored state with the original state. | Use a simpler database structure with complete state snapshots. |
| The selected LLM generates suitable narrative content. | Test narrative generation using representative game situations. | Investigate another suitable model or provider. |
| Narrative contradictions can be detected. | Test responses containing known contradictions. | Limit automatic detection to selected contradiction types and use manual evaluation for other cases. |
| Both context approaches can be compared fairly. | Use the same game scenarios, player actions, and evaluation criteria. | Reduce the number of scenarios while maintaining comparable conditions. |
| The project can be completed within one semester. | Develop and test the core gameplay loop before adding further features. | Reduce the size of the game world and simplify optional interface elements. |

### Semester-2 implementation plan

| Period | Planned activities | Expected result |
|---|---|---|
| Weeks 1–2 | Learn Python more, investigate LLM options, and test the proposed technologies. | Initial technology choices and feasibility results. |
| Weeks 3–4 | Design the world-state model and implement game rules and action validation. | A basic playable adventure without LLM integration. |
| Weeks 5–6 | Develop the Streamlit interface and SQLite save/load functionality. | Interactive gameplay with persistent game progress. |
| Weeks 7–8 | Integrate the selected LLM and implement narrative generation and error handling. | A working AI-powered text adventure. |
| Weeks 9–10 | Implement both context-management approaches and investigate contradiction detection. | Two approaches ready for evaluation. |
| Weeks 11–12 | Test game functionality and compare consistency, token usage, and scalability. | Evaluation results and identified limitations. |
| Weeks 13–14 | Fix remaining problems, improve the application, and update documentation. | A tested minimum viable product. |
