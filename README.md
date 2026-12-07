#  Coastal Hazard Alert for Anguilla — UKHO ADMIRALTY Challenge

>  **2nd place — UKHO ADMIRALTY Marine Innovation Programme (2021)**

A prototype **multi-hazard early-warning system** for the island of Anguilla (Caribbean), built from **ERA5 reanalysis** data. It combines rainfall, wave height and wind speed into a single gridded alert level (normal / attention / critical) for every grid point and every hour, ready to be loaded into a GIS (e.g. QGIS) for coastal inundation risk mapping.

---

##  The problem

Small island states like Anguilla are highly exposed to coastal flooding driven by heavy rain, high seas and strong winds, often all at the same time. The goal of this challenge was to turn freely available ocean and weather data into a **simple, actionable alert** that decision-makers can read on a map.

##  How it works

```
ERA5 (Copernicus)  ──►  read & inspect  ──►  crop to event window  ──►  regrid to common grid  ──►  threshold rules  ──►  alert NetCDF  ──►  GIS map
  rain · Hs · wind        read_nc.py           crop_nc.py              (scipy interpolation)        alerta.py         alert_*.nc
```

1. **Data acquisition**: hourly ERA5 reanalysis for July 2020 over the Anguilla region (~17.5°N, 63°W):
   - total precipitation (`tp`, converted to mm/h)
   - significant wave height, sea + swell (`swh`, m)
   - 10 m wind components (`u10`, `v10`, converted to wind speed in m/s)
   - mean sea-level pressure (`msl`)
2. **Pre-processing**: a 5-day event window (27–31 Jul 2020, 120 hourly steps) is cut from each file, and the coarser wave grid is interpolated onto the atmospheric grid so that all variables share the same `(time, lat, lon)` grid.
3. **Alert rules**: each variable is compared against two thresholds, and the most severe level wins:

   | Variable | 🟢 0 — Normal | 🟡 1 — Attention | 🔴 2 — Critical |
   |---|---|---|---|
   | Precipitation (mm/h) | < 2 | 2 – 4 | ≥ 4 |
   | Significant wave height (m) | < 1.5 | 1.5 – 3 | ≥ 3 |
   | Wind speed (m/s) | < 12 | 12 – 15 | ≥ 15 |

4. **Output**: a CF-style NetCDF (`alert_202007_5d.nc`) with the alert level for every grid point and hour, which can be loaded directly into QGIS or any NetCDF-aware tool.

## 📁 Repository structure

| File | What it does |
|---|---|
| `read_nc.py` | Reads the ERA5 NetCDF files and extracts time series at the point of interest |
| `read_mtpr.py` | Opens multiple ERA5 precipitation files with **xarray** and plots maps and point series |
| `merging.py` | Merges many ERA5 wave files into a single NetCDF with **xarray** |
| `read_grib.py` | Experiments reading ERA5 in GRIB format (`cfgrib` / `eccodes`) |
| `crop_nc.py` | Cuts the 5-day event window and regrids the wave data onto the common grid |
| `alerta.py` | Applies the threshold rules and writes the alert NetCDF |
| `make_nc.py` | Builds a small synthetic alert NetCDF used to prototype the GIS layer |
| `era5_202007_*.nc` | ERA5 input data (full month and 5-day window) |
| `alert_202007_5d.nc` | Final alert output |

##  Tech stack

Python · NumPy · xarray · netCDF4 · SciPy · Matplotlib · Cartopy · cfgrib / ecCodes · ERA5 (Copernicus Climate Data Store) · QGIS

## ▶️ Running it

```bash
pip install numpy scipy matplotlib netCDF4 xarray cartopy cfgrib

python crop_nc.py   # cut the 5-day window and regrid
python alerta.py    # compute the alert and save alert_202007_5d.nc
```

##  Possible next steps

- Swap fixed thresholds for local, return-period-based thresholds
- Add storm surge and tide data to better capture coastal inundation
- Run operationally on forecast data (e.g. ECMWF / GFS) instead of reanalysis
- Publish the alert as an interactive web map

## 👥 Team

- **Renata Grassi**: oceanographer (M.Sc.) · [GitHub](https://github.com/RenataGrassi) · [LinkedIn](https://www.linkedin.com/in/renata-grassi)
- **Felipe Santos**: [GitHub](https://github.com/felipems11)
- **Ana Carolina Cupollilo**: oceanographer (M.Sc.)

---

*Data: ERA5 hourly reanalysis, Copernicus Climate Change Service (C3S). Contains modified Copernicus Climate Change Service information, 2021.*
