<div align="center">

# Poland Public Procurement Dataset

**A broad, analysis-ready collection of Polish tender notices across 15 public procurement sectors.**

28,728 records · 20,581 unique tender IDs · 15 sectors · JSONL

[Explore the data](#repository-layout) · [Understand the schema](#record-structure) · [Start analysing](#quick-start)

</div>

## Why this repository exists

Finding a relevant tender should not require manually reading thousands of procurement notices. This repository organizes a substantial collection of Polish tender data into consistent JSON records that can be searched, compared, and used in analytical workflows.

The collection is useful for:

- suppliers researching public-sector demand in Poland;
- analysts studying purchasers, sectors, CPV codes, and procurement activity;
- data teams building search, classification, or alerting prototypes;
- researchers experimenting with information extraction from tender text.

This is a historical dataset, not a live tender feed. Always verify deadlines and official requirements with the original procurement authority before acting on a notice.

## Dataset at a glance

| Attribute | Value |
|---|---:|
| Country | Poland |
| Format | JSON Lines (`.jsonl`) |
| Dataset files | 29 |
| Total records | 28,728 |
| Unique `TOT_ID` values | 20,581 |
| Sector labels | 15 |
| Published-date coverage | 19 January 2024 to 26 December 2025 |
| Latest file snapshot | 27 December 2025 |
| JSON validation | All rows parsed successfully during the June 2026 review |

This is the largest repository in the current country collection by both total rows and unique tender IDs. The difference between those figures is caused by overlapping snapshots.

## Repository layout

All datasets are stored on the default branch. Files follow this convention:

```text
dataset_PL_<sector-index>_<YYYYMMDD_HHMMSS>.jsonl
```

For example:

```text
dataset_PL_1_20251227_110239.jsonl
```

The timestamp identifies when that snapshot was generated. Use the `Sector` field inside each record as the authoritative category label; the numeric sector index is an internal file grouping.

The collection covers agriculture and food, IT, construction, defence and security, education, environment, finance, materials, mining, power and energy, printing and publishing, research, technology and equipment, transport, and other services.

## Record structure

Each line is an independent JSON object with three top-level properties:

```json
{
  "instruction": "Extraction and classification task",
  "input": "Original tender text",
  "output": {
    "TOT_ID": "129688830",
    "Tender_Notice_No": "2025/BZP 00520391/01",
    "Country": "Poland",
    "Purchaser_Name": "KROSNO COUNTY",
    "Summary": "Manufacture and delivery of license plates",
    "Description": "Tender description",
    "Published_Date": "2025-11-07",
    "Closing_Date": "2025-11-14",
    "Competition": "ICB",
    "Financier_Name": "Self Financed",
    "CPV": "44423400,14721000",
    "Sector": "Mining and Ores",
    "Sub_Sector": "Construction Material",
    "More_Details": "https://tendersontime.com/register/"
  }
}
```

Common optional fields include `Tender_Value`, `Currency`, and `USD_Tender_Value`. Their absence means the value was not available in the normalized record; it should not be interpreted as zero.

## Quick start

The following Python example loads every snapshot and keeps the latest occurrence of each `TOT_ID`:

```python
from pathlib import Path
import json


def snapshot_time(path: Path) -> tuple[str, str]:
    return tuple(path.stem.rsplit("_", 2)[1:])


latest_by_id = {}

for path in sorted(Path(".").glob("dataset_PL_*.jsonl"), key=snapshot_time):
    with path.open(encoding="utf-8") as source:
        for line in source:
            row = json.loads(line)
            tender = row["output"]
            tender["_source_file"] = path.name
            latest_by_id[tender["TOT_ID"]] = tender

print(f"{len(latest_by_id):,} unique tenders loaded")
```

To inspect normalized records with `jq`:

```bash
jq -c '.output' dataset_PL_*.jsonl | head
```

## Data quality notes

- All 28,728 non-empty rows are valid JSON.
- Snapshot overlap creates 8,147 repeated `TOT_ID` occurrences.
- `TOT_ID` is the recommended deduplication key.
- Tender values and currencies are optional and have lower coverage than core descriptive fields.
- Descriptions may contain HTML entities inherited from source notices.
- Dates are stored as `YYYY-MM-DD` strings.
- A `More_Details` link may lead to a registration or access page rather than directly to the contracting authority.

For production use, normalize HTML entities, parse dates explicitly, retain the source filename, and verify important records against an official source.

## About TendersOnTime

[TendersOnTime](https://www.tendersontime.com) helps organizations discover public procurement opportunities across markets and sectors. This repository offers a structured sample of that work for Poland.

- [Browse current Poland tenders](https://www.tendersontime.com/poland-tenders/)
- [Explore tenders by country](https://www.tendersontime.com/tendersby/country/)
- [Subscription options](https://www.tendersontime.com/subscribe/)
- [Contact the team](https://www.tendersontime.com/contact/)

## Usage and responsibility

Before redistributing or using this dataset commercially, review the [TendersOnTime Terms & Conditions](https://www.tendersontime.com/terms/) and [Privacy Policy](https://www.tendersontime.com/privacy/). This repository does not grant rights beyond those terms.

Tender information changes. Confirm eligibility, deadlines, values, documents, and submission instructions with the relevant official authority.

## Contributing

If you find malformed JSON, an incorrect classification, a duplicate that cannot be explained by snapshot overlap, or a documentation issue, open a GitHub issue with the filename and `TOT_ID`. Avoid posting confidential or account-specific information.

---

Maintained by [TendersOnTime](https://www.tendersontime.com) · Documentation refreshed 22 June 2026
