# Home Credit Risk — Default Probability Modeling

Credit risk analytics and binary classification project aimed at estimating the probability of payment difficulties among loan applicants.

## Project Objective

Build and evaluate machine learning models to predict `TARGET`, where:

- `1` represents payment difficulties.
- `0` represents no payment difficulties.

The primary evaluation metric is ROC-AUC.

## Repository Structure

```text
home-credit-risk-default/
├── data/
│   └── raw/
│       ├── train.csv
│       ├── test.csv
│       └── sample_submission.csv
├── notebooks/
│   └── Home_Credit_Risk.ipynb
├── output/
├── reports/
│   ├── figures/
│   └── README.md
├── .gitignore
├── README.md
└── requirements.txt
```

## Notebook Overview

The notebook documents the complete analytical workflow, including:

- Data loading and initial inspection.
- Exploratory Data Analysis (EDA) and data visualization.
- Data preprocessing and feature engineering.
- Machine learning model training.
- Model validation and performance comparison.
- Probability prediction and submission file generation.

## Getting Started

1. Clone or download this repository.
2. Install the dependencies listed in `requirements.txt`.
3. Open `notebooks/Home_Credit_Risk.ipynb` using Jupyter Notebook or Google Colab.
4. Run the notebook cells in order. The notebook loads the CSV files from `data/raw/`.
5. The prediction file is saved to `output/submission.csv`.

### Installation

```bash
pip install -r requirements.txt
```

## Dataset

The repository includes the training dataset, test dataset, and sample submission file used in this project.

Keep the original filenames and directory structure to ensure that the notebook's relative file paths work correctly.

## Technologies Used

- Python
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn
- LightGBM
- XGBoost
- Jupyter Notebook

## Dashboard Preview

The project includes a credit risk prediction dashboard designed to simulate loan applications and display estimated default risk.

![Home Credit Risk Dashboard](reports/figures/home_credit_risk_dashboard.png)

## Notes

Model performance depends on the data partition, selected features, and hyperparameters defined in the notebook. Reported metrics should be interpreted according to the validation strategy used.

![Home Credit Risk Dashboard](reports/figures/home_credit_risk_dashboard.png)
