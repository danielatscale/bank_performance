# Bank Enterprise Performance — SML Build

## Inputs
- **OpenMetadata catalog** (live) — service `atscale-sales-demo`, database `BANK_ENTERPRISE_PERFORMANCE`, OpenMetadata 1.12.10. Source of business metadata: table/column descriptions, business glossary (25 terms), governance + additivity tags. Verbatim snapshot in `context/openmetadata_snapshot.json`.
- **data_profile.yaml** — warehouse data profile. Source of row/distinct counts used to resolve `is_unique_key` (Rule 16). Verbatim copy in `context/`.

## Build parameters
- `warehouse`: BigQuery
- `model_unique_name`: bank_enterprise_performance
- `catalog_unique_name`: bank_enterprise_performance_catalog
- `connection`: Bank BigQuery Connection (database=`atscale-sales-demo`, schema=`BANK_ENTERPRISE_PERFORMANCE`)
- `unrelated_dimension_handling`: repeat
- `currency`: USD
- `time_window`: calendar

## Assumptions and decisions
- **Business metadata is sourced live from the catalog**, not a static file. Descriptions, glossary bindings, and additivity tags all come from OpenMetadata at generation time. This is the demo's central thesis: curated catalog metadata drives a governed semantic model.
- **Data statistics come from the warehouse profile.** OpenMetadata does not carry row/distinct counts, so `is_unique_key` is resolved from `data_profile.yaml` (distinct == rows). This mirrors production, where the catalog owns business context and the warehouse owns statistics.
- **Metric `calculation_method` is derived from catalog additivity tags**: `ratio` → average; `semi-additive` → sum with `semi_additive` position=last excluding the time relationship; `additive` / `additive-flow` → sum (Rule 19).
- **BigQuery lowercase identifiers** (Rule 1). Calculated-column SQL uses lowercase `int64`.
- **Branch Dimension** snowflakes dim_branch → dim_market via market_id (Rule 5, intra-dim). **Product Dimension** snowflakes dim_product → dim_line_of_business via lob_id.
- **Degenerate dimensions** (customer_segment, delinquency_status, vintage, fico_band) emitted in the model `dimensions:` block (Rule 12).
- **Calculated columns**: `prior_year_num` on dim_date (year_num - 1) for parallel-period prior-year calcs; `is_nonperforming_count` on fact_loan_facility_snapshot (CAST to int64) for a summable NPL count.
- `unrelated_dimensions_handling: repeat` on all base metrics (Rule 3, multi-fact model).

## Generation summary
- Datasets: 11
- Dimensions: 5 standard + 4 degenerate
- Base metrics: 19
- Calculations: 6
- Model relationships: 14
- Role-play prefixes: Snapshot, Origination, Activity (all → Date Dimension)
- Snowflake bridges: Branch (dim_branch→dim_market), Product (dim_product→dim_line_of_business)

## Reproducing this build
Re-run `generate_bank_model.py` against the same OpenMetadata catalog and data profile:
```
python3 generate_bank_model.py --om-url http://localhost:8585 --om-token "$OM_JWT" \
    --data-profile data_profile.yaml --output ./bank_sml_output
```
The `context/` folder captures the exact catalog state consumed by this build.
