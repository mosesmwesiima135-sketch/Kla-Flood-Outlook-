# Kampala Flood Outlook

**A Spatio-temporal Flood Prediction System for Kampala, Uganda**

MSc GIST research concept, Department of Geomatics and Land Management, Makerere University.

**Live demo:** open `index.html`, or visit the GitHub Pages link for this repository.

> The demo uses **simulated data** to show how the finished system will look and behave. It is not a real forecast.

---

## The idea

This system automatically collects spatial and temporal data on the factors that drive flooding in Kampala. It processes that data, runs a Bayesian spatio-temporal model and publishes a **monthly flood-probability forecast for every parish** on an interactive web map and dashboard. After setup, no manual work is needed each month.

The system is designed as an early-warning tool for **disaster risk reduction (DRR)**.

## What the system does

1. **Collect.** Scheduled scripts pull the flood-driving factors from Google Earth Engine and other sources:
   - **Dynamic factors:** CHIRPS or GPM IMERG rainfall, soil moisture, and seasonal rainfall forecasts (UNMA, ICPAC)
   - **Static factors:** an SRTM DEM for slope, flow accumulation and the topographic wetness index (TWI); Sentinel-2 land cover and impervious surfaces; the drainage network (KCCA, OpenStreetMap); soils; and settlement density
   - **Flood history (the response variable):** KCCA and news records of past floods, plus Sentinel-1 radar flood extents
2. **Process.** Clip every layer to Kampala, align them to parishes or a grid, aggregate to months and compute derived variables such as rainfall anomalies.
3. **Model.** Fit a Bayesian spatio-temporal model in R-INLA, using a BYM2 spatial effect plus a monthly temporal effect.
4. **Predict.** Produce a flood probability for each parish for the coming month, with a 95% credible interval.
5. **Validate.** Compare each forecast with the floods that were observed, track accuracy and refit the model when accuracy drops.
6. **Publish.** Show risk maps, a ranked list of the highest-risk parishes and threshold alerts on a web dashboard.

## Technology stack

| Component | Role |
|---|---|
| **Google Earth Engine** (Python API) | Satellite and climate data retrieval, using noncommercial research access |
| **Python** | Pipeline orchestration and data processing (`earthengine-api`, `rasterio`, `geopandas`, `xarray`) |
| **PostgreSQL + PostGIS** | Spatial database: factors, flood records, predictions and accuracy logs |
| **R + R-INLA** | Bayesian spatio-temporal modelling and prediction |
| **Node.js / Express** | API that serves predictions as GeoJSON |
| **Leaflet / OpenLayers** | Interactive web map and dashboard |
| **GitHub Actions or cron** | Monthly scheduler (free) |
| **Oracle Cloud Always Free VM** | Hosting for the database and web app (free) |
| **QGIS** | Visual checks of inputs and outputs |
| **Git / GitHub** | Version control and portfolio |

## Monthly pipeline

```
Scheduler (1st of every month)
   → Python + Earth Engine   collect
   → Python                  process
   → PostGIS                 store
   → R-INLA                  model and predict
   → R + Python              validate
   → Node.js + Leaflet       publish to the dashboard
```

## Dashboard features (shown in the demo)

- Parish-level flood-probability map, with layers for uncertainty, rainfall and TWI
- Month slider and playback through the year
- Parish detail panel: probability, alert level, credible interval and risk drivers
- Ranked list of the highest-risk parishes
- Year-ahead chart of rainfall against predicted risk

## Known constraints

- **Flood records** are sparse and biased. Data quality limits accuracy more than any piece of software does.
- **Monthly resolution** predicts flood *risk*, not individual flash-flood events, which in Kampala happen over hours.
- **Earth Engine compute quotas:** the free noncommercial tiers have monthly limits.
- **INLA on ARM servers:** test the install early, or run the model on x86 GitHub Actions runners.
- **Commercial use** of the system would require a paid Earth Engine licence.

## Roadmap

- [ ] Register a noncommercial Earth Engine project
- [ ] Assemble and digitise Kampala flood-event records
- [ ] Build the Python data-collection and processing scripts
- [ ] Design the PostGIS schema
- [ ] Fit and validate the R-INLA model
- [ ] Build the Node.js API and the Leaflet dashboard
- [ ] Automate the monthly run with GitHub Actions or cron
- [ ] Deploy to the Oracle Cloud VM

## Author

**Mwesigye Andrew Moses**, GIS and Spatial Data Science
