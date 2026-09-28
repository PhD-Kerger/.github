# Research in Smart Cities with AI: Public Sharing Systems 🚗🚲

Welcome to the GitHub repository for my PhD research on **Smart Cities** with a focus on **AI-driven Public Sharing Systems** at the Chair of Artificial Intelligence at the University of Mannheim.

This repository contains code, data, and research related to optimizing and analyzing public sharing systems in the context of smart cities. The project leverages machine learning, optimization algorithms, and data analysis to improve public transportation, bike-sharing, and other shared resources within urban environments.

## Research Focus 🎯

The main objective of my research is to explore how AI technologies can enhance the efficiency, sustainability, and accessibility of public sharing systems. This includes:

- **Public Bike-Sharing Networks**
- **Traffic Analysis**
- **Demand Prediction**
- **Infrastructure Optimization**
- **User Behavior Analysis**

## Key Repositories 🔑

Here are the repositories related to my research:

### Infrastructure, Data Collection & Data Processing

#### [Main](https://github.com/PhD-Kerger/main) | [[Conference Paper](https://aetransport.org/private/downloads/USqXsLXbFkzQ7d1zULjCo7p33Hc/2026-9317%20HARMONIZING_PUBLIC_MICROMOBILITY_DATA.pdf)]
Main Repository to setup development containers such as the TimescaleDB, OSRM, Kepler.gl, and Grafana instances. Further contains data loading and dumping scripts.

#### [GBFS-Go-Adapter](https://github.com/PhD-Kerger/gbfs-go-adapter) | [[Conference Paper](https://aetransport.org/private/downloads/USqXsLXbFkzQ7d1zULjCo7p33Hc/2026-9317%20HARMONIZING_PUBLIC_MICROMOBILITY_DATA.pdf)]
JSON Schema definitions and Go language bindings for the General Bikeshare Feed Specification (GBFS).

#### [GBFS-Data-Collector](https://github.com/PhD-Kerger/gbfs-collector) | [[Conference Paper](https://aetransport.org/private/downloads/USqXsLXbFkzQ7d1zULjCo7p33Hc/2026-9317%20HARMONIZING_PUBLIC_MICROMOBILITY_DATA.pdf)]
Data collection tool for gathering GBFS data from public bike-sharing systems into Parquet files.

#### [Nextbike-Data-Collector](https://github.com/PhD-Kerger/nextbike-collector) | [[Conference Paper](https://aetransport.org/private/downloads/USqXsLXbFkzQ7d1zULjCo7p33Hc/2026-9317%20HARMONIZING_PUBLIC_MICROMOBILITY_DATA.pdf)]
Data collection tool for gathering data from Nextbike public bike-sharing systems into Parquet files.

#### [GTFS-Data-Collector](https://github.com/PhD-Kerger/gtfs-collector) | [[Conference Paper](https://aetransport.org/private/downloads/USqXsLXbFkzQ7d1zULjCo7p33Hc/2026-9317%20HARMONIZING_PUBLIC_MICROMOBILITY_DATA.pdf)]
Data collection tool for gathering GTFS data from public transportation systems.

#### [Tier-Parquet-Compactor](https://github.com/PhD-Kerger/tier-parquet-compactor) | [[Conference Paper](https://aetransport.org/private/downloads/USqXsLXbFkzQ7d1zULjCo7p33Hc/2026-9317%20HARMONIZING_PUBLIC_MICROMOBILITY_DATA.pdf)]
Data compaction tool for historical Tier e-scooter sharing system data files.

#### [Mobility-Alerter](https://github.com/PhD-Kerger/mobility-alerter) | [[Conference Paper](https://aetransport.org/private/downloads/USqXsLXbFkzQ7d1zULjCo7p33Hc/2026-9317%20HARMONIZING_PUBLIC_MICROMOBILITY_DATA.pdf)]
A notification system for monitoring public mobility data and alerting on significant events or anomalies with Apprise.

#### [Data Pipelines](https://github.com/PhD-Kerger/data-pipelines) | [[Conference Paper](https://aetransport.org/private/downloads/USqXsLXbFkzQ7d1zULjCo7p33Hc/2026-9317%20HARMONIZING_PUBLIC_MICROMOBILITY_DATA.pdf)]
Data pipelines for processing and transforming collected data into analysis-ready formats.

#### [Virtual Station Discovery & Classifier](https://github.com/PhD-Kerger/virtual-micromobility-station-classifier)
A tool for discovering virtual stations and classifying micromobility locations across different network types (Station-based, Free-floating, or Mixed). 

### Artifical Intelligence

#### [Trip Destination Prediction](https://github.com/PhD-Kerger/trip-destination-prediction) | [[Journal Paper](https://www.sciencedirect.com/science/article/pii/S295010592500049X)]
Machine Learning approach to predict the destination coordinates of vehicles based on GBFS fields with XGBoost multi-target regression.

#### [Temporal-Knowledge-Graph O/D Location Linkage](https://github.com/PhD-Kerger/btg-bikeshare)
Temporal-Knowledge-Graph for Linking Micromobility O/D locations with Urban Context.

#### [Availability Forecasting](https://github.com/PhD-Kerger/availability-forecasting)
Availability Forecasting for Station-Based Bike-Sharing Systems with a GRU-GAT using Transfer Learning.

## Contact 📬

- Email: [daniel.kerger@students.uni-mannheim.de](mailto:daniel.kerger@students.uni-mannheim.de)
- ORCID: [0000-0003-3064-1637](https://orcid.org/0000-0003-3064-1637)
- GitHub: [DanielKerger](https://github.com/DanielKerger)
