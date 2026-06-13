# photometric-quasar-classification-and-redshift-estimation
A probabilistic machine-learning framework for quasar classification and photometric redshift estimation using DECaLS and WISE survey photometry.

This repository documents my MSci Physics research project completed at Imperial College London in 2021.

The project investigated the use of probabilistic machine-learning techniques to classify quasars and estimate their photometric redshifts using optical photometry from the Dark Energy Camera Legacy Survey (DECaLS) and mid-infrared photometry from the Wide-field Infrared Survey Explorer (WISE).

The work implemented a Bayesian classification framework based on Gaussian Mixture Models (GMMs) and Extreme Deconvolution (XD), allowing both probabilistic quasar classification and photometric redshift probability density function estimation.

Supervisor: Dr Boris Leistedt

Project title: Classifying Quasars and Predicting their Redshifts Using DECaLS and WISE Photometry

Methodology
Data Sources
Dark Energy Camera Legacy Survey (DECaLS) optical photometry
WISE mid-infrared photometry
Spectroscopic labels and redshifts from SDSS DR14
Data Preparation
Cross-matched DECaLS and WISE catalogues with SDSS spectroscopic classifications
Applied photometric and spectroscopic quality cuts
Selected point-source objects only
Constructed a dataset containing 451,177 quasars and 311,991 stars
Feature Engineering

Objects were represented using:

g/r
z/r
W1/r
W2/r
r-band flux

Relative fluxes were used instead of colours because photometric uncertainties are closer to Gaussian.

Machine Learning Model
Bayesian binary classifier
Gaussian Mixture Models (GMMs)
Extreme Deconvolution (XDGMM)
4-fold cross-validation
Bayesian Information Criterion (BIC) optimisation

The final model used 60 Gaussian components for both the stellar and quasar populations.

Redshift Estimation

The quasar model was extended with an additional redshift dimension, allowing photometric redshift probability density functions to be generated simultaneously with classification probabilities.

Key Results
Quasar Classification

Using DECaLS and WISE photometry:

Purity: 99.8%
Completeness: 98.7%
ROC AUC: 0.998

The probabilistic Bayesian classifier outperformed traditional colour-cut selection methods at all redshifts and survey depths.

Impact of Mid-Infrared Data

Adding WISE photometry significantly improved classification performance compared with optical-only models.

Photometric Redshift Estimation

The model generated full photometric redshift probability distributions for quasars.

Performance:

74.1% of quasars achieved redshift accuracy better than Δz < 0.1
Bias: -0.013
Precision: 0.17

The project also evaluated the quality of redshift probability density functions using Probability Integral Transform (PIT) and Quantile-Quantile (QQ) diagnostics.
