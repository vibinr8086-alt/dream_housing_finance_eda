# Dream Housing Finance | Loan Eligibility EDA

This notebook explores 614 loan application records and 13 fields, with `Loan_Status` recorded as `Y` or `N`. It examines how observed approval outcomes vary across applicant attributes, income, credit history, and property area.

## Selected findings

- 422 applications are marked approved (68.73%); 192 are marked rejected (31.27%).
- Approval is 79.58% among applicants with positive recorded credit history and 7.87% among those without it.
- The observed approval share is 76.82% for semiurban applicants, compared with 65.84% urban and 61.45% rural.

These comparisons are descriptive and do not establish causation or provide a fair lending decision rule. Missing-value imputation affects group estimates and should be reviewed when reproducing the notebook.

## Files and run instructions

- `loan_machine learning (1).ipynb` — published analysis notebook.
- `loan_sanction_train.csv` — source training dataset.
- Three screenshots — selected notebook output previews.

Install Python with Jupyter, Pandas, NumPy, Matplotlib, and Seaborn. Open the notebook and check that its relative CSV path matches the repository file before running all cells.
