# Mahabharata Classical Epic Characters & Attributes Dataset

> Structured historical-literary entity index of characters, allegiances, and textual attributes — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-135-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`135` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/mahabharata-historical-warriors-index/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `mahabharata_200_warriors.parquet` | 135 | 0.05 MB | [Download Parquet](https://github.com/open-data-benchmarks/mahabharata-historical-warriors |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `mahabharata_200_warriors.parquet` | 135 | 0.05 MB | Name, Role/Title, Gender, Dynasty/Kingdom, Parents (Father, Mother) |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/mahabharata-historical-warriors-index/releases/download/v2026.12/mahabharata_200_warriors.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("mahabharata_200_warriors.parquet")
```

## Schema Preview (`mahabharata_200_warriors.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Name` | `VARCHAR` |
| `Role/Title` | `VARCHAR` |
| `Gender` | `VARCHAR` |
| `Dynasty/Kingdom` | `VARCHAR` |
| `Parents (Father, Mother)` | `VARCHAR` |
| `Allegiance` | `VARCHAR` |
| `Primary Weapon(s)` | `VARCHAR` |
| `Special Skills/Boons` | `VARCHAR` |
| `Notable Contributions/Events` | `VARCHAR` |
| `Death or Fate` | `VARCHAR` |
| `Physical Traits/Description` | `VARCHAR` |
| `column11` | `VARCHAR` |
| `column12` | `VARCHAR` |
| `column13` | `VARCHAR` |
| `column14` | `VARCHAR` |
| `column15` | `VARCHAR` |
| `column16` | `VARCHAR` |
| `column17` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-mahabh-d&utm_source=github&utm_medium=dataset&utm_campaign=mahabharata-historical-warriors-index) for structured `wikipedia` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset mukkandisridhar/mahabharata-warriors-dataset and original public platform records) and enriched with reproducible refresh tooling._
