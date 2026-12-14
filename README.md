# gtag-fangame

Static WebXR / Three.js Gorilla Tag-style fangame. Zero build step, deploys to Cloudflare Pages.

## Files

- index.html: page shell and Three.js import map (Three.js r160 from unpkg)
- styles.css: HUD and crosshair styles
- game.js: scene, forest map, arm swinging locomotion, collisions, desktop and VR controls

## Controls

Desktop: click the page to lock the mouse, WASD to move, mouse to look, Space to jump.

VR: press the VR button. Grip and push against the ground or a block to move. Release to launch yourself. Left thumbstick moves you.

## Deploy to Cloudflare Pages

1. In the Cloudflare dashboard, go to Workers and Pages, then Create, then Pages, then Connect to Git.
2. Select the highitsari/gtag-fangame repository.
3. Leave the build command empty and set the build output directory to the repository root (/).
4. Deploy. The site will be served at a pages.dev address.

## Local preview

Any static server works, for example: python3 -m http.server 8000, then open http://localhost:8000. WebXR needs HTTPS or localhost, and a headset to use VR mode.
