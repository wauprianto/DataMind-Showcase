# DataMind | AI Data Analyst

**From raw datasets to defensible decisions.**

A portfolio case study for an AI-assisted analytics workspace that combines reproducible statistical analysis, interactive reporting, and natural-language assistance. 

> **Public showcase · Private implementation.** This repository presents the product concept and engineering approach. It does not contain the application source, production configuration, or real user data.

## Problem & approach

Analysts often spend more time preparing and validating datasets than interpreting results. DataMind brings data preparation, quality checks, analysis, visual exploration, and reporting into one workflow. The analytical engine computes the numbers; AI assistance helps interpret and communicate them.

## Capabilities

| Area | What the project demonstrates |
| --- | --- |
| Data workspace | Dataset import, versioning, cleaning, missing-value and duplicate checks |
| Exploratory analysis | Descriptive statistics, distribution, correlation, and outlier exploration |
| Statistical inference | Confidence intervals, hypothesis testing, and regression |
| Machine learning | Baseline models, clustering, forecasting experiments, and evaluation |
| AI assistance | Natural-language questions with structured analytical results |
| Reporting | Interactive charts, tables, and export-oriented reports |

## Conceptual workflow

```mermaid
flowchart LR
    A[Dataset] --> B[Quality and preparation]
    B --> C[Analytical engine]
    C --> D[Results and visualizations]
    D --> E[Interpretation and reporting]
    C --> F[AI-assisted explanation]
    F --> E
```

*Illustrative architecture; not a deployment map.*

## Example analytical scenario

Synthetic sales data (illustration only; not application screenshots or a measured benchmark).

| Region | Orders | Revenue (units) |
| --- | ---: | ---: |
| East | 2 | 210 |
| West | 2 | 290 |
| **Total** | **4** | **500** |

Mean revenue per order: **125 units**. West contributes **58%** of revenue. A responsible analysis would check representativeness and sample size before drawing wider business conclusions.

## Technology & skills

- Python, FastAPI, DuckDB, statistical computing and machine learning
- Next.js, React, TypeScript, data visualization
- PostgreSQL, Supabase, data ownership concepts
- Docker, automated testing and reproducibility

## Project status

Active development. This documentation-only showcase is available publicly; the operational application and implementation remain private. A public interactive demo is not included.

[Additional illustrative case study](CASE_STUDY.md) · [Developer portfolio](https://github.com/wauprianto)
