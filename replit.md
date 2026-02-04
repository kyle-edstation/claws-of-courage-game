# Claws of Courage - Arcade Game

## Overview
A fast-paced action combat game built with p5.js where players control a tiger fighting waves of monsters in an endless survival challenge.

## Project Structure
```
.
├── index.html          # Main HTML entry point
├── sketch.js           # p5.js game logic (2000+ lines)
├── assets/             # Game assets
│   ├── bg.png          # Background image
│   ├── left.png        # Tiger sprite (facing left)
│   ├── right.png       # Tiger sprite (facing right)
│   ├── monster.png     # Enemy monster sprite
│   ├── boss.png        # Boss enemy sprite
│   ├── punch.mp3       # Punch sound effect
│   └── running.mp3     # Running sound effect
└── package.json        # Node.js dependencies (serve)
```

## Tech Stack
- **Frontend**: Pure JavaScript with p5.js library
- **Graphics**: p5.js for canvas rendering
- **Audio**: p5.sound addon for sound effects
- **Server**: Node.js serve package for static file serving

## Running Locally
The game runs as a static website served on port 5000:
```bash
npx serve -s . -l 5000
```

## Game Features
- Wave-based survival gameplay
- Tiger character with left/right movement
- Jump mechanics with gravity
- Combat system with light/heavy attacks
- Combo system
- Shop system for upgrades
- Health regeneration
- Boss fights

## Controls
- Arrow keys or WASD for movement
- Space for jump
- Attack keys for combat (light/heavy attacks)

## Recent Changes
- 2026-02-04: Initial import and Replit environment setup
