# Battles Ground Basics V-1

A Roblox combat and movement system with animations, UI, and VFX.

## Features
- **Combat System**: Attack, combo chains, and damage mechanics
- **Dash System**: High-speed evasion with cooldown and stamina
- **Animations**: Smooth attack and movement animations
- **UI**: Health bars, stamina, combat feedback
- **VFX**: Particle effects for hits, dashes, and abilities

## Installation
1. Place server scripts in ServerScriptService
2. Place client scripts in StarterPlayer > StarterPlayerScripts
3. Place modules in ReplicatedStorage
4. Ensure animations are in ServerStorage

## File Structure
```
src/
├── client/
│   ├── CombatClient.lua
│   ├── DashClient.lua
│   └── UIManager.lua
├── server/
│   ├── CombatServer.lua
│   ├── DashServer.lua
│   └── PlayerManager.lua
└── shared/
    ├── CombatConfig.lua
    └── Animations.lua
```

## Usage
Scripts automatically initialize when players join. Use keybinds:
- **Left Click**: Attack
- **Space**: Dash
- **E**: Power Attack (when available)
