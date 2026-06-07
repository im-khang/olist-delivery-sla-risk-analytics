# Data Policy

## Source

Olist Brazilian E-Commerce public dataset. Raw CSVs are local-only and ignored by git.

## Folder policy

- `raw/`: local-only raw files or explicitly public sample files.
- `interim/`: local-only working outputs.
- `processed/`: local-only generated datasets.

## Git policy

Raw/private data and generated outputs are ignored by `.gitignore`. Only `.gitkeep` placeholders or explicitly sample-safe files are tracked.

## Claim boundary

Olist data does not include stock-on-hand, purchase orders, warehouse availability, or carrier accountability proof. Inventory risk is proxy analysis only.
