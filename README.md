# GL-to-Bank Reconciliation & Exception Reporting

## Objective
Compare general ledger entries against bank transactions and identify differences for review.

## Files
- [Synthetic source workbook](GL_Bank_Reconciliation_Practice.xlsx)
- [Formula-based reconciliation report](GL_Bank_Reconciliation_Report.xlsx)
- [Power Query M code and setup instructions](GL_Bank_Power_Query_Implementation.txt)

## Results
The practice report covers 212 GL entries, 207 bank transactions and 216 unique references. There are 187 amount matches (86.57%) and 29 exceptions.

## Reconciliation report
![Reconciliation report](screenshots/01_Reconciliation_Report.png)

## Exception tracker
![Exception tracker](screenshots/02_Reconciliation_Exception_Tracker.png)

## Reproduction and limitations
The screenshots are renders of the formula-based workbook, using synthetic data. The separate Power Query implementation is adapted from the [Finance Refactored tutorial](https://www.youtube.com/watch?v=l5wdBjO40yc); its native Excel execution has not been verified. The exception screenshot shows a sample of the tracker, not all exceptions. Findings identify issues for review, not approved accounting corrections.
