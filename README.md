# City Bus Route Optimiser (DSA II)

**Live Demo (GitHub Pages):** https://kumarbidari.github.io/City-Bus-Route-Optimizer/  
**GitHub Repository:** https://github.com/kumarbidari/City-Bus-Route-Optimizer

A complete BTech Computer Science (Data Structures and Algorithms II) web application that models the **Bengaluru BMTC** bus network as an undirected weighted graph using an **Adjacency List** and compares two from-scratch pathfinding algorithms:

- **Breadth-First Search (BFS):** Finds the route with the **fewest bus stops** (`O(V + E)`).
- **Dijkstra's Algorithm:** Finds the route with the **shortest total distance in kilometres** (`O((V + E) log V)` using a binary min-heap).

> **Deployment Note:** Running `python app.py` locally inside `CODE/` executes the full Python + Flask backend (`graph.py`, `algorithms.py`, `benchmark.py`). Because GitHub Pages serves static assets only, the GitHub Pages deployment automatically runs a static browser adapter (`CODE/static/js/static_adapter.js`) over `CODE/data/bmtc_network.json` via [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml).

## Project Structure

```text
City-Bus-Route-Optimizer/
├── CODE/
│   ├── app.py                  # Flask application & REST API endpoints
│   ├── graph.py                # BusGraph class (Adjacency List representation)
│   ├── algorithms.py           # Manual BFS and Dijkstra implementations
│   ├── bus_data.py             # Bengaluru BMTC GTFS dataset loader
│   ├── benchmark.py            # Multi-trial timing using time.perf_counter()
│   ├── requirements.txt        # Lightweight Python dependencies (Flask, pytest)
│   ├── data/
│   │   └── bmtc_network.json   # Verified BMTC stops, routes & connections (390 stops, 471 edges)
│   ├── scripts/                # GitHub Pages build & document/PPT generation scripts
│   ├── templates/
│   │   └── index.html          # Responsive web UI
│   ├── static/
│   │   ├── css/style.css       # Application styling
│   │   └── js/                 # API client, static adapter, SVG Graph View, Leaflet Map, Chart.js
│   └── tests/
│       ├── test_algorithms.py  # Graph, BFS, Dijkstra, and benchmark unit tests
│       └── test_app.py         # Flask API integration tests
├── DOCUMENT(REPORT)/
│   ├── City_Bus_Route_Optimiser_Report.pdf
│   ├── City_Bus_Route_Optimiser_Report.docx
│   ├── PROJECT_REPORT.md       # 20-section academic project report
│   └── DEMO_AND_VIVA.md        # Live demo script, source walkthrough, and viva Q&A
└── PPT/
    ├── City_Bus_Route_Optimiser_Presentation.pptx
    └── PPT_OUTLINE.md          # Slide-by-slide college presentation deck
```

## Quick Start

1. **Navigate to the code directory:**
   ```powershell
   cd CODE
   ```
2. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```
3. **Run automated tests:**
   ```powershell
   pytest -v
   ```
4. **Start the Flask web server:**
   ```powershell
   python app.py
   ```
5. **Open in browser:**
   Navigate to `http://127.0.0.1:5000`.

## Key Features

- **Home Dashboard:** Graph statistics (`|V|`, `|E|`), BFS vs Dijkstra overview cards, and usage instructions.
- **Route Finder:** Select any start/destination stop, run both algorithms simultaneously, inspect step-by-step traces, and handle same-stop or unreachable destinations.
- **Algorithm Comparison Table:** Side-by-side comparison of objective, route, stops, distance, live measured execution time, and theoretical complexity.
- **Dual Route Visualisation:** Interactive **DSA Graph View (SVG)** (works offline) and **Geographic Map View (Leaflet.js + OpenStreetMap)** with distinct colours for BFS (blue) and Dijkstra (orange).
- **Bus Network Management:** Search stops, add new stops and weighted edges dynamically, inspect the live **Adjacency List**, or reset to the sample dataset.
- **Performance Analysis:** Multi-trial `time.perf_counter()` benchmarking with interactive Chart.js bar and trial-stability charts.

## Dataset Source & Limitations

The included `data/bmtc_network.json` dataset (loaded by `bus_data.py`) was extracted from the public **Vonter/bmtc-gtfs** feed (version `20261204`, sourced from Namma BMTC 2.0 / BMTC open transit information at `https://mybmtc.karnataka.gov.in/english`).

- **Coverage:** Curated **25-route core Bengaluru BMTC trunk network** (`390` unique stops, `471` consecutive stop connections) out of `5,005` routes / `10,171` stops in the full feed so interactive SVG/Map visualisations and dropdowns remain responsive.
- **Distances:** Derived directly from GTFS `stop_times.txt` `shape_dist_traveled` (cumulative shape metres converted to km).
- **Consolidation:** Multiple platform `stop_id`s sharing the exact same canonical BMTC stop name (e.g., `Kempegowda Bus Station(Majestic/KBS)`) are merged into a single transfer vertex.
- **Note:** As documented in `Vonter/bmtc-gtfs`, the upstream Namma BMTC 2.0 feed is unofficial and schedules/timetables may vary from live street operations.

## Team & Contributors

- **Akshay7483** — https://github.com/Akshay7483
- **Abhishek5426** — https://github.com/Abhishek5426
- **kumarbidari** — https://github.com/kumarbidari
- **krishnamurthyu** — https://github.com/krishnamurthyu
