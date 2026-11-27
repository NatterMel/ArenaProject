
# ArenaProject

A multiplayer first-person arena shooter developed in **C++ using Unreal Engine 5.3**. The project expands on Unreal Engine's first-person template with custom weapons, portal mechanics, pickups, and multiplayer gameplay systems.

## Features

### Multiplayer Gameplay
- Network-replicated player characters and gameplay state.
- Player health and damage handling.
- Player death and respawning.
- Multiplayer weapon handling and player state synchronization.

### Weapons

The project includes several weapon implementations, each with its own firing and ammunition mechanics:

- **Rifle** – Hitscan weapon using line traces, featuring headshot damage.
- **Shotgun** – Fires multiple projectiles using spread-based line traces.
- **Rocket Launcher** – Fires explosive projectiles that deal radial damage.
- **Portal Gun** – Fires blue and orange portal projectiles that allow players to create portals on suitable surfaces.

Weapons support picking up, equipping, switching, reloading, and ammunition management.

### Portal Mechanics
- Blue and orange portals can be placed on suitable surfaces.
- Linked portals allow players and projectiles to travel between them.
- Portal cameras and scene capture components provide a view through connected portals.
- Collision handling manages portal interactions.

### Pickups and Spawning
- Weapon pickups activated through player collision.
- Configurable weapon spawners.
- Automatic weapon respawning after pickups are collected.
- Portal-related weapon spawning.

### Player Systems
- First-person character with camera and weapon meshes.
- Enhanced Input integration.
- Health and ammunition management.
- HUD and player interface elements.

## Technologies

| Technology | Purpose |
|---|---|
| C++ | Gameplay programming |
| Unreal Engine 5.3 | Game engine |
| Enhanced Input | Input management |
| UMG | User interface |
| Unreal Networking | Multiplayer and replication |

## Project Structure

```text
ArenaProject/
├── Config/
├── Content/
├── Source/
│   └── MultiplayerProject/
│       ├── MultiplayerProjectCharacter.*
│       ├── MultiplayerProjectGameMode.*
│       ├── TP_*             # Weapon and pickup components
│       ├── *Portal*         # Portal actors and projectiles
│       ├── *Projectile*     # Projectile actors
│       └── Spawners.*       # Weapon spawning systems
└── MultiplayerProject.uproject
```

## Requirements

- Unreal Engine 5.3
- Visual Studio 2022 with C++ game development components (Windows).
- Git.

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/NatterMel/ArenaProject.git
   ```

2. Open `MultiplayerProject.uproject` using Unreal Engine 5.3.
3. Allow Unreal Engine to generate project files and compile the C++ modules if prompted.
4. Open the project in Unreal Editor.
5. Select a map and press **Play** to start playing.

## Controls

Input is configured through Unreal Engine Enhanced Input assets. Key bindings can be checked and modified through the project's Input Actions and Input Mapping Contexts.

## Development

The main C++ gameplay module is `MultiplayerProject`. It contains the player character, game mode, weapon components, projectiles, portals, pickups, and spawning systems.

Gameplay assets, including meshes, materials, animations, maps, and UI widgets, are stored in the Unreal Engine `Content` directory.

## License

This project was developed for academic purposes.
```
