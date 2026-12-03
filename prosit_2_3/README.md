# CS461 PROSIT 2 and PROSIT 3 Datasets

This folder contains the synthetic institutional analytics datasets used in PROSIT 2 (Supervised Learning) and PROSIT 3 (Unsupervised Learning).

All records are synthetic and share `student_id` (an 8-digit numeric identifier) as the join key.

## Files in This Folder

| File | Rows x Columns | Record Granularity | Description |
| :--- | :--- | :--- | :--- |
| `master_dataset.csv` | 3,500 x 51 | One student | Student-level demographics, academics, engagement, support, and outcomes. |
| `transcripts.csv` | 91,398 x 15 | One student-course-semester | Course-level grades, units, semester GPA, and academic standing. |
| `data_dictionary.md` | - | Documentation | Column descriptions, data types, and missing-value counts for both CSVs. |

## Quick Start in Python

```python
import pandas as pd

BASE_URL = (
    "https://raw.githubusercontent.com/e-c-centric/"
    "data-science-prosit-resources/main/prosit_2_3"
)

master = pd.read_csv(f"{BASE_URL}/master_dataset.csv")
transcripts = pd.read_csv(f"{BASE_URL}/transcripts.csv")
```

**Note for older PROSIT 2 and PROSIT 3 notebooks:** If an older notebook loads these files from the repository root (`.../main/master_dataset.csv`), point it to the `v1.0-prosit-2-3` tag instead (`.../v1.0-prosit-2-3/master_dataset.csv`).

## Links

- Read the field definitions in [`data_dictionary.md`](data_dictionary.md).
- For the expanded dataset (with admissions, judicial records, math tracks, and major switches), see [`../final_project/`](../final_project/).
