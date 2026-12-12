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
_To be added._
