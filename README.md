# Debit Card Fraud Analysis

**Role:** Business Analyst at a debit payment network

**Problem:** Card-not-present debit fraud keeps rising. Where is fraud concentrated
(descriptive), and which rules should the network apply to cut losses without
declining good customers (prescriptive)?

## Data
"Financial Transactions Dataset: Analytics" (Kaggle, IBM synthetic data):
https://www.kaggle.com/datasets/computingvictor/transactions-fraud-datasets
13.3M transactions (2010–2019), 6,146 cards, 2,000 customers, 8.9M fraud labels.
Raw data is not stored in this repo (too large). Download it from Kaggle.

## How to run
1. Upload the 5 Kaggle files to a Google Drive folder named `debit_fraud`.
2. Open `debit_fraud_processing.ipynb` in Google Colab and run the cells in order.

## Pipeline
| Phase | Step |
|---|---|
| 1 | Upload data to Google Drive |
| 2 | Load and clean raw data (pandas) |
| 3 | Join transactions, labels, cards, customers, MCC |
| 4 | Build Tableau summary files |
| 5 | Card-level analysis and "block the card" what-if |

## Tools
Python (pandas, pyarrow) in Google Colab · Tableau Public · GitHub

## Key findings
Predictive: a model using card-history signals catches about 69% of fraud dollars while flagging only 0.5% of transactions, even after fraud moved overseas. A fixed "online" rule caught only 3%.
Prescriptive: with a $5 cost per alert, the best policy is to flag the riskiest 0.5%, which saves about 50% of fraud losses.
Why step-up, not decline: about 1 in 6 alerts (~16% precision) is real fraud, so the right action is a quick extra check (a one-time code or app confirmation). Flat declines would block too many good customers.
Keep retraining: fraud patterns shift (online in 2010–2016, foreign in 2018–2019), so retrain the model regularly. That's also why real-time scoring matters: Phase 5 showed that speed is what saves money.
