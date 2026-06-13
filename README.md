# photometric-quasar-classification-and-redshift-estimation
A probabilistic machine-learning framework for quasar classification and photometric redshift estimation using DECaLS and WISE survey photometry.

# Overview

This repository documents my MSci Physics research project completed at Imperial College London in 2021.

The project investigated the use of probabilistic machine learning techniques to classify quasars and estimate their photometric redshifts using optical photometry from the Dark Energy Camera Legacy Survey (DECaLS) and mid-infrared photometry from the Wide-field Infrared Survey Explorer (WISE).

The work implemented a Bayesian classification framework based on Gaussian Mixture Models (GMMs) and Extreme Deconvolution (XD), allowing both probabilistic quasar classification and photometric redshift estimation.

**Project title:** Classifying Quasars and Predicting their Redshifts Using DECaLS and WISE Photometry

---

## Research Question

Can machine learning be used to distinguish quasars from stars using photometric survey data while simultaneously estimating quasar redshifts?

---

## Data Sources

- DECaLS optical photometry (g, r, z bands)
- WISE mid-infrared photometry (W1, W2 bands)
- SDSS DR14 spectroscopic classifications and redshifts

After quality cuts, the final dataset contained:

- 451,177 quasars
- 311,991 stars

---

## Results

### Quasar Classification

Using DECaLS + WISE photometry:

| Metric | Value |
|----------|----------|
| Purity | 99.8% |
| Completeness | 98.7% |
| ROC AUC | 0.998 |

The probabilistic classifier outperformed traditional colour-cut methods across all redshifts and survey depths.

### Photometric Redshift Estimation

Performance:

| Metric | Value |
|----------|----------|
| Δz < 0.1 Accuracy | 74.1% |
| Bias | -0.013 |
| Precision | 0.17 |

The model generated full photometric redshift probability density functions (PDFs) for each quasar candidate.

---

## Methodology

### Data Preparation

- Cross-matched DECaLS and WISE catalogues with SDSS spectroscopy
- Applied photometric and spectroscopic quality cuts
- Selected point-source objects only
- Corrected quasar fluxes for Galactic extinction

### Feature Engineering

The model used:

- g/r
- z/r
- W1/r
- W2/r
- r-band flux

Relative fluxes were chosen instead of colours because photometric uncertainties are more closely Gaussian.

### Machine Learning Approach

- Bayesian binary classifier
- Gaussian Mixture Models (GMMs)
- Extreme Deconvolution (XD)
- 4-fold cross-validation
- Bayesian Information Criterion (BIC) optimisation

The final model used 60 Gaussian components.

---

## Skills Demonstrated

- Python
- Machine Learning
- Bayesian Statistics
- Data Analysis
- Model Selection
- Cross-Validation
- Scientific Computing
- Data Visualisation
- Research Methods

---

## Report

The full dissertation can be found in:

`Rahul_Gupta_MSci_Report.pdf`

---

## Future Work

The original implementation was completed in 2021 and the source code is no longer available.

Future work would involve rebuilding the pipeline using modern Python machine learning frameworks and reproducing the published results.
