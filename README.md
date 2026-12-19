# AMAC Flood Portal

A full stack web GIS portal for flood risk in the Abuja Municipal Area Council (AMAC), built stage by stage.

## Stage 0
Loads `data/amac_wards.geojson` with `fetch()` and `async/await`, lists ward names and logs the feature count. No map yet.

## Run locally
    python -m http.server 8000
Then open http://localhost:8000