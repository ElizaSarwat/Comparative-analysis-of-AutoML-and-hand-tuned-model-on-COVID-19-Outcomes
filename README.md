# Comparative-analysis-of-AutoML-and-hand-tuned-model-on-COVID-19-Outcomes
# AutoML vs Hand-Tuned Models on COVID-19 Data

MSc Data Science dissertation, University of Glasgow.

## Aim
To compare AutoML tools with hand-tuned machine learning models.

## Datasets
- Blood test data
- Vaccine data (VAERS)
- Our World in Data

## Notebooks
- Blood test: the file starting with `Bloodtest_code`
- Vaccine: `VAERS code final.ipynb`
- Our World in Data: `Our World in Code final.ipynb`

## Main findings
- Blood test: the best scores were close on biochemical and hematological data. All models scored very high on immunological data.
- Vaccine: hand-tuned XGBoost, FLAML and AutoGluon were very close.
- Our World in Data: the winner changed between time and country splits.

## Tools
Python, scikit-learn, XGBoost, AutoML tools
