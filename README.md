# Transit DE Tools

A VS Code extension that processes Bangkok public transit data (GTFS), converts it to GeoJSON, and displays stops, routes and live vehicle positions on an interactive map.
learning project I built as a  to practice ETL with real public transit data.
## Features

- **GTFS to GeoJSON pipeline:** parses `stops.txt` and `shapes.txt`, skips rows whose coordinates cannot be parsed, and exports `stops.geojson` and `routes.geojson`
- **Interactive map:** shows stops and route lines on a Leaflet map, with a route filter
- **Stop density heatmap:** highlights areas with many or few stops
- **Live vehicle tracking:** subscribes to the MQTT topic `bangkok/transit/gps` and moves vehicle markers as messages arrive
- **Path finding:** finds the shortest path between two points over a graph of stops within 500 m of each other (NetworkX)

## Tech Stack

TypeScript, VS Code Extension API, Python, NetworkX, Leaflet, MQTT, Webpack

## How It Works

```
GTFS files (data/gtfs) ──> validate_gtfs.py ──> stops.geojson, routes.geojson
          │
          ├──> extension.ts ──> Leaflet map <── MQTT vehicle positions
          │
          └──> route_engine.py (NetworkX) ──> path drawn on the map
```

## Getting Started

### 1. Add the data

The GTFS files are not included in this repository. Place them here:

```
data/gtfs/
├── stops.txt
├── routes.txt
├── trips.txt
└── shapes.txt
```

### 2. Install dependencies

```bash
npm install
python3 -m venv .venv
source .venv/bin/activate
pip install networkx
```

### 3. Run

1. Open the project in VS Code and press `F5`
2. In the new window, click the **Transit DE Tools** icon in the Activity Bar
3. Choose **Open Live Stream & GTFS Map** or **Run Airflow ETL Pipeline**

### Sending a test vehicle position

Publish a message like this to `bangkok/transit/gps` on `broker.emqx.io`:

```json
{ "vehicleId": "BUS-01", "lat": 13.7563, "lng": 100.5018 }
```

## Known Limitations

- The pipeline command runs a Python script directly. It does not use Apache Airflow yet, despite the command name.
- Path finding uses walking links between nearby stops only. It does not use bus or train schedules yet.
- CSV parsing does not support commas inside quoted fields.
- Live tracking uses a public MQTT broker, so the data is for testing only.
