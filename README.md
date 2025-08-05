# Apriori Association Rule Mining on Bakery Sales Data

This project applies the Apriori algorithm to discover interesting association rules from a bakery sales dataset. It  generates frequent itemsets and reveal purchasing patterns.

## Project Objectives

- Analyze real-world transaction data from a bakery.
- Generate frequent itemsets using the Apriori algorithm.
- Extract association rules with support, confidence, and lift metrics.
- Present interpretable insights on product co-purchases.

## Dataset

- File: `bakery_sales_revised.csv`
- Format: CSV containing two main columns:
  - `Transaction`: ID of the transaction
  - `Item`: Product name purchased in that transaction

## Methodology

- Group items by transaction.
- Use the Apriori algorithm to generate frequent itemsets.
- Apply thresholds for support, confidence, and lift to filter strong rules.
- Visualize or tabulate the strongest rules using Pandas DataFrame.

## Parameters Used

| Parameter         | Value     |
|-------------------|-----------|
| Min Support       | 0.003     |
| Min Confidence    | 0.2       |
| Min Lift          | 1.2       |
| Min Length        | 2         |
| Max Length        | 2         |

## Tools & Libraries

- `pandas` for data processing
- `apyori` for Apriori and rule generation
- `numpy` for numerical operations

##  Insights

- Find out which items are often bought together.
- Help bakery managers with product placement and bundling strategies.