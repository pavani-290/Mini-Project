# 🧭 Antigravity Navigator

A full-stack real-time route optimization and Vehicle Routing Problem (VRP) web application built with **Python Flask** (backend) and **HTML/CSS/JavaScript + Leaflet.js** (frontend), featuring **Dijkstra and A\*** pathfinding algorithms for intelligent navigation and delivery route optimization.

---

# 📁 Project Structure

```bash
ui_upgrade_project/
├── requirements.txt                    ← Flask & Werkzeug dependencies
├── run.py                              ← Main application entry point
├── README.md
│
└── app/
    ├── __init__.py                     ← Flask application factory
    ├── routes.py                       ← Main route handlers / APIs
    │
    ├── templates/
    │   └── index.html                  ← Main dashboard UI
    │
    └── static/
        ├── css/
        │   └── style.css               ← Application styling & layout
        │
        └── js/
            └── app.js                  ← Routing logic, analytics & navigation
```

---

# ⚙️ Tech Stack

| Layer       | Technology |
|-------------|------------|
| Backend     | Python 3, Flask 3.0.3 |
| Frontend    | HTML5, CSS3, JavaScript (ES6) |
| Mapping     | Leaflet.js, OpenStreetMap |
| Routing     | Leaflet Routing Machine, OSRM |
| Algorithms  | Dijkstra, A* Search |
| Charts      | Chart.js |
| Icons       | Font Awesome |
| Voice Assist| Web Speech API |

---

# 🧠 Core Routing Logic — Dijkstra & A*

```python
# Example Concept
def dijkstra(graph, start):
    shortest_paths = {start: 0}
    visited = set()

    while len(visited) < len(graph):
        current = min(
            (node for node in shortest_paths if node not in visited),
            key=shortest_paths.get
        )

        visited.add(current)

        for neighbor, weight in graph[current]:
            distance = shortest_paths[current] + weight

            if neighbor not in shortest_paths or distance < shortest_paths[neighbor]:
                shortest_paths[neighbor] = distance
```

### Algorithms & Complexity

| Algorithm | Purpose | Complexity |
|-----------|---------|------------|
| Dijkstra  | Shortest path calculation | O((V + E) log V) |
| A* Search | Faster heuristic-based routing | O(E) average |
| Waypoint Sorting | Stop prioritization | O(n log n) |

---

# 🚦 Core Features

| Feature | Description |
|---------|-------------|
| 🗺️ Interactive Routing | Live map-based route visualization |
| 📍 Waypoint Management | Add, remove, reorder delivery stops |
| 🚛 Vehicle Settings | Select vehicle & route capacity |
| 📊 Live Analytics | Distance, ETA, fuel cost & traffic stats |
| 🧭 Navigation Playback | Animated vehicle movement |
| 🔊 Voice Navigation | Turn-by-turn voice instructions |
| 📋 Directions Panel | Detailed navigation instructions |
| 🌦️ Widgets | Weather, live clock & status indicators |

---

# 🚀 Setup & Run

## Prerequisites

- Python 3.8+
- pip
- Modern web browser

---

## Step 1: Clone Repository

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

---

## Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Step 3: Run Application

```bash
python run.py
```

Application starts at:

```bash
http://localhost:5000
```

---

# 📡 System Functionalities

| Module | Description |
|--------|-------------|
| Route Engine | Computes optimized routes |
| Traffic Analytics | Displays route metrics & delays |
| Navigation Engine | Simulates live vehicle movement |
| Voice Assistant | Provides spoken turn-by-turn guidance |
| Waypoint System | Handles dynamic route stops |
| Vehicle Configurator | Assigns route capacity & vehicle type |

---

# 🖥️ Dashboard Features

- **Interactive Map Dashboard** — Real-time route rendering
- **Vehicle Animation** — Smooth navigation playback
- **Live Route Statistics** — Distance, ETA & fuel cost tracking
- **Waypoint Controls** — Dynamic stop management
- **Algorithm Selection** — Switch between Dijkstra & A*
- **Voice Navigation** — Hands-free guidance system
- **Traffic Monitoring** — Simulated traffic delay updates
- **Analytics Charts** — Auto-refreshing route metrics

---

# 🎨 UI Components

| Component | Purpose |
|-----------|---------|
| Sidebar Panel | Route & vehicle configuration |
| Analytics Panel | Real-time route statistics |
| Directions Panel | Step-by-step instructions |
| Playback Slider | Vehicle movement controls |
| Weather Widget | Displays current weather |
| Status Bar | Active mode & algorithm info |

---

# 🔑 Key Concepts Demonstrated

1. **Graph Algorithms** — Dijkstra & A* implementation
2. **Heuristic Search** — Optimized route discovery
3. **Dynamic Waypoint Handling** — Route modification in real-time
4. **REST-style Flask Architecture** — Modular backend design
5. **Interactive Mapping** — Leaflet.js integration
6. **Real-time Analytics** — Auto-updating dashboard metrics
7. **Browser APIs** — Web Speech API for voice navigation
8. **Frontend-Backend Integration** — Flask serving SPA architecture

---

# 🔭 Future Enhancements

- [ ] Multi-vehicle VRP optimization
- [ ] Database integration for saved routes
- [ ] Real-time traffic API integration
- [ ] User authentication & route history
- [ ] Progressive Web App (PWA) support
- [ ] Mobile responsive optimization

---

# ☁️ Deployment

The application can be deployed on:

- Render
- Railway
- Heroku
- VPS / Cloud Servers

### Production Environment Variable

```bash
FLASK_ENV=production
```

The application binds to:

```bash
0.0.0.0:${PORT}
```

---

# 🛠️ Troubleshooting

| Issue | Solution |
|------|----------|
| Flask app not starting | Ensure Python & Flask are installed |
| Map not loading | Check internet connection for OpenStreetMap tiles |
| Voice navigation not working | Enable browser microphone/audio permissions |
| Routing errors | Verify OSRM routing service availability |
| Charts not updating | Refresh browser & inspect console logs |

---

# 📄 License

No license has been specified yet. Consider adding an MIT License or Apache 2.0 License before publishing publicly.

---

# 🙌 Acknowledgements

- Leaflet.js
- OpenStreetMap
- Leaflet Routing Machine
- OSRM
- Chart.js
- Flask
- Font Awesome
