# Whisker House — Deluxe Build

## Current build
- Replaced the first rough prototype with a redesigned cutaway 3D family home.
- Added a proper main menu, mission select, help screen, pause/resume, restart mission, and main-menu navigation.
- Added three missions with separate objectives and a three-life system. Losing all three lives restarts the current mission, not the whole game.
- Added more detailed stylized 3D mouse, cat, dog, grandfather, and two child characters.
- Added room furnishings, door frames/door leaves, baseboards, wall openings, rugs, kitchen counters, TV, beds, windows, night lighting, and ambient dust.
- Added cat vision/chase, dog noise/scent search, and children waking/chasing when approached.
- Added hiding spots, quiet movement, mobile joystick, keyboard controls, score, cheese objectives, and escape condition.

## Important honest limitations
- This is a browser-based Three.js game. It loads Three.js from jsDelivr, so an internet connection is required on first load and during play.
- Characters are custom procedural stylized models, not professionally sculpted photorealistic assets or motion-captured animation.
- Human AI is intentionally simple; the family members are not yet fully animated with complex schedules.
- Sound, voice, full PWA/offline support, save-game persistence, and advanced physics are not included yet.
- Collision uses handcrafted room/furniture boundaries. Test it on desktop and Android and report any remaining clipping spots.

## Controls
- Desktop: WASD / arrow keys to move, Shift to sneak, E or P/Escape to pause/hide (P/Escape pauses; E toggles hiding).
- Mobile: left joystick to move, HIDE button near hiding nooks.
- Three lives per mission. All three lost = retry the same mission.

## Next stage
1. Test and repair any remaining collision gaps / door navigation.
2. Improve character animation and add audible footsteps, TV ambience, cat/dog cues.
3. Add real asset models/textures and better animations.
4. Add saved mission progress and offline/PWA packaging.
