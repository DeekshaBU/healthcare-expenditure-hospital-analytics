# Healthcare Expenditure & Hospital Financial Analytics

**Integrated Capstone | MS in Data Science | Boston University**

## Project Overview

This project applies supervised and unsupervised machine learning to individual healthcare expenditure and hospital patient revenue. The Medical Expenditure Panel Survey (MEPS) and Centers for Medicare & Medicaid Services (CMS) datasets are analyzed independently, providing complementary perspectives on healthcare financial outcomes.

The project demonstrates an end-to-end applied data science workflow encompassing data acquisition, exploratory analysis, preprocessing, feature engineering, predictive modeling, model evaluation, clustering, and interpretation of healthcare financial outcomes.

## Research Objectives

- Estimate individual annual healthcare expenditure and hospital patient revenue.
- Identify influential predictors associated with healthcare financial outcomes.
- Compare regression algorithms and evaluate model performance.
- Explore patient profiles and hospital peer groups using unsupervised learning.
- Translate analytical findings into responsible healthcare financial planning recommendations.

## Data Sources

### Medical Expenditure Panel Survey (MEPS)

Individual-level healthcare data used to investigate healthcare expenditure patterns and develop regression and clustering models.

Source: [Agency for Healthcare Research and Quality — MEPS](https://meps.ahrq.gov/mepsweb/)

### Centers for Medicare & Medicaid Services (CMS)

Hospital Provider Cost Report data used to examine hospital revenue, operational characteristics, staffing, capacity, and institutional peer groups.

Source: [CMS Open Data](https://data.cms.gov/)

The datasets are analyzed independently rather than merged. Raw datasets are not included in this repository due to their size.

## Data Processing and Feature Engineering

The analytical workflow includes:

- Data ingestion from Excel and CSV source files.
- Exploratory data analysis and examination of expenditure distributions.
- Data quality assessment and missing-value analysis.
- Removal of identifiers and selected potentially leakage-prone variables.
- Missing-value imputation and categorical feature encoding.
- Numerical feature scaling and standardization.
- Log transformation of healthcare expenditure.
- Correlation-based feature selection and variance threshold filtering for MEPS.
- Capacity-based and operational feature comparisons for CMS.
- Training and held-out test data partitioning.
- Provider-grouped data partitioning for hospital revenue modeling.

## Machine Learning Methodology

### Supervised Learning — Regression

**MEPS Healthcare Expenditure Analysis**

- Gradient Boosting Regression
- Log-transformed expenditure modeling
- Feature selection and dimensionality reduction through filtering
- Randomized hyperparameter optimization
- Cross-validation and held-out model evaluation
- Feature importance analysis

**CMS Hospital Financial Analytics**

- Median baseline regression
- K-Nearest Neighbors Regression
- Gradient Boosting Regression
- Capacity-based and operational modeling scenarios
- Provider-grouped cross-validation
- Fold-specific preprocessing
- Permutation feature importance

### Unsupervised Learning — Clustering

- K-Means Clustering
- Hierarchical Agglomerative Clustering
- Density-Based Spatial Clustering of Applications with Noise (DBSCAN)
- Principal Component Analysis (PCA) for visualization
- Silhouette-based cluster evaluation
- Exploratory patient segmentation and hospital peer-group identification

## Model Evaluation and Interpretation

Model performance is assessed using regression evaluation metrics, cross-validation, held-out testing, residual analysis, and feature importance.

Clustering performance is examined through cluster evaluation metrics, dimensionality-reduced visualizations, and exploratory interpretation of group characteristics.

The analysis emphasizes predictive performance, methodological transparency, interpretability, and responsible application of machine learning.

## Key Findings

- Healthcare spending is concentrated among a relatively small subset of the sample.
- Hospital activity and staffing improve retrospective revenue estimation compared with capacity alone.
- Clustering reveals exploratory patient profiles and hospital peer groups.
- Gradient Boosting provides stronger regression performance in the reported comparisons.
- Feature importance analysis provides insights into variables associated with healthcare expenditure and hospital revenue.

## Potential Applications

The analytical framework provides an exploratory foundation for:

- Healthcare expenditure analysis
- Hospital financial planning
- Operational and capacity assessment
- Healthcare resource planning research
- Patient segmentation research
- Hospital benchmarking and peer-group analysis
- Data-driven healthcare decision support

## Limitations and Responsible Use

MEPS estimates depend heavily on contemporaneous billed charges, presenting potential target leakage. These estimates are not validated prospective forecasts.

Unweighted MEPS results are not nationally representative. MEPS log-scale evaluation metrics should not be directly compared with CMS dollar-scale evaluation metrics.

Hospital revenue is not equivalent to profitability, and substantial estimation errors remain for large institutions.

Clustering results are exploratory and should not determine access to care or automated resource allocation.

Later-period validation, additional leakage assessment, and healthcare domain review are necessary before operational deployment.

## Technical Skills Demonstrated

- Applied Machine Learning
- Predictive Analytics
- Exploratory Data Analysis
- Data Cleaning and Preprocessing
- Feature Engineering and Selection
- Hyperparameter Optimization
- Regression Modeling
- Unsupervised Learning
- Statistical Analysis
- Model Evaluation and Interpretability
- Data Visualization
- Responsible AI
- Healthcare Financial Analytics

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | pandas, NumPy |
| Machine Learning | scikit-learn |
| Scientific Computing | SciPy |
| Data Visualization | Matplotlib, Seaborn |
| Development Environment | Jupyter Notebook |
| Version Control | Git, GitHub |

## Repository Structure

- `notebooks/healthcare_analytics.ipynb` — Complete analytical workflow
- `data/README.md` — Dataset acquisition instructions
- `requirements.txt` — Python dependencies
- `.gitignore` — Local data and file exclusion rules
- `README.md` — Project documentation

## Project Notebook

[View the Healthcare Analytics Notebook](notebooks/healthcare_analytics.ipynb)

The notebook contains the data processing workflow, exploratory analysis, machine learning implementation, model evaluation, clustering analysis, and visualizations.

## Getting Started

1. Clone or download this repository.
2. Create a Python virtual environment.
3. Install the required Python dependencies using `pip install -r requirements.txt`.
4. Obtain the original datasets using the [data acquisition instructions](data/README.md).
5. Place the MEPS Excel file and CMS Hospital Provider Cost Report CSV file in the local `data/` directory.
6. Launch JupyterLab using `jupyter lab` from the repository root.
7. Open `notebooks/healthcare_analytics.ipynb`.
8. Restart the kernel and run all cells.

Generated analytical outputs are stored locally under `data/local_outputs/`.

Raw datasets and generated data outputs should remain local and should not be committed to GitHub.

Reproducing the original results requires the same source datasets, analytical configurations, and compatible Python dependency versions. Exact dependency versions have not been pinned to the original research environment.

## Academic Context

This project was developed as part of the Integrated Capstone for the Master of Science in Data Science program at Boston University.

It demonstrates the application of machine learning, statistical analysis, and responsible analytical practices to complex healthcare financial problems.
