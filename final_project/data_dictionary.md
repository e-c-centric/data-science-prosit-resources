# Data dictionary (CS461 Final Project)

This document describes the contents of the four CSV files generated for the CS461 Final Project. Types, row counts, and missing-value counts are verified directly against the generated files (seed = 2026). A blank CSV field is treated as missing.

## File summary

| File | Rows | Columns | Record |
| --- | --- | --- | --- |
| master_dataset_extended.csv | 3,500 | 55 | One student |
| transcripts_extended.csv | 91,398 | 15 | One student-course-semester record |
| admissions.csv | 3,500 | 21 | One admitted student (pre-matriculation) |
| ajc_records.csv | 224 | 7 | One Ashesi Judicial Council (AJC) case (213 unique students) |

student_id is the 8-digit numeric join key across all four files. Because ajc_records.csv only contains students with at least one recorded case, use a LEFT JOIN from master_dataset_extended.csv so students with zero cases are retained.

## New columns in master_dataset_extended.csv

All 51 columns from master_dataset.csv are preserved verbatim, plus 4 new columns:

| Column | Type | Missing | Description |
| --- | --- | --- | --- |
| initial_math_track | Text | 0 | Starting math placement (Calculus: 1,294; Engineering Calculus: 1,559; Pre-Calculus: 460; College Algebra: 187, including 87 Computer Science entrants). |
| initial_major | Text | 0 | Academic major declared at matriculation (compare with major to study major switching). |
| major_changed_flag | Integer (0 / 1) | 0 | Indicator for whether the student switched majors (1: 200 students; 0: 3,300 students). |
| major_change_semester | Integer | 3,300 | Semester index (3, 4, or 5) when the major switch occurred (NULL if no switch). Do not use as a Year 1 predictor. |

## Updates to transcripts_extended.csv

Schema is identical to transcripts.csv (91,398 rows, 15 columns, 0 missing values). For the 187 students assigned to College Algebra, their earliest Year I gateway math course (Pre-Calculus 1, Calculus 1, or Engineering Calculus) is updated to College Algebra (187 rows).

## admissions.csv

All columns have 3,500 non-missing records except admissions_interview_score (138 missing).

| Column | Type | Missing | Description |
| --- | --- | --- | --- |
| student_id | Integer-formatted identifier | 0 | Student identifier (join key). |
| admission_year | Integer | 0 | Calendar year of matriculation (year_group - 4). |
| year_group | Integer | 0 | Expected graduation cohort (2022-2029). |
| high_school_name | Text | 0 | High school attended prior to Ashesi. |
| high_school_tier | Text | 0 | School tier (Tier 1 Boarding, Regional Public SHS, International / Private, International (Africa / Global)). Note: potential socioeconomic proxy. |
| high_school_curriculum | Text | 0 | WASSCE, Cambridge (IGCSE/A-Level), International Baccalaureate (IB), or American High School. |
| initial_major_applied | Text | 0 | Intended major at admission (matches initial_major). |
| initial_math_track | Text | 0 | Starting math track (College Algebra, Pre-Calculus, Calculus, Engineering Calculus). |
| english_score | Decimal | 0 | Standardized numeric English admissions score (48.0-99.0). |
| english_grade | Text | 0 | Curriculum-specific English grade (A1-D7, 7-3, A*-D, A-C). |
| math_score | Decimal | 0 | Standardized numeric Mathematics admissions score (42.0-99.0). |
| math_grade | Text | 0 | Curriculum-specific Mathematics grade. |
| science_score | Decimal | 0 | Standardized numeric Science admissions score (45.0-99.0). |
| science_grade | Text | 0 | Curriculum-specific Science grade. |
| elective_1_subject | Text | 0 | First core elective subject. |
| elective_1_score | Decimal | 0 | Standardized numeric score for Elective 1. |
| elective_2_subject | Text | 0 | Second core elective subject. |
| elective_2_score | Decimal | 0 | Standardized numeric score for Elective 2. |
| admissions_essay_score | Decimal | 0 | Holistic essay evaluation score (1.50-5.00). |
| admissions_interview_score | Decimal | 138 | Holistic interview evaluation score (1.50-5.00; missing where waived). |
| entry_academic_index | Decimal | 0 | Composite pre-matriculation academic index matching master_dataset_extended.csv. |

## ajc_records.csv

All columns have 224 non-missing records across 213 unique students (6.1% of the 3,500-student cohort).

| Column | Type | Missing | Description |
| --- | --- | --- | --- |
| case_id | Text | 0 | Unique case identifier (AJC-0001 through AJC-0224). |
| student_id | Integer-formatted identifier | 0 | Student identifier (foreign key; a few students have repeat cases). |
| academic_year | Integer | 0 | Calendar academic year of the case (matches transcripts_extended.csv). |
| semester | Text | 0 | Semester of the case (Semester 1, Semester 2, or Realignment Semester). |
| misconduct_type | Text | 0 | Academic Misconduct (139 cases) or Social Misconduct (85 cases). |
| verdict | Text | 0 | Guilty (156 cases: 98 Academic, 58 Social) or Not Guilty (68 cases: 41 Academic, 27 Social). |
| sanction | Text | 0 | Imposed sanction (None (Cleared) for Not Guilty; grade penalty, workshop, warning, probation, or suspension for Guilty). |

## Modeling, leakage, and ethics notes

- Temporal leakage: Exclude end-of-record columns (cumulative_gpa, gpa_year4, failed_courses_count, advising_touchpoints, completion_status, early_warning_risk_tier, major_change_semester, latent_archetype, outlier_flag) when predicting early outcomes (Q1, Q2, Q4). Derive early features strictly from admissions.csv and transcripts_extended.csv up to the chosen semester cutoff.
- Realignment Semesters (Q4): Cohorts 2024, 2025, and 2026 include a mandatory Realignment Semester; ensure your >8-semester graduation target counts regular semesters or aligns with completion_status so Realignment graduates are not misclassified as delayed.
- Class imbalance & fairness (Q5): Only 213 of 3,500 students (6.1%) appear in ajc_records.csv, and 156 cases result in a Guilty verdict. Use precision/recall/PR-AUC rather than accuracy, and critically evaluate proxy bias and stigmatization risks before recommending deployment.
