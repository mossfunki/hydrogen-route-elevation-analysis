# Hydrogen Route Elevation Analysis

Compares three alternative driving routes between Oakland, CA and San Jose, CA to determine which is most fuel-efficient for a hydrogen vehicle, once elevation gain is priced into the comparison — not just distance.

## Why distance alone is the wrong metric

The shortest route isn't always the most efficient one for a hydrogen vehicle: climbing costs real fuel. This notebook samples each candidate route at 500m intervals, pulls elevation at every sample point, and converts cumulative climb into an "extra hydrogen required" penalty, then re-ranks the routes on that adjusted basis instead of raw mileage.

## Method

1. Generate three routable paths between fixed origin/destination coordinates via the OpenRouteService API, using waypoints to force distinct road options.
2. Densify each route to points every 500m (projected to EPSG:3310 for accurate metric spacing).
3. Batch-query elevation at every sampled point via the Open-Elevation API.
4. Sum uphill-only elevation gain per route and convert it to an effective-distance penalty (25m of climb ≈ 1 extra mile of flat driving).
5. Model hydrogen consumption per route (base rate of 1 kg per 60 miles, adjusted for the elevation penalty) and rank routes by total hydrogen required, not distance.
6. Visualize each route's grade profile on an interactive Folium map, color-coded by segment steepness, and chart the elevation-driven hydrogen penalty per route.

## Result

For this Oakland–San Jose city pair, the shortest route (Route 1, 40.9 mi) is not the most efficient — the longer Route 2 (48.1 mi) has a better overall efficiency profile than Route 3 despite higher elevation gain, because its distance savings outweigh the climb penalty. Full reasoning is in the notebook's Key Findings section.

## Run

```bash
pip install openrouteservice geopandas matplotlib shapely folium branca pandas numpy requests
```

Get a free API key at [openrouteservice.org](https://openrouteservice.org) and set it in the client cell before running. Origin/destination/waypoint coordinates are configurable at the top of the notebook to analyze a different city pair.

## Status

Exploratory analysis for a single fixed city pair with three predefined route options. Not yet generalized to arbitrary origin/destination pairs, network-wide coverage analysis, or hydrogen station siting — see open items below.

## Possible extensions

- Generalize to arbitrary city pairs / N candidate routes instead of hardcoded waypoints
- Pull real hydrogen station location data (e.g. NREL Alternative Fuels Data Center API) to evaluate refueling feasibility along each route, not just consumption
- Replace the fixed-ratio elevation penalty with a physics-based energy model (mass, drag, regenerative braking on descent)
