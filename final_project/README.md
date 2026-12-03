# CS461 Final Project Datasets

This folder contains the four CSV tables and data dictionary for the Ashesi University CS461: Data Science Final Project ("Bringing It All Together").

All records are synthetic and share `student_id` (an 8-digit numeric identifier) as the join key.

## Files in This Folder

| File | Rows x Columns | Record Granularity | Description |
| :--- | :--- | :--- | :--- |
| `master_dataset_extended.csv` | 3,500 x 55 | One student | Extends the root `master_dataset.csv` with math placement and major-change tracking. |
| `transcripts_extended.csv` | 91,398 x 15 | One student-course-semester | Course-level transcript records matching the root schema, updated for College Algebra placements. |
| `admissions.csv` | 3,500 x 21 | One admitted student | Pre-matriculation school tier, curriculum, subject scores, essay/interview scores, and entry index. |
| `ajc_records.csv` | 224 x 7 | One AJC case | Ashesi Judicial Council (AJC) case records across 213 unique students (6.1% of the cohort). |
| `data_dictionary.md` | - | Documentation | Complete column definitions, data types, missing-value counts, and leakage/ethics notes. |

## Changes From the PROSIT 2 and PROSIT 3 Datasets

1. **`master_dataset_extended.csv` (51 -> 55 columns):** Keeps all 51 columns from [`../prosit_2_3/master_dataset.csv`](../prosit_2_3/master_dataset.csv) verbatim and adds `initial_math_track`, `initial_major`, `major_changed_flag`, and `major_change_semester`.
2. **`transcripts_extended.csv` (91,398 rows):** Keeps the same 15-column schema as [`../prosit_2_3/transcripts.csv`](../prosit_2_3/transcripts.csv) and updates the earliest Year I gateway math course to `College Algebra` across 187 rows.
3. **New tables:** Adds `admissions.csv` (pre-matriculation data for all 3,500 students) and `ajc_records.csv` (224 judicial cases for 213 students).

## Table Relationships (`student_id`)

- `master_dataset_extended.csv` <-> `admissions.csv`: 1-to-1 on `student_id` (3,500 students in each).
- `master_dataset_extended.csv` <-> `transcripts_extended.csv`: 1-to-many on `student_id`.
- `master_dataset_extended.csv` <-> `ajc_records.csv`: 1-to-0-or-more on `student_id`. Use a **LEFT JOIN** from `master_dataset_extended.csv` (or aggregate `ajc_records.csv` by `student_id` first) so the 3,287 students with zero cases are not dropped.

## Quick Start in Python

```python
import pandas as pd

BASE_URL = (
    "https://raw.githubusercontent.com/e-c-centric/"
    "data-science-prosit-resources/main/final_project"
)

master = pd.read_csv(f"{BASE_URL}/master_dataset_extended.csv")
transcripts = pd.read_csv(f"{BASE_URL}/transcripts_extended.csv")
admissions = pd.read_csv(f"{BASE_URL}/admissions.csv")
ajc = pd.read_csv(f"{BASE_URL}/ajc_records.csv")

ajc_summary = (
    ajc.groupby("student_id", as_index=False)
    .agg(
        ajc_case_count=("case_id", "count"),
        ajc_guilty_count=("verdict", lambda s: (s == "Guilty").sum()),
    )
)

students = (
    master.merge(admissions, on="student_id", how="left", suffixes=("", "_adm"))
    .merge(ajc_summary, on="student_id", how="left")
    .fillna({"ajc_case_count": 0, "ajc_guilty_count": 0})
)
```

## Links

- Read the full field specifications and modeling warnings in [`data_dictionary.md`](data_dictionary.md).
- Download all five files together as a zip from the [v2.0-final-project GitHub Release](https://github.com/e-c-centric/data-science-prosit-resources/releases/tag/v2.0-final-project).
