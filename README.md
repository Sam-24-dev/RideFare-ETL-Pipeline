<div align="center">

# RideFare

### Data Engineering & Analytics Pipeline

**From raw mobility data to analytical products.**

A traceable pipeline that turns ride and weather CSV files into validated datasets,
SQL models, and precomputed data for an analytics interface.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-DataFrames-445B74?style=flat-square)
![Pandera](https://img.shields.io/badge/Pandera-Validation-445B74?style=flat-square)
![DuckDB](https://img.shields.io/badge/DuckDB-Analytics-445B74?style=flat-square)
![dbt](https://img.shields.io/badge/dbt-SQL_Modeling-445B74?style=flat-square)
![Next.js](https://img.shields.io/badge/Next.js-Interface-445B74?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-Interface-3178C6?style=flat-square&logo=typescript&logoColor=white)

[Architecture](#data-pipeline-architecture) ·
[Raw Data to KPI](#from-raw-data-to-kpi) ·
[Engineering Highlights](#engineering-highlights) ·
[Interface](#analytics-interface) ·
[Validation](#validation-and-delivery-status)

[Live demo](https://ride-fare-etl-pipeline-web.vercel.app/)<br>
<sub>Manually deployed from <a href="https://github.com/Sam-24-dev/RideFare-ETL-Pipeline/commit/97677446f5ff4497b231843b9d33bafa9323d4fb">97677446</a>; the four public routes and local font assets were verified.</sub>

</div>

## Project Overview

RideFare connects data ingestion, analytical modeling, and presentation in a single repository. Python processes ride and weather inputs into Parquet and DuckDB; dbt builds SQL models; and a Next.js interface consumes precomputed JSON rather than querying the warehouse at runtime.

The project emphasizes **data contracts, metric traceability, and the separation of processing from presentation**. Its machine learning component is an offline experiment, not a claim of generalizable fare prediction.

> **Scope:** The versioned sample contains four ride records and four weather records. It illustrates pipeline behavior and metric lineage; it does not represent the mobility market.

## Data Pipeline Architecture

```mermaid
flowchart TD
    R["Ride CSV"] --> I["Normalize and validate<br/>Python · Polars · Pandera"]
    W["Weather CSV"] --> I
    I --> P["Interim Parquet"]
    P --> D["DuckDB raw tables"]
    D --> S["dbt staging"]
    S --> E["Intermediate<br/>ride and weather enrichment"]
    E --> F["Enriched ride fact"]
    F --> A["Analytics mart"]
    F --> M["Model features mart"]
    A --> X["Export precomputed artifacts"]
    M -.-> ML["Experimental ML<br/>evaluation and explainability"]
    ML -.-> X
    X --> J["Analytics JSON"]
    X -.-> MJ["Experimental ML JSON"]
    J --> UI["Next.js and TypeScript interface"]
    MJ -.-> UI
```

The main path transforms both inputs into analytical models and dashboard data. The dotted branch represents the secondary ML experiment and its exported artifacts. The interface consumes precomputed data; the diagram does not imply an online inference service or automated deployment.

## From Raw Data to KPI

| Metric | Versioned sample |
|---|---:|
| Ride records | 4 |
| Weather records | 4 |
| Total recorded fares | $65.50 |
| Average fare | $16.38 |

This is an **illustrative sample**, not a market-level result. The four ride fares are $12.50, $24.20, $18.00, and $10.80. Their exact mean is **$65.50 / 4 = $16.375**, shown as **$16.38** to two decimal places.

**Follow the metric through the repository:**

1. The [ride CSV](data/samples/raw/PFDA_rides.csv) and [weather CSV](data/samples/raw/PFDA_weather.csv) enter [ingestion](src/ridefare/ingestion.py): column normalization, selection, type conversion, exact-row deduplication, and validation.
2. The validated frames are saved as Parquet. [Transformation](src/ridefare/transform.py) prepares timestamps and hourly buckets before loading DuckDB.
3. SQL models connect [`stg_rides`](dbt/models/staging/stg_rides.sql) → [`int_rides_weather_enriched`](dbt/models/intermediate/int_rides_weather_enriched.sql) → [`fct_rides_enriched`](dbt/models/marts/fct_rides_enriched.sql).
4. The [dashboard mart](dbt/models/marts/mart_pricing_dashboard.sql) calculates `COUNT(*)` and `AVG(price)` by date, hour, origin, destination, and service type. [Export](src/ridefare/export_web.py) writes the analytics JSON.

The [overview JSON](data/processed/analytics/web/dashboard_overview.json) stores the global average as `16.375`. The dashboard instead filters the groups in [dashboard timeseries](data/processed/analytics/web/dashboard_timeseries.json) and calculates the visible average in its [derivations](apps/web/components/dashboard/dashboard-derivations.ts):

```text
SUM(avg_price * total_rides) / SUM(total_rides)
```

The [dashboard view](apps/web/components/dashboard/dashboard-view.tsx) presents that weighted result. With all four sample rides visible it matches the global average; a filtered selection can produce a different value.

*This example was checked through code, CSV and JSON inspection and arithmetic—not by a new pipeline execution.*

## Engineering Highlights

| Decision | What the repository demonstrates |
|---|---|
| **Data contracts** | Required columns and declared types are checked; rows missing critical fields are removed before Pandera validates the resulting schemas. |
| **Timestamp normalization** | Ride timestamps in milliseconds and weather timestamps in seconds are converted and bucketed by hour. |
| **SQL modeling** | dbt separates staging, weather enrichment, the ride-level fact, and marts. Weather is left-joined by ride origin and hour. |
| **Metric traceability** | A fare can be followed from CSV through the mart and exported JSON to the dashboard calculation. |
| **Weighted aggregation** | Group averages are weighted by ride counts when the dashboard combines visible groups. |
| **Processing and presentation** | Pipeline outputs are exported as JSON; the interface does not need a live warehouse or inference API. |
| **Documented validation** | Python and dbt checks cover defined structural and relational conditions, with their limits documented. |

Exact-row deduplication does **not** guarantee weather uniqueness by location and hour. A [dbt test](dbt/tests/join_grain_is_stable.sql) compares staging and fact row counts when the tests run, but does not establish general join correctness for every possible input. Schema validation does not prove business correctness or the absence of anomalies. See the [quality rules](docs/data/quality-rules.md).

## Analytics Interface

The Spanish-language interface presents the analytical exports through a dashboard and an experimental scenarios page.

![Historical RideFare interface showing the “Cómo funciona” introduction and the beginning of a data lifecycle overview.](docs/ui/screenshots/phase-6/como-funciona-desktop.png)

*Historical interface capture. The lifecycle includes an experimental modeling component; it is not evidence of predictive performance or of the currently deployed revision.*

## Experimental Machine Learning

The [versioned model overview](data/processed/ml/web/model_overview.json) records **four modeled rows**: three for development and one holdout observation.

| Role | Recorded value |
|---|---|
| Champion model | Dummy Mean |
| Explainability artifacts | XGBoost and SHAP |
| Scenario simulator mode | `hybrid_fallback` |

These roles are distinct. The [scenario controls](data/processed/ml/web/scenario_controls.json) identify the simulator mode; they do not establish that displayed scenarios are direct XGBoost inference or that their ranges are calibrated prediction intervals. With one holdout observation, R² is not a useful assessment of model fit. The sample does not support a claim of generalizable predictive performance.

See the [evaluation protocol](docs/ml/evaluation-protocol.md) for the temporal split and artifacts.

## Technology Stack

| Layer | Tools |
|---|---|
| Ingestion and validation | Python, Polars, Pandera |
| Storage and analytical modeling | Parquet, DuckDB, dbt, SQL |
| Presentation | Precomputed JSON, Next.js, TypeScript |
| Experimental modeling | scikit-learn, XGBoost, SHAP |
| Validation | pytest, Ruff, dbt tests, GitHub Actions |

## Getting Started

The documented local setup uses **Python 3.13**, **Node.js 22+**, and **Corepack**. From a local copy of the repository, the existing Windows PowerShell setup begins with:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1
corepack pnpm install
```

These commands install dependencies. The [local development guide](docs/runbooks/local-development.md) explains sample inputs, artifact generation, and validation commands. This README does not claim that an end-to-end reproduction was performed during its editorial review.

## Repository Structure and Documentation

```text
src/ridefare/     Ingestion, contracts, transformation, ML, and exports
dbt/              Staging, intermediate models, marts, and SQL tests
apps/web/         Next.js analytics interface
data/             Sample inputs and versioned public JSON artifacts
tests/            Python policy, unit, and integration tests
docs/             Architecture, data quality, ML, and runbooks
```

- [System overview](docs/architecture/system-overview.md)
- [Dimensional model](docs/data/dimensional-model.md) and [quality rules](docs/data/quality-rules.md)
- [ML evaluation protocol](docs/ml/evaluation-protocol.md)
- [Local development](docs/runbooks/local-development.md) and [delivery runbook](docs/runbooks/deployment.md)

## Validation and Delivery Status

- [CI](.github/workflows/ci.yml) validates Python, regenerates public artifacts, and checks the frontend.
- [Pipeline Refresh](.github/workflows/pipeline-refresh.yml) generates candidates in the runner and reports differences; it does not commit or push updates to the versioned JSON.
- [Preview](.github/workflows/vercel-preview.yml) is informational only: it does not build, deploy, or validate the application.
- [Production](.github/workflows/vercel-production.yml) declares a manual, CI-gated build and transfer verification, without a publisher.

**Verified on December 6, 2026, for `97677446f5ff4497b231843b9d33bafa9323d4fb`:**

- [Master CI](https://github.com/Sam-24-dev/RideFare-ETL-Pipeline/actions/runs/47594578388) passed Python validation, 16 web tests, and the Next.js build on Node 22.
- The [manual Ubuntu run](https://github.com/Sam-24-dev/RideFare-ETL-Pipeline/actions/runs/47597524004) passed isolated CLI installation, build, and bundle verification on a second runner. It did not deploy the site.
- A separate manual [Vercel deployment](https://vercel.com/sam-24-devs-projects/ride-fare-etl-pipeline-web/ER1TUjVQrREmBDrxxwXuUiqqDk2x) updated the public demo from that commit. All four public routes returned HTTP 200, and the five served font files matched the approved local assets.

The GitHub Actions workflows for Production and [Release Please](.github/workflows/release-please.yml) remained paused after verification.

## Limitations

- Four rides and four weather records are enough to illustrate lineage, not market behavior or predictive performance.
- Weather enrichment depends on the available origin-and-hour matches; missing or repeated keys can affect interpretation.
- The interface uses precomputed exports. It is not a live fare or inference service.
- The public demo was verified for the commit above; it does not automatically track `master`.

---

<div align="center">

### Author

**Samir Leonardo Caizapasto Hernández**

*Data Engineering · Analytics · Software Engineering · Applied AI/ML*

Building data pipelines, analytical systems, and software applications.

[Portfolio](https://portafolio-samir-tau.vercel.app/) ·
[LinkedIn](https://www.linkedin.com/in/samir-caizapasto/) ·
[GitHub](https://github.com/Sam-24-dev) ·
[Email](mailto:samir.leonardo.caizapasto04@gmail.com)

Explore the code and the linked technical documentation for the implementation details.

</div>
