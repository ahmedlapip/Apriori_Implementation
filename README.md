# Apriori Algorithm — Implementation from Scratch

This project implements the Apriori algorithm in Python to find frequent itemsets and generate association rules from transaction data. Instead of using a data mining library for the algorithm itself, the candidate generation, support counting and rule generation are implemented directly.

## How the algorithm works

1. Count the support of individual items and keep those that meet the minimum support threshold.
2. Join frequent itemsets to generate candidates of the next size.
3. Count the support of each candidate and keep the frequent ones.
4. Repeat until there are no more candidates.
5. Generate association rules and calculate their support, confidence and lift.

The Streamlit interface lets users change the thresholds and inspect the candidate sets, frequent sets and generated rules at each level. Minimum support is entered as a transaction count; minimum confidence is a value between 0 and 1. Rules that meet the confidence threshold are marked as strong.

## Running the project

Use Python 3.12 or later.

```bash
git clone https://github.com/ahmedlapip/Apriori_Implementation.git
cd Apriori_Implementation
pip install pandas matplotlib sortedcontainers streamlit openpyxl
streamlit run main.py
```

Upload a CSV or XLSX file containing an `items` column, with comma-separated items in each transaction. For example:

```csv
items
"milk,bread"
"bread,eggs"
"milk,bread,eggs"
```

Example datasets are available in [data/](data/).

## Project files

- [Apriori.py](Apriori.py): itemsets, candidate generation, support counting and association rules.
- [main.py](main.py): interactive interface and visualizations.

The focus of this project is understanding and implementing the algorithm. The current version scans the transactions to calculate support, which makes it less efficient for large datasets.
