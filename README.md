 Urban Safety Infrastructure Equity in Manchester — Code and Derived Data

This repository contains code and derived datasets for the manuscript:

**Urban Safety Infrastructure Equity in Manchester: A Data-Driven Assessment Using Street-View Deep Learning and GIS**  
Authors: Yining Wang; Chang Ding (corresponding author)

## What is included
- Code for Google Street View (GSV) sampling, data processing, and aggregation.
- YOLOv8-related scripts/configurations used for object detection (CCTV, street lights, traffic signals, fire hydrants).
- Derived outputs used in the GIS analyses (e.g., georeferenced detection layers, bounding-box coordinates/confidence tables, and summary statistics).
- Documentation on how to reproduce key steps of the workflow.

> Note: This repository does **not** redistribute any original Google Street View images. GSV imagery is used in accordance with Google’s Terms of Service.

## Data sources (public/third-party)
This study integrates multiple third-party datasets. Please refer to the manuscript for detailed citations and preprocessing steps.

- UK Police open data (crime incidents): https://data.police.uk  
- UK Department for Transport road safety data (traffic accidents): https://data.gov.uk/dataset/road-accidents-safety-data  
- English Indices of Deprivation 2019 (IMD): https://www.gov.uk/government/statistics/english-indices-of-deprivation-2019  
- Greater Manchester Fire and Rescue Service (fire incidents): obtained via FOI request (subject to provider permissions)  
- Google Street View imagery: accessed via the Google Street View API under Google’s Terms of Service (not redistributed)

## Repository structure (suggested)
- `code/` — Python scripts and notebooks
- `configs/` — YOLOv8 configs and parameter settings
- `data/derived/` — derived outputs (no raw GSV images)
- `results/` — aggregated tables and exported layers used in figures (optional)
- `docs/` — additional documentation

## Reproducibility and planned archival DOI
A citable, archived release (with DOI) will be created via **Zenodo** upon acceptance of the manuscript. The DOI will be added here and to the manuscript’s Data Availability Statement.

## License
- Code: recommended MIT License (add `LICENSE` if applicable).
- Derived data: please see the manuscript and/or repository notes for reuse conditions and third-party restrictions.
