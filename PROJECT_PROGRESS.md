# Project Progress: Payment Fraud Intelligence

## Completed
- Project folder structure created, Git initialized, pushed to GitHub
- PaySim CSV placed in Google Drive (data/raw)
- Stage 1: Data Understanding (Colab: ML_Development/Fraud_Detection_ML.ipynb)

## Dataset (verified from real file)
- Shape: 6,362,620 rows x 11 columns, all expected columns present
- Missing values: 0, duplicate rows: 0
- Fraud: 8,213 (0.13%), legitimate: 6,354,407 (99.87%)
- Fraud occurs only in TRANSFER (4,097) and CASH_OUT (4,116)
- isFlaggedFraud = 1 for only 16 rows (all fraud); weak baseline
- Unique senders: 6,353,307 (almost one transaction per sender)
- step range: 1 to 743 (about 31 days)
- Note: PaySim is simulated data, not real bank data

## Leakage notes
- newbalanceOrig / newbalanceDest are post-transaction values (review in Stage 4)
- nameOrig / nameDest: high-cardinality IDs, not to be used as features
- isFlaggedFraud: baseline only

## Model experiments
- None yet

## Exported model files
- None yet

## Agent / Integration status
- Not started

## Open issues
- creditcard.csv (different dataset) is in Drive data/raw, ignored

## Next action
- Stage 2: Data Preprocessing (balance inconsistencies, zero/extreme amounts, encoding)