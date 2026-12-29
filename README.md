# WHISPERING WOODS — 3D ADVENTURE

A mobile- and desktop-browser 3D exploration game. The website is the first milestone; the Android app will be considered only after the browser version is tested.

## Run the website
Open the deployed GitHub Pages website in a modern browser with an internet connection. The game loads Three.js modules from jsDelivr, so an internet connection is required.

## Controls
- Desktop: WASD / arrow keys to move, click the game and move the mouse to look, Space to jump, E to collect.
- Mobile: use the left joystick to move, drag on the right side of the game to look, and use JUMP / COLLECT.

## Objective
Find all three spirit crystals, then reach the ancient portal.

## Visual systems
- Procedural forest geometry and PBR-style materials
- Planar water reflections
- Emissive crystals and portal with bloom post-processing
- Atmospheric distance fog
- Rain particle system
- Real-time shadows and cinematic tone mapping

## Publish
The GitHub Actions workflow at `.github/workflows/pages.yml` deploys the repository to GitHub Pages. In **Settings → Pages**, select **GitHub Actions** as the source if Pages has not yet been enabled.

## Project stages
1. Browser website and playable game
2. Mobile and desktop testing / bug fixes
3. Android app packaging after the website is stable
