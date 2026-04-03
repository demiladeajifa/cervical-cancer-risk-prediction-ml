# Transcriptomic Risk Prediction for Cervical Lesion Progression

## Overview
This project develops a machine learning pipeline to predict high-risk progression in HPV-related cervical lesions using transcriptomic (gene expression) data.

The objective is to improve early detection by identifying patients at risk of disease progression using computational modeling approaches.

---

## Core Capabilities Demonstrated
- End-to-end machine learning pipeline development
- Transcriptomic data preprocessing and feature engineering
- Cross-platform dataset alignment and normalization
- Model training, evaluation, and validation
- Model interpretability using SHAP

---

## Technologies Used
- Python
- pandas, numpy
- scikit-learn
- seaborn, matplotlib
- SHAP

---

## Data Sources
Public transcriptomic datasets from NCBI GEO:
- GSE56303
- GSE75132

These datasets contain gene expression profiles from cervical cell samples.

---

## Methodology

### 1. Data Processing
- Probe-to-gene mapping using HGNC standards
- Removal of duplicate gene mappings
- Dataset standardization across platforms

### 2. Feature Engineering
- High-variance gene selection
- Differential expression filtering
- Construction of consistent feature space

### 3. Model Development
- Logistic Regression (baseline)
- Random Forest
- Extra Trees Classifier (primary model)

### 4. Cross-Platform Alignment
- Z-score normalization
- Rank transformation
- Quantile normalization
- ComBat (empirical Bayes)

### 5. Evaluation
- Accuracy
- Precision / Recall / F1-score
- ROC-AUC
- External dataset validation

### 6. Model Interpretation
- SHAP analysis for feature importance
- Identification of biologically relevant gene signals

---

## Results
- Internal ROC-AUC: ~0.93
- External ROC-AUC: up to ~0.69 (dependent on alignment method)

Key observation:
Model performance is highly dependent on cross-platform normalization strategy.

---

## Key Insights
- Gene expression data provides predictive signal for cervical lesion progression
- Cross-dataset variability is a critical challenge in real-world applications
- Proper normalization significantly improves model generalization
- Model interpretability aligns with known biological mechanisms

---

## Repository Structure
- thesis_analysis.ipynb   -> Full machine learning pipeline
- thesis.pdf              -> Detailed methodology and findings
- README.md               -> Project overview

---

## Next Steps
- Improve generalization across diverse datasets
- Explore domain adaptation and deep learning approaches
- Develop reduced gene panels for clinical usability
- Integrate additional omics data sources
