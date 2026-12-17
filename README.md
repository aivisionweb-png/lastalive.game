# GALI GALI — OpenStreetMap World Mode

A browser-based scooter driving game focused on New Vasna, Ahmedabad, with searchable real-world street maps. It runs as a static site from `index.html` and does not need a Google Maps API key or Google Cloud billing.

## Map and services

- **Leaflet** renders the interactive map.
- **OpenStreetMap standard tiles** provide the street map, with visible contributor attribution.
- **Nominatim** provides one-shot place search. The game deliberately does not autocomplete; searches are rate-limited client-side.
- **OSRM public demo router** provides road routes for delivery missions.

These community services are subject to their own usage policies, capacity limits and availability. The standard OSM tile service is not an offline tile download service and must not be bulk-scraped or prefetched. For substantial commercial traffic, use a suitable hosted OSM tile provider and routing/geocoding service.

## Controls

- W / ↑: accelerate
- S / ↓: brake / reverse
- A / D or ← / →: steer during free roam
- C: switch chase map / rider close-up camera
- Space: horn
- F: create a nearby road-route delivery
- R: reset to New Vasna
- Esc / P: pause
- Mobile: on-screen steering, gas, brake, horn and job controls

## Current gameplay scope

- Starts around New Vasna, Ahmedabad (approximate spawn: 23.083792, 72.517408).
- Search a city, area, landmark or address and move the game to that location.
- Free roam uses simple geographic movement over the displayed street map.
- Delivery missions request a drivable road route from OSRM and move the scooter along that route.
- Delivery completion awards ₹80.

The rider camera is a close-up map-follow view with a scooter dashboard overlay, not a photorealistic first-person 3D street view. Free roam is not yet road-snapped; delivery routes follow the returned road geometry. Building collisions, traffic AI, pedestrians and realistic vehicle physics are not implemented.

## Attribution and network

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Geocoding uses [Nominatim](https://nominatim.org/). Routing uses the [OSRM demo server](https://router.project-osrm.org/). An active internet connection is required.
