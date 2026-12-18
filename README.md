# Data_Science_for_marketing_lab
Exploratory data analysis of the UCI Bank Marketing dataset (41,188 records) using Python, with conversion-rate analysis across contact type, age group, marital status and education.

# Bank Marketing Data Analysis

Exploratory data analysis of a Portuguese bank's direct-marketing campaign, built in Python. The goal is to understand which customers subscribe to a term deposit and how conversion varies across customer segments and contact channels.

## Dataset

- **Source:** [UCI Machine Learning Repository: Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing) (`bank-additional-full.csv`)
- **Size:** 41,188 records, 21 columns, no missing values (unknown categories are coded as `"unknown"`)
- **Target:** `y`, whether the customer subscribed to a term deposit (yes/no)
- **Features:** demographics (age, job, marital status, education), credit/loan status, contact details, and campaign history

## Objectives

1. Perform basic data profiling (shape, dtypes, numerical and categorical summaries)
2. Encode the target variable into a numeric `conversion` column
3. Calculate the aggregate conversion rate
4. Visualize converted vs. non-converted customers
5. Compare conversion rates by contact channel
6. Create age groups with a lambda function and analyze conversion by group
7. Analyze conversion by marital status and by education × marital status

## Key Findings

| Metric | Result |
|---|---|
| Total customers | 41,188 |
| Converted | 4,640 |
| **Overall conversion rate** | **11.27%** |
| Cellular contact | 14.74% |
| Telephone contact | 5.23% |

- **Contact channel:** Cellular contact converts almost 3x better than telephone.
- **Age:** Conversion is U-shaped. It is highest among 70+ (47.1%) and 60-69 (34.7%), lowest among 40-49 (7.9%), and the 18-29 group (16.3%) is also above average.
- **Marital status:** Married customers make up the largest share of conversions (about 54.6%), but this mostly reflects their share of the customer base.
- **Education and marital status:** Segment-level conversion differs across combinations, which helps identify groups worth targeting.

## Tech Stack

- Python 3
- pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook

## Project Structure

```
├── unit_1.ipynb     # Full analysis notebook
├── data/            # Place bank-additional-full.csv here
└── README.md
```


## Author

**Robisha R P** ·
