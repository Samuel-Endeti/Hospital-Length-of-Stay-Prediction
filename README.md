# Hospital Length of Stay Prediction

End-to-end multi-class classification project predicting patient hospital length of stay across 11 day-buckets (`0-10` to `More than 100 Days`) using 318,438 admission records.

## Dataset & Preprocessing
- **Source:** Healthcare Analytics dataset (318,438 records, 18 clinical & hospital operational features).
- **Data Cleaning:** Standardized spreadsheet-corrupted target labels (`Nov-20` to `11-20`), imputed missing values in `Bed_Grade` (113) and `City_Code_Patient` (4,532) using mode imputation, and dropped ID fields (`case_id`, `patientid`).
- **Validation Strategy:** 80/20 stratified train-test split (`254,750` train / `63,688` test).

## Model Comparison Results
| Model | Test Accuracy | Weighted F1-Score |
| :--- | :---: | :---: |
| **Histogram Gradient Boosting** *(Selected)* | **0.4223** | **0.3871** |
| Decision Tree (`max_depth=10`) | 0.4113 | 0.3771 |
| Logistic Regression (`StandardScaler`) | 0.3781 | 0.3299 |

## Key Findings
- **Top Predictive Features:** `Visitors_with_Patient`, `Ward_Type`, `Bed_Grade`, `City_Code_Patient`, and `Admission_Deposit`.
- **Operational Takeaway:** Flagging high-risk `Trauma` and `Moderate`-severity admissions at check-in enables hospitals to pre-allocate ward beds and nursing resources more effectively.
