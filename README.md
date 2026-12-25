# Stubborn Watersheds

This repository contains a list of **1,682 stubborn watersheds** in the contiguous United States (CONUS), identified in the study *The Stubborn Watersheds That Persistently Defy Hydrological Models Across CONUS*.

A watershed is classified as stubborn when its best Nash–Sutcliffe efficiency (NSE) among the available evaluated models is below 0.5. In other words, every available model evaluated for that watershed has NSE < 0.5.

## Data

[Stubborn_Watershed.csv](Stubborn_Watershed.csv) contains one row per USGS stream gauge, with its station ID, location, watershed attributes, best model NSE, and evaluation period.

| Column | Description |
| --- | --- |
| `StaID` | USGS station ID. Read as text to preserve leading zeros. |
| `lat` | Gauge latitude in decimal degrees. |
| `lon` | Gauge longitude in decimal degrees. |
| `reference_class` | Source reference classification: `Ref` (reference) or `Non-ref` (non-reference). |
| `geology` | Dominant geology category. |
| `ecoregion` | Aggregated ecoregion label. |
| `area_km2` | Watershed drainage area in square kilometers. |
| `population_density` | Watershed population density from the source basin attributes. |
| `NSE` | Highest NSE among the available evaluated models for the station. |
| `evaluation_period` | Start and end dates of the reported evaluation record. |
| `best_model_name` | Model associated with the reported highest NSE. |

## Read the station list

Using Python and pandas:

```python
import pandas as pd

watersheds = pd.read_csv("Stubborn_Watershed.csv", dtype={"StaID": str})
station_ids = watersheds["StaID"].tolist()

print(f"Number of stations: {len(station_ids)}")
print(station_ids[:5])
```

When opening the CSV in a spreadsheet, import `StaID` as a text column so IDs such as `01019000` retain their leading zero.

## Interpretation and scope

The classification depends on the models, observations, and evaluation records used in the study. Model availability and evaluation periods vary across stations. The best model listed for each station still has NSE below 0.5; the label does not imply that all possible hydrological models would perform below this threshold.

This repository provides the station list and accompanying attributes. It does not include model simulations, observed streamflow records, or the analysis code used in the study.

## Citation

Please cite the following paper when using this dataset. The paper has been accepted for publication in *Water Resources Research*.

Tran, V. N., Lu, D., Xu, D., Le, P. V. V., Nguyen, T. V., & Ivanov, V. (in press). The Stubborn Watersheds That Persistently Defy Hydrological Models Across CONUS. *Water Resources Research*.

```bibtex
@article{TranEtAlStubbornWatersheds,
  author  = {Tran, Vinh Ngoc and Lu, Dan and Xu, Donghui and Le, Phong V. V. and Nguyen, Tam Van and Ivanov, Valeriy},
  title   = {The Stubborn Watersheds That Persistently Defy Hydrological Models Across {CONUS}},
  journal = {Water Resources Research}
}
```
