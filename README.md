# rs-coast-wind-hydro-monitoring
# Orbital Monitoring of Flood Dynamics and Land Cover Around Wind Farms in Southern Brazil

Geospatial data science pipeline combining **Google Earth Engine (`geemap`)** and **`GeoPandas`** to assess surface water expansion during extreme weather events and characterize land use/land cover (LULC) around wind power hubs on the Northern Coast of Rio Grande do Sul, Brazil.

## Study Context & Objectives
The Coastal Plain of Rio Grande do Sul concentrates major wind power complexes alongside sensitive lagoon systems (such as *Lagoa dos Barros*). During extreme rainfall events—such as the historic May 2024 floods—persistent cloud cover severely limits optical remote sensing. 

This repository implements a reproducible Python workflow to:
1. **Overcome cloud obstruction** by comparing optical imagery (**Sentinel-2 + Cloud Score+**) against C-band Synthetic Aperture Radar (**Sentinel-1 GRD**).
2. **Quantify surface water expansion** around wind power infrastructure between a baseline period (May 2021) and an extreme flood event (May 2024).
3. **Characterize surrounding terrain roughness and land cover** within 5 km buffers of major wind hubs (**Osório, Tramandaí, and Palmares do Sul**) using **MapBiomas (30 m)** data.

## Tech Stack
* **Cloud Remote Sensing:** Google Earth Engine Python API (`ee`), `geemap`
* **Vector Processing:** `GeoPandas`, `Shapely` (metric projections in SIRGAS 2000 / UTM Zone 22S — `EPSG:31982`)
* **Data Analysis & Visualization:** `Pandas`, `Matplotlib`

## Key Results

### 1. SAR Flood Detection — Osório Wind Complex (10 km Buffer)
Using Sentinel-1 `VV` polarization backscatter thresholding (`VV < -16 dB`), surface water extent was mapped without cloud interference:
* **May 2021 (Baseline):** `55.22 km²`
* **May 2024 (Extreme Event):** `64.86 km²`
* **Net Water Expansion:** **`+9.64 km²` (`+17.5%`)**, capturing lagoon overflow and lowland saturation surrounding wind farm access areas.

### 2. Multi-Hub Zonal Statistics (5 km Radius — May 2024)
| Wind Power Hub | Latitude | Longitude | May 2024 Water Surface (`km²`) |
| :--- | :---: | :---: | :---: |
| **Osório** | -29.91 | -50.27 | `5.86` |
| **Palmares do Sul** | -30.26 | -50.51 | `27.57` |
| **Tramandaí** | -29.98 | -50.15 | `33.30`* |

![Monitoramento SAR Sentinel-1 — Polo Osório](mapa_agua_osorio.png)
![Uso e ocupacao do solo - Mapbiomas](uso_solo_mapbiomas.png)


*\*Note: Circular coastal buffers at Tramandaí partially intersect the Atlantic Ocean; continental clipping with IBGE boundaries is planned for the next iteration.*

## Repository Structure
* `notebooks/`: End-to-end Google Colab notebook with commented geospatial workflows.
* `data/`: Exported zonal statistics tables (`.csv`) for water surface and MapBiomas LULC classes.
* `figures/`: Static cartographic outputs and land-cover distribution charts.
