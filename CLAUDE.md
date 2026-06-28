# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands
- **Run Game**: Open `index.html` in any modern web browser.

## Architecture & Structure
The project is a self-contained 2D top-down shooter implemented in a single `index.html` file.

### Core Systems
- **Game Loop**: Driven by `requestAnimationFrame` at approximately 60fps.
- **State Machine**: Manages game flow via three states: `MENU`, `PLAYING`, and `GAMEOVER`.
- **Entity System**: Uses a class hierarchy starting from a base `Entity` class:
    - `Player`: Handles movement (normalized vectors), rotation (towards mouse), and procedural bobbing animation.
    - `Enemy`: Simple AI that steers towards the player.
    - `Bullet`: Linear projectiles with owner tracking.
    - `Particle`: Short-lived visual effects for explosions.
- **Input Handling**: Tracks keyboard state for movement and mouse state for aiming/shooting.
- **Level Management**: Wave-based system that increases enemy count and difficulty (speed/health) per wave.
- **Rendering**: Uses HTML5 Canvas. A "retro" pixelated look is achieved by rendering to a fixed internal resolution (640x360) and scaling via CSS `image-rendering: pixelated`.

## Git Flow
- **Commit Messages**: Use clean, descriptive messages in the imperative mood (e.g., "Add particle system", "Fix player movement").
- **Frequency**: Commit frequently to maintain a granular history.
- **Sync**: Push changes to the remote repository after each logical set of changes to ensure backups.
