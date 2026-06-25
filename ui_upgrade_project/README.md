# Antigravity Navigator

Real-Time Routing & VRP Engine with full UI.

## Features
- Live map routing with Leaflet + OpenStreetMap
- Waypoint management (add, remove, reorder)
- Visual vehicle animation along route
- Voice turn-by-turn navigation (Web Speech API)
- Playback slider / seek
- Live analytics chart (Chart.js)
- Turn-by-turn directions panel
- Real-time clock & weather display
- Status bar with algorithm/mode/vehicle info

## Run locally
```bash
pip install -r requirements.txt
python run.py
```
Then open http://localhost:5000

## Deploy (e.g. Render / Railway / Heroku)
Set environment variable:
  FLASK_ENV=production

The app binds to 0.0.0.0:PORT (PORT env var, default 5000).
