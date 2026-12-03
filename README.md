# CS461: Data Science Dataset Resources (Ashesi University)

This repository hosts the synthetic institutional analytics datasets used across the Ashesi University CS461: Data Science course sequence (PROSIT 1 through PROSIT 3 and the Final Project, "Bringing It All Together").

**Synthetic Data Notice:** 100% of records in this repository (student names, 8-digit IDs, admissions scores, course grades, engagement metrics, and judicial records) are synthetically generated for teaching and reproducibility. No real student data is included.

## Which Folder Should You Use?

- **External visitors exploring the full dataset:** Start with [`final_project/`](final_project/). It contains the complete extended version of the data (student records, transcripts, admissions, and judicial records).
- **CS461 Final Project students:** Use [`final_project/`](final_project/) or download all five Final Project files in one zip from the [latest GitHub Release](https://github.com/e-c-centric/data-science-prosit-resources/releases/latest).
- **CS461 PROSIT 2 and PROSIT 3:** Use [`prosit_2_3/`](prosit_2_3/). Older notebooks referencing the original root URLs can fetch from the [`v1.0-prosit-2-3`](https://github.com/e-c-centric/data-science-prosit-resources/tree/v1.0-prosit-2-3) tag.

## Repository Structure

```text
data-science-prosit-resources/
├── README.md                              # Repository guide and quick-start examples
├── prosit_2_3/
│   ├── README.md                          # PROSIT 2 & 3 overview and loading snippet
│   ├── data_dictionary.md                 # Schema reference for PROSIT 2 & 3 tables
│   ├── master_dataset.csv                 # Student-level table (3,500 x 51)
│   └── transcripts.csv                    # Course-level records (91,398 x 15)
└── final_project/
    ├── README.md                          # Final Project overview, schema deltas, and join guide
    ├── data_dictionary.md                 # Full Final Project data dictionary and leakage/ethics notes
    ├── master_dataset_extended.csv        # Extended student table (3,500 x 55)
    ├── transcripts_extended.csv           # Extended course records (91,398 x 15)
    ├── admissions.csv                     # Pre-matriculation admissions records (3,500 x 21)
    └── ajc_records.csv                    # Ashesi Judicial Council case records (224 x 7)
```

## Table Inventory and Join Keys

All tables use `student_id` (an 8-digit numeric identifier) as the primary join key.

| Path | Scope | Rows x Columns | Notes |
| :--- | :--- | :--- | :--- |
| `prosit_2_3/master_dataset.csv` | PROSIT 2 & 3 | 3,500 x 51 | One row per student (demographics, academics, engagement, support, outcomes). |
| `prosit_2_3/transcripts.csv` | PROSIT 2 & 3 | 91,398 x 15 | One row per student-course-semester record. |
| `prosit_2_3/data_dictionary.md` | PROSIT 2 & 3 | - | Column types and missing-value counts for the PROSIT 2 & 3 CSVs. |
| `final_project/master_dataset_extended.csv` | Final Project | 3,500 x 55 | Adds `initial_math_track`, `initial_major`, `major_changed_flag`, and `major_change_semester`. |
| `final_project/transcripts_extended.csv` | Final Project | 91,398 x 15 | Updates 187 Year I gateway math rows to `College Algebra`. |
| `final_project/admissions.csv` | Final Project | 3,500 x 21 | 1-to-1 with `master_dataset_extended.csv` on `student_id`. |
| `final_project/ajc_records.csv` | Final Project | 224 x 7 | Covers 213 unique students (6.1% of cohort). Always use a **LEFT JOIN** on `student_id` so students with zero cases are retained. |
| `final_project/data_dictionary.md` | Final Project | - | Full schema reference and temporal leakage / ethics guidance. |

## Quick Start (Final Project in Python)

Load all four Final Project CSVs directly from GitHub in Python using `pandas` and aggregate `ajc_records.csv` before a `LEFT JOIN` onto `master_dataset_extended.csv`:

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

## Documentation and Downloads

- **PROSIT 2 & 3 guide & data dictionary:** [`prosit_2_3/README.md`](prosit_2_3/README.md) and [`prosit_2_3/data_dictionary.md`](prosit_2_3/data_dictionary.md)
- **Final Project guide & data dictionary:** [`final_project/README.md`](final_project/README.md) and [`final_project/data_dictionary.md`](final_project/data_dictionary.md)
- **One-click Final Project zip download:** [Latest GitHub Release](https://github.com/e-c-centric/data-science-prosit-resources/releases/latest)
