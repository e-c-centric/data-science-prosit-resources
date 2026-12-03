# CS461: Data Science Dataset Resources (Ashesi University)

This repository hosts the synthetic institutional analytics datasets used across the Ashesi University CS461: Data Science sequence (PROSIT 1 through PROSIT 3 and the Final Project, "Bringing It All Together").

All records are synthetic and share `student_id` (an 8-digit numeric identifier) as the join key across tables.

## Directory Layout

| Path | Assignment | Rows x Columns | Description |
| :--- | :--- | :--- | :--- |
| `master_dataset.csv` | PROSIT 2 & PROSIT 3 | 3,500 x 51 | Student-level demographic, academic, engagement, support, and outcome variables. |
| `transcripts.csv` | PROSIT 2 & PROSIT 3 | 91,398 x 15 | Course-level records with grades, units, semester GPA, and academic standing. |
| `data_dictionary.md` | PROSIT 2 & PROSIT 3 | - | Field definitions, data types, and missing-value counts for the root tables. |
| `final_project/master_dataset_extended.csv` | Final Project | 3,500 x 55 | Preserves all 51 columns from `master_dataset.csv` plus `initial_math_track`, `initial_major`, `major_changed_flag`, and `major_change_semester`. |
| `final_project/transcripts_extended.csv` | Final Project | 91,398 x 15 | Course-level transcript records updated to reflect `College Algebra` gateway math placements for 187 students. |
| `final_project/admissions.csv` | Final Project | 3,500 x 21 | Pre-matriculation admissions records (high school tier, curriculum, intended major, math placement, subject scores, essay/interview scores, entry index). |
| `final_project/ajc_records.csv` | Final Project | 224 x 7 | Ashesi Judicial Council (AJC) case records across 213 unique students (6.1% of the cohort). |
| `final_project/data_dictionary.md` | Final Project | - | Complete field definitions, schema changes, and leakage/ethics notes for the four Final Project tables. |

## Quick Start (Final Project in Python)

You can load the four Final Project CSVs directly from GitHub in Python using `pandas`. Because `ajc_records.csv` only includes students with at least one recorded case, use a `LEFT JOIN` on `student_id` when merging onto `master_dataset_extended.csv` so all 3,500 students (including those with zero AJC cases) are kept.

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

# Aggregate AJC records to student level and LEFT JOIN onto master on student_id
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

## Documentation and One-Click Download

- Read the Final Project schema and modeling notes in [`final_project/data_dictionary.md`](final_project/data_dictionary.md).
- Download all five Final Project files together as a single archive from the [latest GitHub Release](https://github.com/e-c-centric/data-science-prosit-resources/releases/latest).
