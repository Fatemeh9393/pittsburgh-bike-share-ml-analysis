# Pittsburgh Bike Share | Rider Segmentation & Machine Learning

**Fatemeh Rahmati Kamel**  
M.S. in Data Science | University of Pittsburgh

## Project Overview

This project analyzes Pittsburgh's POGOH bike-share data to understand rider behavior and predict whether a completed trip belongs to a member or a casual rider.

The objective is to support data-driven customer segmentation, targeted marketing, and station-level operational planning.

## Key Findings

- Analyzed 984,180 raw trip records from 2022–2025.
- Retained 931,440 records after data cleaning.
- Identified 102,486 casual trips and 828,954 member trips.
- Found that the 10 busiest stations accounted for 50.2% of all trips.
- Discovered that casual trips had a median duration of 29.6 minutes, compared with 6.8 minutes for member trips.

## Technical Skills

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- Exploratory Data Analysis
- Feature Engineering
- Classification
- Model Evaluation
- Data Leakage Detection

## Methodology

1. Combined four years of bike-share trip data.
2. Cleaned missing values and filtered unrealistic trip durations.
3. Engineered temporal, behavioral, and station-based features.
4. Used chronological training, validation, and test datasets.
5. Applied class weighting to address class imbalance.
6. Compared Logistic Regression, Random Forest, and Histogram Gradient Boosting.
7. Evaluated models using precision, recall, F1-score, balanced accuracy, and ROC-AUC.

### Temporal Data Split

| Dataset | Period | Records |
|---|---|---:|
| Training | 2022–2023 | 262,064 |
| Validation | 2024 | 440,629 |
| Test | January–July 2025 | 228,747 |

## Data Leakage Investigation

The original Random Forest model achieved near-perfect accuracy. Further investigation revealed that subscription-related features strongly encoded the target variable.

To address this limitation, a follow-up behavioral classification benchmark excluded subscription information, rider identifiers, and bike model, using 14 behavioral and station-related features instead.

## Model Comparison

### Validation Results

| Model | Casual F1 | ROC-AUC |
|---|---:|---:|
| Majority Baseline | 0.0000 | 0.5000 |
| Logistic Regression | 0.4581 | 0.9114 |
| Random Forest | 0.4402 | 0.9049 |
| Histogram Gradient Boosting | 0.4575 | 0.9132 |

Logistic Regression was selected based on the highest validation F1-score for casual trips.

![Model Comparison](Outputs/behavioral_benchmark/validation_comparison.png)

### Final Test Results

| Metric | Majority Baseline | Logistic Regression |
|---|---:|---:|
| Accuracy | 91.23% | 79.33% |
| Balanced Accuracy | 50.00% | 82.14% |
| Casual Precision | 0.00% | 27.88% |
| Casual Recall | 0.00% | 85.56% |
| Casual F1 | 0.0000 | 0.4206 |
| ROC-AUC | 0.5000 | 0.9022 |
| Average Precision | 0.0877 | 0.5295 |

The selected model correctly identified 17,164 of 20,061 casual trips without using subscription information.

![Test Evaluation](Outputs/behavioral_benchmark/test_evaluation.png)

## Business Applications

- Identify high-demand stations for operational planning.
- Understand behavioral differences between member and casual trips.
- Explore targeted membership conversion campaigns.
- Support data-driven resource allocation and marketing decisions.

## Limitations and Future Improvements

- Improve precision through classification threshold optimization.
- Evaluate additional predictors such as weather and local events.
- Conduct geographic fairness and model calibration assessments.
- Validate performance using a new, previously unseen dataset.
- Develop an interactive dashboard for organizational stakeholders.

The model is a retrospective research prototype, not a deployed production system. Business applications represent potential opportunities rather than measured revenue or conversion outcomes.

## Project Files

- [Exploratory Data Analysis](Assignment1_analysis.ipynb)
- [Original Machine Learning Pipeline](Assignment2.ipynb)
- [Improved Behavioral Classification Benchmark](POGOH_Behavioral_Benchmark.ipynb)
- [Final Academic Report](Assignment3_FINAL_Rahmatikamel.pdf)
- [Validation Metrics](Outputs/behavioral_benchmark/validation_metrics.csv)
- [Test Metrics](Outputs/behavioral_benchmark/test_metrics.csv)
- [Python Dependencies](requirements-benchmark.txt)

## Reproducibility

Install dependencies:

`pip install -r requirements-benchmark.txt`

Place the authorized raw or processed datasets in the local data directory and run the behavioral benchmark notebook.

## Data Source

[POGOH Pittsburgh Bike Share](https://pogoh.com/)

## Project Note

Originally developed as part of the University of Pittsburgh Master of Data Science program, with an AI-assisted portfolio follow-up focused on model evaluation and target leakage investigation.
