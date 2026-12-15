<p align="center"><img src="assets/banner.svg" alt="COVID-19 contact graphs from geolocated mobile-device data" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/status-paper%20code-000000?style=flat-square" alt="status: paper code">
<img src="https://img.shields.io/badge/code-Python%2C%20BigQuery-000000?style=flat-square" alt="code: Python, BigQuery">
<img src="https://img.shields.io/badge/license-MIT-000000?style=flat-square" alt="license: MIT">
</p>

# COVID-19 Contact Graphs

Code for **building and analyzing contact graphs from geolocated mobile-device
data during the COVID-19 pandemic in Colombia**. The pipeline ingests raw,
anonymized device location pings, detects close-proximity _contacts_ between
devices, assembles daily contact graphs for a set of study regions (polygons),
computes network attributes on those graphs, and produces the figures and
intervention analyses used in the accompanying paper.

The whole pipeline is built on **Google BigQuery**; graphs are manipulated
in-memory with [`python-igraph`](https://igraph.org/python/).

## Papers

- Feged-Rivadeneira, González-Casabianca, Parra-Salazar, et al. (2022). Using Big Data and Network Theory to Inform Decision-making on COVID-19 in Bogotá. *Research Square* preprint, not peer reviewed. [doi:10.21203/rs.3.rs-2148358/v1](https://doi.org/10.21203/rs.3.rs-2148358/v1)
- Parra-Salazar et al. The impact evaluation of the Bogotá pedestrianization pilots (contact-network centrality, difference-in-differences against control zones). Under review at the *Journal of Computational Social Science*.

## How it works

A **contact** is defined as two distinct devices observed within **5 meters** and
**≤ 2 minutes** of each other; co-located observations are aggregated into 5-minute
bins. This spatial/temporal join is the scientific core of the pipeline — see the
BigQuery query in
[functions/utils.py:1092-1146](functions/utils.py#L1092-L1146).

The daily build proceeds roughly as follows:

```
 raw device pings (Unacast feed, in BigQuery)
        │
        ▼
 contacts            5 m / 2 min co-location, per province (cod_depto)
        │
        ▼
 hourly transits     device presence inside each study polygon
        │
        ▼
 daily edgelists     one contact graph per polygon per day  (igraph)
        │
        ├── housing / seniority / sizes / paths / movement / distance-to-housing
        │
        ▼
 node & graph attributes   pagerank, personalized pagerank, gini,
        │                  eigenvalues, distance-to-infected, case counts, ...
        ▼
 figures  &  intervention (diff-in-diff) analyses
```

## Repository layout

| Path                                                                 | Role                                                                                                                                                                                                                                                                                                                             |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `config.py`                                                          | GCP project / zone / compute-instance configuration. **Not tracked** — create it from the template in [Setup](#setup).                                                                                                                                                                                                            |
| [excecute_graph_update.py](excecute_graph_update.py)                 | **Entry point** — orchestrates the daily graph-building pipeline (integrity → depto codes → seniority → contacts → transits → edgelists → housing → sizes → paths → movement).                                                                                                                                                   |
| [excecute_attributes_update.py](excecute_attributes_update.py)       | **Entry point** — computes all node & graph attributes.                                                                                                                                                                                                                                                                          |
| [excecute_delete_polygon.py](excecute_delete_polygon.py)             | **Entry point** — removes all BigQuery artifacts for a given `location_id`.                                                                                                                                                                                                                                                      |
| [update_graphs/](update_graphs/)                                     | Step modules for the graph-building pipeline (`update_contacts.py`, `update_transits.py`, `update_graphs.py`, `update_housing.py`, `update_paths.py`, `update_movement.py`, `update_sizes.py`, `update_seniority.py`, `update_depto_codes.py`, `update_distance_to_housing.py`, `check_integrity.py`).                           |
| [update_attributes/](update_attributes/)                             | Attribute framework. Pluggable attribute classes live in `nodes_attributes/` (e.g. pagerank, personalized pagerank, distance-to-infected) and `graphs_attributes/` (sizes, gini coefficients, eigenvalues, contact/case counts). Registered in [update_attributes/update_attributes.py](update_attributes/update_attributes.py). |
| [functions/](functions/)                                             | Shared helpers: `utils.py` (BigQuery I/O, contact & edgelist SQL, date logic) and `positive_db_functions.py` (COVID-positive case handling).                                                                                                                                                                                     |
| [figure_generation/](figure_generation/)                             | Paper figures. Driven by [run_create_figures.sh](run_create_figures.sh); plotting scripts in `figure_generation/scripts/`.                                                                                                                                                                                                       |
| [interventions/](interventions/)                                     | Difference-in-differences intervention analysis. Driven by [run_interventions.sh](run_interventions.sh) + `intervenciones.csv`.                                                                                                                                                                                                  |
| [polygons_uploads/](polygons_uploads/)                               | Notebooks/data to register study-region polygons (shapefiles for malls, kindergartens, control zones, super-spreader zones, etc.).                                                                                                                                                                                               |
| [cases_uploads/](cases_uploads/), [case_selection/](case_selection/) | Uploading COVID case data and selecting case/device samples.                                                                                                                                                                                                                                                                     |
| [edge_detection/](edge_detection/)                                   | Exploratory notebooks and simulations on contact/edge detection.                                                                                                                                                                                                                                                                 |
| [positions/](positions/)                                             | Monthly device-position samples (`YYYY-MM-DD.csv`, columns `identifier,date,hour,lat,lon`).                                                                                                                                                                                                                                      |
| [progress/](progress/)                                               | Per-province (`CO.xx`) processing-coverage logs.                                                                                                                                                                                                                                                                                 |
| [requirements.txt](requirements.txt)                                 | Python dependencies.                                                                                                                                                                                                                                                                                                             |
| [RESTRICTIONS.md](RESTRICTIONS.md)                                   | Cost-control constraints on the pipeline (see below).                                                                                                                                                                                                                                                                            |

## Setup

```bash
pip install -r requirements.txt
```

Key dependencies: `google-cloud-bigquery`, `google-api-python-client`, `pandas`,
`pyarrow`, `python-igraph`, `scipy`, `scikit-learn`, `geopandas`.

The pipeline reads and writes BigQuery, so you need a **Google Cloud project with
BigQuery enabled** and an authenticated account
(e.g. `gcloud auth application-default login`). Raw device pings and all derived
tables live in BigQuery (datasets such as `geo`, `transits`, `graph_attributes`,
and per-location edgelist datasets).

The target project, zone and compute instance are read from a `config.py` file at
the repository root. This file is not tracked in version control — create your own
from the template below:

```python
# config.py
project = 'your-gcp-project-id'   # Google Cloud / BigQuery project
zone = 'us-central1-a'            # Compute Engine zone of the pipeline instance
instance = 'update-graphs'        # Compute Engine instance name
```

## Running the pipeline

```bash
# 1. Build / update the contact graphs (contacts, transits, edgelists, ...)
python excecute_graph_update.py

# 2. Compute node & graph attributes over the built graphs
python excecute_attributes_update.py

# 3. Remove a polygon and all its artifacts from BigQuery
python excecute_delete_polygon.py <location_id> [TRUE]   # TRUE also drops geometry

# Generate paper figures for a city (or ALL)
./run_create_figures.sh bogota        # cucuta | palmira | bogota | ibague | armenia | popayan | ALL

# Run the intervention (difference-in-differences) analysis
./run_interventions.sh
```

Steps 1 and 2 are incremental and idempotent: each run detects how far each region
has already been processed (coverage tracking) and only computes the missing dates.

## Restrictions

To keep cloud costs bounded, the pipeline enforces the following constrains

- A device's path is continuous **only within a province** (`cod_depto`). When an
  identifier leaves a province its path is interrupted and restarts in the new one.
- For polygons defined by a fixed group of identifiers over a fixed period, future
  graphs are built only inside the provinces detected during that defining period.

## Data & access

This repository contains the analysis code only. Running it requires access to a
Google Cloud / BigQuery project holding the raw anonymized device-location data;
that data is not included here.

## License

Released under the **MIT License** — permissive reuse, including commercial use,
provided the copyright and license notice are retained; the code is provided
"as is" without warranty. See [LICENSE](LICENSE) for the full text.

---

Data-Lama is Felipe González-Casabianca ([@minigonche](https://github.com/minigonche)) and Andrea Parra ([@ap3rg](https://github.com/ap3rg)), with contributions from [@ChaosDonkey06](https://github.com/ChaosDonkey06) and [@samueltof](https://github.com/samueltof). The research projects behind this code were led by Alejandro Feged-Rivadeneira ([@alejandrofeged](https://github.com/alejandrofeged)) as principal investigator; he brought Felipe and Andrea onto them, and the three have worked together for years.

<p><img src="https://raw.githubusercontent.com/alejandrofeged/alejandrofeged/main/assets/remolinos-banda.jpg" alt="" width="100%"></p>
<p align="center">Part of <a href="https://github.com/Data-Lama">Data-Lama</a>, geographical intelligence pipelines.</p>
