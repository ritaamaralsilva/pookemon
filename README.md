
# Pookémon RPG — Kanto Console Edition

A Java-based, turn-based RPG inspired by the Pokémon universe, built entirely from scratch as a command-line game.

The project explores how object-oriented programming principles can be applied to a game engine, combining entity management, polymorphic item systems, turn-based combat, character progression, branching game paths, and asynchronous audio playback.

Rather than implementing a simple sequence of battles, the goal was to build a modular game system with interconnected mechanics, persistent game state, multiple progression paths, and distinct endings.

## Project Overview

Pookémon is built around a central game loop that coordinates exploration, combat, inventory management, character progression, shops, and recovery systems.

The architecture separates game logic, entities, and items into independent packages, making individual mechanics easier to maintain and extend.

### Architecture Overview

```mermaid
flowchart TD
    Main["Main Entry Point"] --> Game["Game Engine"]

    subgraph GameLayer["Game Layer"]
        Game --> Exploration["Exploration & Game Flow"]
        Game --> Combat["Turn-Based Combat"]
        Game --> Shop["Pooké Shop"]
        Game --> Center["Pooké Center"]
        Game --> Audio["Audio Manager"]
    end

    subgraph EntityLayer["Entity Layer"]
        Trainer["Trainer"]
        Pokemon["Pokemon Base Class"]
        Pokemon --> Species["Species & Evolutions"]
    end

    subgraph ItemLayer["Item Layer"]
        TrainerItem["TrainerItem (Abstract)"]
        TrainerItem --> Potion["Potion"]
        TrainerItem --> Consumable["Consumable"]
        TrainerItem --> BattleItem["BattleConsumable"]
    end

    Exploration --> Trainer
    Combat --> Trainer
    Combat --> Pokemon
    Combat --> TrainerItem
    Shop --> TrainerItem
    Center --> Pokemon
    Audio -.->|Background Threads| Game
```

---

## Core Features

### Turn-Based Combat System

A dynamic battle engine that manages combat flow, player actions, opponent decisions, and state changes.

- **Speed-based turn priority:** Determines action order using Pokémon speed attributes.
- **Damage calculation:** Processes attacks based on entity attributes.
- **PP management:** Tracks move usage and available resources.
- **Opponent AI:** Uses randomized decision-making to select attacks, including special moves.
- **Item-based actions:** Using an item consumes the player's turn, allowing the opponent to respond.
- **Battle state management:** Handles HP changes, healing, defeat conditions, and battle progression.

### Object-Oriented Entity Model

The game uses an object-oriented domain model to represent trainers, Pokémon, species, and their attributes.

- **Encapsulation:** Keeps entity state and related operations within their respective classes.
- **Inheritance:** Uses a shared Pokémon superclass to represent different species.
- **Polymorphism:** Allows different Pokémon types and item implementations to share common interfaces and behavior.
- **Evolution system:** Supports species progression through dynamically updated Pokémon instances.

### Polymorphic Inventory System

An extensible item architecture built around an abstract `TrainerItem` class.

Different item types implement their own behavior while sharing a common abstraction:

- **Potions:** Restore Pokémon HP.
- **Consumables:** Provide general item functionality.
- **Battle consumables:** Apply effects within the combat system.

This approach separates item-specific behavior from the core game engine and makes it easier to introduce new item types.

### Character Progression & Evolution

A progression system that tracks experience, levels, and attribute growth.

- Experience points awarded through gameplay.
- Level-up calculations and proportional attribute increases.
- Evolution paths based on progression conditions.
- Dynamic replacement of Pokémon instances during evolution.

### Multiple Endings & Branching Progression

The game includes multiple progression routes with independent victory and defeat conditions.

| Ending | Unlock Condition |
|---|---|
| **Kanto League Victory** | Defeat all eight Gym Leaders in the Kanto region. |
| **Indigo Plateau Victory** | Follow the alternative exploration route through the Secret Cave, capture Mew, and defeat Trainer Blue. |
| **Mewtwo Challenge** | Discover the Secret Cave and complete the alternative route leading to the legendary Pokémon Mewtwo. |
| **Game Over** | The player's main Pokémon reaches 0 HP with no available revival options. |

These routes introduce alternative objectives and encourage exploration beyond the standard progression path.

### Asynchronous Audio System

An integrated audio module that plays sound effects and background music during gameplay.

- Background audio playback using Java threads.
- Digital audio resources for sound effects and thematic music.
- Audio events synchronized with game interactions.
- Separation of audio playback from the main game execution flow.

### Input Validation & Console Interface

The game includes a console-based interface with ANSI color formatting and input validation.

- Colored terminal output for improved readability.
- Input handling and exception management using `try-catch`.
- Handling of invalid user input through exceptions such as `InputMismatchException`.
- Separation of console presentation utilities from core game logic.

---

## Technical Stack & Concepts

| Category | Technologies & Concepts |
|---|---|
| Programming Language | Java |
| Programming Paradigm | Object-Oriented Programming |
| OOP Principles | Encapsulation, Inheritance, Polymorphism |
| Architecture | Modular, package-based architecture |
| Game Mechanics | Turn-based combat, state management, progression systems |
| Concurrency | Java Threads |
| Error Handling | Exception Handling |
| Interface | Command-Line Interface (CLI), ANSI Console Formatting |
| Audio | Digital Audio Playback |

---

## Project Structure

```text
pookemon/
├── src/
│   ├── game/
│   │   ├── Game Engine
│   │   ├── Controllers
│   │   ├── Utilities
│   │   └── Audio Management
│   │
│   ├── entities/
│   │   ├── Pokemon (Base Class)
│   │   ├── Pokemon Species
│   │   └── Trainer
│   │
│   └── items/
│       ├── TrainerItem (Abstract Class)
│       ├── Potion
│       ├── Consumable
│       └── BattleConsumable
│
├── resources/
│   ├── art/       # ASCII artwork
│   └── audio/     # Sound effects and background music
│
└── LICENSE
```

---

## Getting Started

### Prerequisites

- Java Development Kit (JDK)
- Terminal or command-line environment

### 1. Clone the Repository

```bash
git clone https://github.com/ritaamaralsilva/pookemon.git
cd pookemon
```

### 2. Compile the Project

Compile all Java source files into the `bin` directory:

```bash
mkdir -p bin
javac -d bin $(find src -name "*.java")
```

### 3. Run the Game

```bash
java -cp bin game.Main
```

---

## License & Disclaimer

This project is licensed under the [MIT License](LICENSE).

**Legal Notice:** Pokémon and all associated names, characters, and trademarks are the property of Nintendo, Game Freak, and The Pokémon Company. This is an independent, non-commercial project developed for educational purposes. The MIT License applies exclusively to the original code developed for this repository and does not grant rights to third-party intellectual property or assets.

---

### Developed by Rita Silva

