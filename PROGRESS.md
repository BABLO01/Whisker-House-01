# Whisker House — Development Progress

Developer: Muhammad Usman Channa

## Current build
Stage 1 prototype: playable 3D cutaway family house.

## Implemented
- Single cutaway-style family home with kitchen, living room, bedrooms and visible wall boundaries.
- Black-and-white mouse character.
- Isometric-style third-person camera that follows the mouse.
- Keyboard controls (WASD / arrow keys).
- Mobile virtual joystick and Hide button.
- Five cheese collectibles and score.
- One simple cat patrol/chase behavior.
- Basic catch-and-respawn behavior.
- Mouse-hole exit and win screen.
- Developer credit on title screen.

## Known limitations
- This is a first playable prototype, not a polished final game.
- Three.js is loaded from a CDN, so the first load requires internet access.
- Human family members are represented by simple placeholder shapes; detailed character models and animations are not implemented yet.
- The cat AI and furniture collision are intentionally simple.
- Hide currently makes the mouse undetectable while toggled; hiding spots and contextual stealth are future work.
- Sound, detailed animations, proper touch testing, and PWA/offline caching are not yet implemented.

## Next stage
1. Improve room layout and add more recognizable furniture / props.
2. Add human family NPCs (sleeping child, grandfather watching TV) with simple idle animations.
3. Add dog with scent-based detection.
4. Improve cat AI, hiding spots, and collision boundaries.
5. Add mission progression and Ghost Paws as an optional ability.
6. Add sound, pause/settings, local best score, mobile polish.
7. Add PWA service worker and test GitHub Pages deployment.

## How to continue in a new AI chat
Upload the complete project ZIP and say:
"Continue Whisker House from PROGRESS.md. Preserve the existing working features and implement the next stage without rewriting the project unnecessarily."
