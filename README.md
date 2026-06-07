# Olist Delivery SLA Risk Analytics

Which sellers, categories, regions, and order patterns create the highest delivery SLA risk, and what should operations teams investigate first?

## Business question

Which sellers, categories, regions, and order patterns create the highest delivery SLA risk, and what should operations teams investigate first?

## Reviewer guide

1. `sql/01_delivery_sla_metrics.sql` — delivery KPI logic.
2. `sql/02_seller_category_region_risk.sql` — risk segmentation.
3. `sql/03_inventory_proxy_metrics.sql` — proxy inventory-risk logic with limitations.
4. `notebooks/01_olist_delivery_risk_foundation.py` — runnable pandas foundation script.
5. `reports/` — assumptions, KPI tree, summaries, stakeholder map.

## Data source

Olist Brazilian E-Commerce public dataset. Raw CSVs are local-only and ignored by git.

## Repository structure

```text
README.md
LICENSE
.gitignore
requirements.txt
data/
  raw/          # source/sample input files or local-only raw data
  interim/      # local-only transformed working files
  processed/    # local-only generated datasets
notebooks/      # ordered analysis notebooks/scripts
src/            # reusable project code
dashboard/      # BI/dashboard files or dashboard export code
docs/           # documentation and evaluation notes
reports/        # human-readable findings and figures
references/     # source notes, papers, dictionaries, original materials
scripts/        # verification or utility scripts
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run / verify

```bash
python3 scripts/verify.py
```

## Public outputs

- Dashboard or public artifact: `SQL analysis, pandas foundation script, static dashboard JSON, and caveat-controlled operations recommendations.`
- Findings and evidence notes: `reports/`
- Evaluation notes: `docs/`
- Supporting references: `references/`

## Claim boundary

Olist data does not include stock-on-hand, purchase orders, warehouse availability, or carrier accountability proof. Inventory risk is proxy analysis only.

## Data and security policy

- Credentials, environment files, local raw data, generated working data, databases, archives, and scratch outputs are ignored by `.gitignore`.
- Public repo keeps only shareable code, sample-safe artifacts, documentation, dashboard files, and evidence summaries.
- Claims stay bounded by available data and documented assumptions.
