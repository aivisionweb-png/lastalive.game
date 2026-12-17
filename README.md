# GALI GALI — World Mode

A browser-based scooter game that streams Google's photorealistic 3D Tiles for real-world locations. Built on the existing repository and served from `index.html`.

## Google Cloud setup

Create a Google Maps Platform project, enable billing, and enable:
- **Map Tiles API** — Photorealistic 3D Tiles
- **Maps JavaScript API** — browser geocoding
- **Geocoding API** — address search support
- **Elevation API** — approximate ground elevation at the selected spawn point

Create a browser API key and restrict it:
- Application restriction: HTTP referrers (your Vercel production domain and localhost for development)
- API restrictions: only the APIs listed above

Open the game, select **KEY**, paste the restricted browser key, and choose **Load Real World**. The key is saved in that browser's local storage; it is not committed to this repository. Do not use an unrestricted server key in the browser.

Google 3D imagery coverage and detail vary by location. Some locations may show less detailed imagery or no photorealistic 3D coverage. Google logo and tile attribution are displayed through CesiumJS credits.

## Controls

- W / ↑: accelerate
- S / ↓: brake / reverse
- A / D or ← / →: steer
- C: switch chase / first-person camera
- Space: horn
- F: create a delivery waypoint
- R: reset scooter
- Esc / P: pause
- Mobile: on-screen steering, gas, brake, horn and job buttons

## Current gameplay scope

- Search a city, neighbourhood, landmark or address.
- Load photorealistic Google 3D Tiles and spawn a scooter at the selected location.
- Free-drive in a local east/north coordinate frame with chase and first-person camera views.
- Create simple waypoint delivery missions.

The current world mode is a free-drive prototype: road snapping, turn-by-turn routing, building collision, pedestrian AI and traffic simulation are not implemented yet. Driving is not constrained to road centerlines. It requires an active internet connection and a properly configured Google Maps Platform key.

## Tech

- CesiumJS for Google Photorealistic 3D Tiles
- Three.js overlay for the scooter model and game camera alignment
- Google Maps JavaScript Geocoder and Elevation service
- Vercel static deployment
