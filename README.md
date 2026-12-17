# CareLoop Clinics — No-Show Guard

**GitHub Repository:** `[careloop-no-show-guard](https://github.com/Avitansh-singh/careloop-no-show-guard)`

Which clinic appointments are likely to be missed, and what can front-desk staff do about it? This capstone covers data cleaning, SQL analysis, predictive modeling and GenAI analysis of call-centre notes.

## Summary

* **Data:** 1,020 raw booking records cleaned to 990 appointments across 8 clinics. The no-show rate is **22.0%** (218 visits). Clinic profiles include temperatures from Open-Meteo, captured when the notebook was run.
* **Patterns:** Appointments booked 31+ days ahead are missed **60.5%** of the time, against **16.2%** for 1–7 days. Gomti Nagar Care Point (Lucknow) has the highest clinic no-show rate at **33.3%** (30 of 90).
* **Model:** Logistic Regression had the highest 5-fold cross-validation ROC-AUC (**~0.77**) and a test ROC-AUC of **~0.79**.
* **Call notes:** Both `forgot_or_no_reminder` cases had `reminder_sent = No`. In all, 5 of the 10 reviewed appointments had no reminder.

## Business Recommendation

Send automated reminders for advance bookings, and have front-desk staff call high-risk patients the evening before. At a **0.35** threshold, the model flagged 49 of 198 test appointments and caught 28 of the 49 no-shows (**57% recall, 57% precision**). In the fitted model, a reminder was associated with about **69% lower odds** of a no-show, holding other features constant. This is an association, not proof that reminders cause the difference.

## Model Selection

* **Selected model:** `LogisticRegression(max_iter=1000)` in a `Pipeline` with `StandardScaler`
* **Cross-validation ROC-AUC (training set, 792 rows):**

| Model | ROC-AUC |
|---|---|
| Logistic Regression | 0.775 |
| Random Forest (tuned) | 0.774 |
| Random Forest (default) | 0.748 |
| Decision Tree (depth 3) | 0.679 |

* **Threshold:** 0.35 was chosen over 0.50 using out-of-fold training predictions.

| Threshold | Precision | Recall | F1 |
|---|---|---|---|
| 0.50 | 0.58 | 0.25 | 0.35 |
| 0.35 | 0.51 | 0.46 | 0.49 |

## Limitations

1. Median imputation and outlier limits were calculated on all rows before the train/test split, which leaks some information.
2. The split is random, not by date or patient, so repeat patients can appear in both sets.
3. Only 10 call notes were analyzed, and the appointment data is observational.
4. The clinic SQL query lists only clinics with 95 or more appointments, so Gomti Nagar (90) does not appear in its result.

## How to Run

1. Run `01_ingest_clean.ipynb`, then `03_model.ipynb`, then `04_genai.ipynb`.
2. For `04_genai.ipynb`, add your Gemini API key as a Colab secret named `Capstone`.
3. Run the SQL in MySQL 8 or later.
4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Repository Structure

```text
├── Data/
│   ├── raw/
│   │   ├── Appointments.csv
│   │   ├── Clinics.csv
│   │   └── Followup_notes.csv
│   └── processed/
│       ├── Appointments_clean.csv
│       ├── Clinics_enriched.csv
│       ├── test_risk_scores.csv
│       ├── notes_analysed.csv
│       ├── Rejected_rows.json
│       └── load_data_mysql.sql
├── Notebook/
│   ├── 01_ingest_clean.ipynb
│   ├── 02_queries.sql
│   ├── 03_model.ipynb
│   └── 04_genai.ipynb
├── Requirements.txt
└── README.md
```
