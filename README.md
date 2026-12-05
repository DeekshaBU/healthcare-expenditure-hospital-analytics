# Healthcare Expenditure & Hospital Financial Analytics

**Integrated Capstone | MS in Data Science | Boston University**

## Overview
This project applies supervised and unsupervised machine learning to individual healthcare expenditure and hospital patient revenue. The MEPS and CMS datasets are analyzed independently, providing complementary perspectives on healthcare financial outcomes.

## Objectives
- Estimate individual annual healthcare expenditure and hospital patient revenue.
- Compare regression approaches and examine influential predictors.
- Explore patient profiles and hospital peer groups.
- Translate analytical findings into responsible financial planning recommendations.

## Methodology
- Data cleaning, missing-value imputation, feature selection, scaling and categorical encoding.
- MEPS: Gradient Boosting regression with a log-transformed expenditure target.
- CMS: K-Nearest Neighbors and Gradient Boosting regression compared with a median baseline; provider-grouped validation and capacity versus operational feature comparisons.
- K-Means, hierarchical agglomerative clustering and DBSCAN; PCA visualization and cluster evaluation.
- Cross-validation, held-out evaluation, feature importance and error analysis.

## Key findings
- Healthcare spending is concentrated among a relatively small subset of the sample.
- Hospital activity and staffing improve retrospective revenue estimation compared with capacity alone.
- Clustering reveals exploratory patient profiles and hospital peer groups.
- Gradient Boosting provides stronger regression performance in the reported comparisons.

## Limitations and responsible use
MEPS estimates depend heavily on contemporaneous billed charges, presenting potential target leakage. These estimates are not validated prospective forecasts. Unweighted MEPS results are not nationally representative. Hospital revenue is not profit, and substantial estimation errors remain for large institutions. Clusters are exploratory and should not determine access to care or automated resource allocation. Later-period validation and domain review are necessary.

## Repository contents
- [Analysis notebook](notebooks/MEPS_CMS_Regression_Clustering.ipynb)
- [Data acquisition instructions](data/README.md)
- [Python dependencies](requirements.txt)

## Getting started
Create a Python environment, install dependencies with `pip install -r requirements.txt`, and obtain the source files described in the data instructions. Place them in the repository root (the notebook uses working-directory-relative paths). Launch `jupyter lab` from the repository root and ensure the notebook kernel working directory is the repository root before running cells. The notebook generates outputs under `capstone_complete_outputs/`.

The notebook has not been rerun for this repository package. Dependency versions are not pinned to the original environment.

## Tools
Python, pandas, NumPy, scikit-learn, SciPy, Matplotlib, Seaborn, Jupyter.
