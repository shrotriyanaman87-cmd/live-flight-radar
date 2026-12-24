# Live Flight Radar & ADS-B Telemetry

A real-time browser-based **flight radar dashboard** built with **Leaflet.js** and the **OpenSky Network REST API**. Visualizes live aircraft positions, altitudes (ft), ground speed (knots), and heading over Gujarat & Western India, with an automatic fallback demo mode if the public API is rate-limited.

## Features
- **Interactive Dark Radar Map** powered by Leaflet.js & CartoDB Dark Matter tiles
- **Live OpenSky Network ADS-B Feed** (auto-refreshes every 30 seconds)
- **Rotated Aircraft Markers** aligned to live heading angle
- **Clickable Callsign Sidebar** that smoothly zooms and opens telemetry popups
- **Graceful Fallback Mode** so the dashboard stays functional even when API rate limits apply

## Tech Stack
- HTML5, Tailwind CSS, Vanilla JavaScript, Leaflet.js, OpenSky Network API

## How to Run
Open `index.html` in any modern web browser, or deploy directly via **GitHub Pages**.
