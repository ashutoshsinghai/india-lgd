# Goa

LGD snapshot for **Goa** — one zip of CSVs covering every district, sub-district, block, village, local body and ward.

**[⬇ Download `lgd-v2026.12.24-goa.zip` direct](https://github.com/ashutoshsinghai/india-lgd/releases/latest/download/lgd-v2026.12.24-goa.zip)** — 0.1 MB, click to download the state's zip from the latest release.

## At a glance

- Total rows across all CSVs: **4,337**
- Files in the zip: **12**
- Snapshot: **v2026.12.24**

## What's inside

| File | What it is | Rows |
|---|---|---:|
| `blocks-with-covered-villages.csv` | Blocks ↔ covered villages | 418 |
| `blocks.csv` | Development blocks | 18 |
| `districts.csv` | Districts | 9 |
| `gp-village-mapping.csv` | Gram panchayat ↔ village mapping | 442 |
| `pri-local-bodies.csv` | PRI local bodies (gram/intermediate/district panchayats) | 199 |
| `pri-wards.csv` | PRI panchayat wards | 1,572 |
| `subdistricts.csv` | Sub-districts / Taluks | 18 |
| `traditional-local-bodies.csv` | Traditional local bodies | 5 |
| `urban-local-bodies.csv` | Urban local bodies (municipalities / corporations / nagar panchayats) | 20 |
| `urban-wards-with-coverage.csv` | Urban wards ↔ coverage | 970 |
| `urban-wards.csv` | Urban wards | 231 |
| `villages.csv` | Villages | 435 |

## Grab it

```bash
curl -L -o lgd-v2026.12.24-goa.zip https://github.com/ashutoshsinghai/india-lgd/releases/latest/download/lgd-v2026.12.24-goa.zip
unzip lgd-v2026.12.24-goa.zip
```

Just the URL — no README noise — lives in [`download.txt`](download.txt), so a `git pull` surfaces where the data actually lives.

## Other options

- **All of India (SQLite, 762 MB)** → [`lgd-v2026.12.24.sqlite`](https://github.com/ashutoshsinghai/india-lgd/releases/latest/download/lgd-v2026.12.24.sqlite)
- **All CSVs (tar.gz)** → [`lgd-v2026.12.24-csvs.tar.gz`](https://github.com/ashutoshsinghai/india-lgd/releases/latest/download/lgd-v2026.12.24-csvs.tar.gz)
- **All raw zips (tar.gz)** → [`lgd-v2026.12.24-zips.tar.gz`](https://github.com/ashutoshsinghai/india-lgd/releases/latest/download/lgd-v2026.12.24-zips.tar.gz)
- **Checksums** → [`lgd-v2026.12.24-checksums.txt`](https://github.com/ashutoshsinghai/india-lgd/releases/latest/download/lgd-v2026.12.24-checksums.txt)

## Licence

Data is published under the **[Government Open Data Licence — India](../../LICENSE-DATA.md)** (GODL-India), sourced from the Ministry of Panchayati Raj's [LGD portal](https://lgdirectory.gov.in). See the [top-level README](../../README.md) for the full licence note and attribution.
