# Mapping AI's Thirst

Interactive map of AI data centres, water and governance, London to Slough. 3D map built with MapLibre GL JS, in one static file: `web/public/index.html`.

**Live map:** https://mapping-ais-thirst.vercel.app/

## Run it
No build step.
```
cd web/public
python -m http.server 8000    # http://localhost:8000
```
Deploy: `npx vercel --prod` from `web/public`.

The other files in `web/` (React + Leaflet) are an earlier version and are not used by the live map.

## Data pipeline (Python, needs geopandas)
1. `python fetch_data.py` data centres, reservoirs, rivers, water works (OpenStreetMap).
2. `python fetch_more.py` ONS local authority boundaries, OSM residential areas, OSM pumping stations and towers.
3. `python prepare_catchments.py <EA zip>` river catchments (Environment Agency).
4. `python build_web_data.py` cleans everything into `web/public/data`.

## Power and water
The map shows published power (MW), with a source for each figure. For sites with published MW it also shows an **estimated** daily water use: MW x 1,000 x WUE x 24 h. WUE is switchable between 1.4 L/kWh (operator-reported range of 1 to 1.5) and 0.36 L/kWh (US average, 2023), both from IEA *Energy and AI* (2025), footnote 5. Neither value is specific to these sites; actual consumption is not public for any of them.
Add sourced power sizes to `data/dc_power.csv` (`name,mw,basis,confidence,source,url`; basis is `it` or `facility`) and re-run step 4.

## Shared notes and sign-in
Notes are stored in Supabase and shared by all viewers. Viewers can read and add notes; admins can also edit, delete and export them (CSV, GeoJSON).
Admins sign in with a Supabase Auth account, and database row level security enforces edit and delete. The viewer sign-in is a front-end screen only: it does not protect the data.

To use your own Supabase project: run `docs/schema.sql`, add an update policy for the admin like the delete policy, and change `SB` and `KEY` in `web/public/index.html`.

## Data sources
OpenStreetMap contributors (ODbL). Environment Agency and ONS open data (Open Government Licence).
