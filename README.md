# Olist Delivery SLA Risk Analytics

Ecommerce operations case that analyzes delivery promise risk, late delivery bands, review impact, and seller/category/region investigation queues.

## Business question

See `references/original-case-study.md` for detailed case framing, caveats, and reviewer guide.

## Data source

Olist Brazilian E-Commerce public dataset (raw CSVs local-only). Raw data is not committed. Place downloaded files under `data/raw/`.

## Repository structure

```text
README.md
LICENSE
.gitignore
requirements.txt
data/
  raw/          # local-only source files
  interim/      # local-only transformed working files
  processed/    # local-only generated datasets
notebooks/      # ordered analysis scripts/notebooks
src/            # reusable Python modules if analysis grows
dashboard/      # dashboard export/build code
docs/           # GitHub Pages static dashboard
reports/        # human-readable findings and figures
references/     # source notes, data dictionaries, original case notes
tests/          # validation tests when available
sql/            # SQL analysis when available
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run / verify

1. `python notebooks/01_olist_delivery_risk_foundation.py`
2. `python -m http.server -d docs 8000`

## Public outputs

- Static dashboard: `docs/index.html`
- Findings and evidence notes: `reports/`
- Original case documentation: `references/original-case-study.md`

## Data and security policy

- Raw datasets, generated local data, credentials, environment files, database files, and archives are ignored by `.gitignore`.
- Repo keeps code, SQL, aggregate dashboard JSON, documentation, and reproducible analysis notes.
- Claims stay bounded by public dataset fields and documented assumptions.
