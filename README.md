# tiny-world-energy

> Power grid operator dashboard as a navigable 3D world.

## Concept

Power plants, substations, transmission lines, and consumer zones are cells on a grid. Real-time generation vs demand drives terrain state. Agents can dispatch virtual generation, reroute power, and manage load â€” the world is both a monitoring dashboard and a control interface.

## Data Sources

- **Demo mode:** Built-in simulated grid with configurable variance
- **Real data:**
  - [EIA Open Data](https://www.eia.gov/electricity/data/browser/) â€” US generation mix
  - [Entso-e](https://www.entsoe.eu/) â€” European grid data (requires registration)
  - [PJM](https://www.pjm.com/) â€” US regional grid (free account)
  - Custom: any REST endpoint returning generation/demand JSON

## Node Schema

```json
{
  "id": "plant-coal-maryville",
  "name": "Maryville Coal Plant",
  "type": "generation",
  "fuel": "coal",
  "capacity_mw": 800,
  "current_output_mw": 620,
  "status": "online",
  "lat": 39.6,
  "lng": -94.8,
  "cost_per_mwh": 45.00,
  "carbon_kg_per_mwh": 820
}
```

```json
{
  "id": "substation-midwest-01",
  "name": "Midwest Substation Alpha",
  "type": "substation",
  "demand_mw": 450,
  "capacity_mw": 600,
  "status": "operational",
  "lat": 39.1,
  "lng": -94.5
}
```

## Terrain Mapping

| Energy State | Tile / Terrain |
|---|---|
| Solar generating | Bright sun tile, wheat/crop growing |
| Wind generating | Tree tiles swaying intensely |
| Hydro generating | Water flowing (animated) |
| Nuclear generating | Stone with blue glow (stable) |
| Coal/gas firing | Lava (active combustion) intensity scales with output |
| Offline plant | Dark stone, no animation |
| Low supply vs demand | Raised terrain, stress indicator |
| Demand zone (consumer) | Crops (consuming, growing with demand) |
| Blackout zone | Dark water (everything off) |
| Grid overload | Lava spreading from substation |
| Surplus | Full water reservoir, overflow particles |

## Core Components

```
tiny-world-energy/
â”œâ”€â”€ index.html
â”œâ”€â”€ src/
â”‚   â”œâ”€â”€ grid-sim.js          # Power flow simulation engine
â”‚   â”œâ”€â”€ dispatch.js          # Merit-order dispatch + agent dispatch logic
â”‚   â”œâ”€â”€ data-import.js       # EIA / Entso-e / PJM adapters
â”‚   â”œâ”€â”€ world-sync.js         # tiny-world-builder adapter
â”‚   â”œâ”€â”€ alert-engine.js       # Overload, outage, threshold alerts
â”‚   â””â”€â”€ carbon-calc.js        # CO2 intensity per MWh over time
â”œâ”€â”€ data/
â”‚   â”œâ”€â”€ demo-grid.json        # 5 plants, 3 substations, demo transmission lines
â”‚   â”œâ”€â”€ fuel-config.json      # Per-fuel-type visuals, costs, emissions
â”‚   â””â”€â”€ transmission-lines.json
â”œâ”€â”€ integrations/
â”‚   â”œâ”€â”€ eia.js               # EIA Open Data adapter
â”‚   â””â”€â”€ entsoe.js            # Entso-e adapter
â”œâ”€â”€ README.md
â””â”€â”€ package.json
```

## Getting Started

```bash
npm install
npm run dev
```

Default loads `data/demo-grid.json` â€” 5 plants across fuel types, 3 demand zones, transmission lines as bridges. Watch the grid run in demo mode with simulated demand curves.

### Run with real EIA data (US only)

```bash
# Get a free EIA API key: https://www.eia.gov/applyforapi/
export EIA_API_KEY=your_key_here

node src/data-import.js --source eia --fuel-type all
node src/grid-sim.js --scenario data/eia-generation.json --refresh 300
```

`--refresh 300` = update every 5 minutes from EIA.

## Dispatch Simulation

The dispatch engine follows merit order â€” cheapest plants run first, expensive peakers last:

```js
// Run a dispatch cycle
const dispatch = runDispatch({
  demand_mw: 4500,
  plants: plantsFromWorld(),
  reserve_mw: 200
});
// dispatch = { schedule: [{plantId, mw, cost}], total_cost, carbon_kg }
```

Simulate a plant going offline:

```bash
node src/dispatch.js --offline plant-coal-maryville --demand 4500
```

Watch the grid react: remaining coal plants increase output, gas peakers spin up, prices rise, lava spreads on the grid map.

## Agent Tools

Install [tiny-world-builder-agentkit](https://github.com/fuleinist/tiny-world-builder-agentkit):

```bash
npm install @fuleinist/tiny-world-builder-agentkit
```

Tools:

```json
{
  "name": "get_grid_state",
  "parameters": { "properties": {} }
}
```

```json
{
  "name": "dispatch_plant",
  "parameters": {
    "properties": {
      "plant_id": { "type": "string" },
      "mw": { "type": "number" }
    },
    "required": ["plant_id", "mw"]
  }
}
```

```json
{
  "name": "simulate_outage",
  "parameters": {
    "properties": {
      "plant_id": { "type": "string" },
      "duration_hours": { "type": "number" }
    },
    "required": ["plant_id", "duration_hours"]
  }
}
```

```json
{
  "name": "get_dispatch_order",
  "parameters": {
    "properties": {
      "demand_mw": { "type": "number" }
    },
    "required": ["demand_mw"]
  }
}
```

```json
{
  "name": "get_carbon_intensity",
  "parameters": {
    "properties": {
      "region": { "type": "string" }
    }
  }
}
```

## Carbon Intensity Layer

Toggle the CO2 overlay. Each cell shows grams CO2/kWh for the energy currently flowing through it:

- Green: < 50 g/kWh (wind/solar/hydro)
- Yellow: 50â€“200 g/kWh (nuclear, some gas)
- Orange: 200â€“400 g/kWh (gas)
- Red: > 400 g/kWh (coal)

Historical carbon intensity plays as an animation over time â€” watch the grid decarbonize as solar peaks midday.

## Alert Engine

Alerts defined in `data/alerts.json`:

```json
{
  "alerts": [
    {
      "condition": "demand_mw > capacity_mw * 0.95",
      "severity": "warning",
      "message": "Grid operating above 95% capacity"
    },
    {
      "condition": "outage_count > 2",
      "severity": "critical",
      "message": "Multiple plants offline â€” rolling blackout risk"
    },
    {
      "condition": "carbon_gkwh > 500",
      "severity": "info",
      "message": "Grid carbon intensity elevated"
    }
  ]
}
```

## TODO

- [ ] Transmission line capacity + congestion modeling
- [ ] Renewable curtailment simulation (surplus electricity, battery charging)
- [ ] Real-time LMP (locational marginal price) per substation cell
- [ ] Day-ahead vs real-time market comparison
- [ ] Electric vehicle charging demand layer
- [ ] Weather correlation: temperature â†’ heating/cooling demand
- [ ] Rotating outage simulation (which zones go dark in sequence)

## License

MIT