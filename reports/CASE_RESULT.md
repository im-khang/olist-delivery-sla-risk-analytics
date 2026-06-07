# Case Result

## Project

Olist Delivery SLA Risk Analytics

## Decision supported

Which sellers, categories, regions, and order patterns create the highest delivery SLA risk, and what should operations teams investigate first?

## Public artifact

SQL analysis, pandas foundation script, static dashboard JSON, and caveat-controlled operations recommendations.

## Evidence included

- SQL files document analysis logic.
- Notebook exits 0 with setup guidance when raw data is absent.
- Static dashboard JSON parses.
- Reports document assumptions and summary findings.

## How to verify

```bash
python3 scripts/verify.py
```

## Claim boundary

Olist data does not include stock-on-hand, purchase orders, warehouse availability, or carrier accountability proof. Inventory risk is proxy analysis only.

## What would need internal data

- Production-grade data access.
- Operational owner confirmation.
- Baseline/current-state comparison.
- Refresh cadence and data quality checks.
- Stakeholder acceptance criteria for decisions based on this output.
