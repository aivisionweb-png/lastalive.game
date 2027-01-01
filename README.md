# GALI GALI — Real 3D OpenStreetMap World

A browser-based 3D scooter-driving prototype. It downloads real OpenStreetMap road and building geometry around the selected location and builds a simplified 3D street scene with Three.js. The default spawn is New Vasna, Ahmedabad.

## Run

Deploy the repository root as a static site on Vercel. Open the game and press **Enter 3D World**. No Google API key or Google Cloud billing is needed.

## Controls

- W / ↑: accelerate
- S / ↓: brake / reverse
- A / D or ← / →: steer
- C: switch chase / first-person camera
- Space: horn
- F: request a road delivery mission
- R: reset scooter
- Esc / P: pause
- Mobile: on-screen steering, gas, brake, horn and job buttons

## Real-world data

- **OpenStreetMap / Overpass API** supplies nearby road, building footprint and tree data.
- **Nominatim** searches locations.
- **OSRM public demo router** supplies delivery route geometry.
- **OpenStreetMap static map** is shown as a small minimap.
- Attribution: © OpenStreetMap contributors.

The 3D scene uses simplified road ribbons and extruded building footprints; it is not Google photorealistic 3D or a complete digital twin. Coverage depends on OpenStreetMap mapping. Public community services can be rate-limited or temporarily unavailable; internet access is required.

## Current limitations

Free-roam steering is currently unconstrained and is not yet snapped to the road network. Delivery missions follow returned road-route geometry. Vehicle/building collision, traffic AI, pedestrians, detailed vehicle physics and full road markings are not implemented. The first-person camera is a basic rider-height view.


## LAST ALIVE — Battle Royale prototype

A separate playable 3D battle-royale prototype is available at [`/battle-royale.html`](./battle-royale.html). It uses Three.js from a CDN and includes a procedurally generated island, grass/trees/rocks, first-person rifle controls, enemy bots, hit effects, a shrinking safe zone, health/armour/ammo HUD and minimap. The original GALI GALI experience in `index.html` is preserved unchanged.

### Battle Royale controls

- WASD: move; Shift: sprint; Space: jump
- Mouse: aim; left click: fire; R: reload
- Mobile: on-screen joystick, fire, jump and reload controls

This is a single-player prototype with local bot AI, not online multiplayer. The initial prototype is merged to `main` and has a Vercel production deployment; subsequent performance and mobile-control refinements are proposed separately in draft PR #2.

### Prototype QA update

- Foliage and rocks use instanced meshes to reduce draw calls; grass density is tuned down for lighter devices.
- Player collision now checks placed trees, rocks and live bots; bot limbs animate while moving.
- Mobile supports swipe-to-aim, joystick movement, hold-to-fire, jump and reload; ammo reserve updates in the HUD.
- Verified with `node --check` and Playwright Chromium on a local static server: desktop start/canvas/fire/reload and mobile controls/fire/reload passed with no page or console errors.
- Vercel branch preview deployment reached `READY`. The preview has Vercel Deployment Protection, so unauthenticated browser automation is redirected to login; no protection settings were changed.
