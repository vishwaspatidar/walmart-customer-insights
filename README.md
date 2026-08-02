# Walmart Black Friday Customer Purchase Analysis

Understanding customer purchasing behavior is essential for designing effective marketing campaigns. In this project, I analyzed Walmart's Black Friday transaction data to investigate how purchase amounts vary across different customer segments. Using the Central Limit Theorem and confidence intervals, the analysis evaluates whether gender, age, and marital status significantly influence customer spending patterns and identifies the most effective variables for customer segmentation. :contentReference[oaicite:0]{index=0}

---

## Problem Statement

Walmart wants to better understand customer purchase behavior during Black Friday sales to optimize promotional campaigns and product recommendations. The primary objective of this analysis is to determine whether average purchase amounts differ significantly across gender, age groups, and marital status, and identify which customer attributes provide the strongest basis for targeted marketing strategies. It is important to note that each row in the dataset represents an individual purchase transaction rather than a unique customer. :contentReference[oaicite:1]{index=1}

---

## Dataset

- **Dataset:** Walmart Black Friday Sales Dataset
- **Business Domain:** Retail Analytics
- **Records:** 550,068 purchase transactions
- **Features:** 10 variables including customer demographics, product information, city category, marital status, occupation, and purchase amount.
- **Objective:** Analyze transaction-level purchasing behavior and evaluate customer segmentation using statistical inference. :contentReference[oaicite:2]{index=2}

---

## Approach

The analysis combines exploratory data analysis with statistical inference techniques to understand customer spending behavior.

The workflow includes:

- Data quality assessment and duplicate detection
- Missing value and outlier analysis
- Exploratory Data Analysis (EDA)
- Gender-wise purchase behavior analysis
- Central Limit Theorem (CLT) simulation using repeated sampling
- Construction and comparison of 90%, 95%, and 99% confidence intervals
- Purchase analysis based on marital status
- Age-group segmentation analysis
- Business recommendations supported by statistical evidence :contentReference[oaicite:3]{index=3}

---

## Key Insights

- Male customers have a higher average purchase amount than female customers, with an average difference of approximately **₹703 per transaction**.
- The confidence intervals for male and female purchase amounts remain completely separated across **90%, 95%, and 99% confidence levels**, providing strong statistical evidence that gender is a meaningful segmentation variable.
- Purchase value generally increases with age, with customers aged **51+** recording the highest average transaction values.
- Married and unmarried customers exhibit nearly identical purchasing behavior, making marital status a weak predictor of purchase value.
- The Central Limit Theorem simulation demonstrates that larger sample sizes produce more stable sampling distributions, validating the use of confidence intervals for inference.
- Among all variables analyzed, **Gender** provides the strongest customer segmentation signal, followed by **Age**, while **Marital Status** contributes the least. :contentReference[oaicite:4]{index=4}

---

## Business Recommendations

- Design premium campaigns and loyalty programs targeting high-value male customers.
- Increase purchase value among female customers through personalized offers, product bundles, and spend-based incentives.
- Develop premium product campaigns for customers aged **51+**, who consistently exhibit the highest average purchase values.
- Avoid investing significant marketing resources into separate campaigns based solely on marital status.
- Validate future marketing strategies through controlled A/B testing before large-scale deployment.

---

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Repository Structure

```text
walmart-black-friday-analysis/
├── README.md
├── requirements.txt
├── data/
│   └── walmart_data.csv
├── notebooks/
│   └── analysis.ipynb
└── results/
    └── findings_summary.txt
```

---

## Getting Started

1. Clone this repository.

```bash
git clone <repository-url>
```

2. Install the required dependencies.

```bash
pip install -r requirements.txt
```

3. Open the notebook inside the `notebooks` directory and run all cells.

---

## About This Project

This project was completed as part of my Data Analytics learning journey to strengthen my understanding of statistical inference, confidence intervals, and the Central Limit Theorem in a real-world business setting. It demonstrates how statistical techniques can be applied to customer transaction data to support evidence-based marketing and business decisions.