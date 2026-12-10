# Preconception Glucose–Insulin Phenotype Classifier

OGTT-based identification of four metabolic phenotypes (T1–T4) using a Gaussian mixture model.

## Overview

This interactive web-based research tool implements a preconception glucose–insulin response phenotyping framework developed in a prospective cohort of 5,594 women.

The tool is designed to facilitate metabolic phenotyping, methodological reproducibility, independent validation, and further investigation of metabolic heterogeneity before conception.

## Online Tool

- Web application: https://xuanyuanyingxue.github.io/preconception-phenotype/
- Source code: https://github.com/xuanyuanyingxue/preconception-phenotype
- Versioned archive: https://doi.org/10.5281/zenodo.25033846
- Version: 1.0.0

## Phenotype Classification

The classification framework is based on a four-class Gaussian mixture model (GMM) with diagonal covariance matrices, using preconception glucose and insulin measurements at 0, 30, 60, 120, and 180 minutes.

The four metabolic phenotypes are:

| Phenotype | Description |
|---|---|
| T1 | Favorable glucose–insulin regulation |
| T2 | Insulin secretion vulnerability |
| T3 | Compensatory hyperinsulinemia |
| T4 | Glucose–insulin dysregulation |

## Instructions for Use

1. Enter glucose concentrations in mmol/L.
2. Enter insulin concentrations in μIU/mL.
3. Provide measurements at the available OGTT time points.
4. Click "Identify phenotype" to obtain the classification results.
5. Use the example profiles to explore the four metabolic phenotypes.

Complete five-point OGTT measurements are recommended. At least two measurements are required. Unavailable measurements may be left blank.

## Handling of Incomplete Measurements

Missing measurements are handled by marginalizing over unobserved variables in the fitted Gaussian mixture model rather than by imputation.

Classification uncertainty may increase with fewer available measurements. Classification based on incomplete OGTT data requires further validation.

## Pregnancy Outcomes

Observed pregnancy outcome frequencies across the four phenotypes are provided for descriptive comparison using data from the original study cohort.

These frequencies represent cohort-level observations and should not be interpreted as individualized risk predictions or causal effects.

## Reproducibility

The tool is implemented as a standalone HTML application and can be accessed through a standard web browser without installation.

To run the tool locally, download `index.html` and open it in a web browser.

## Associated Manuscript

Preconception Glucose-Insulin Response Phenotypes Reveal Heterogeneity in β-Cell Compensation and Gestational Diabetes Mellitus Risk.

## Disclaimer

For research use only.

This tool is intended to support metabolic phenotyping and independent validation, not clinical diagnosis, individualized risk prediction, or treatment decisions.

External clinical validation is required before clinical application.

## Affiliation

Shanghai First Maternity and Infant Hospital,
School of Medicine, Tongji University,
Shanghai, China.

## Contact

For scientific inquiries, please contact the corresponding authors.

- Shihua Bao: baoshihua@tongji.edu.cn
- Dengke Qin: qindengkee@163.com

## Version

1.0.0
