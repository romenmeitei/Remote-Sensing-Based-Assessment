# Remote Sensing-Based Assessment of Land Use/Land Cover Dynamics and Ecosystem Service Value Change in Manipur, Northeast India (1990–2024)

## Overview

This repository contains the complete reproducible workflow, datasets, validation outputs, statistical analyses, and manuscript figures used for the assessment of historical Land Use/Land Cover (LULC) dynamics and Ecosystem Service Value (ESV) change across Manipur, Northeast India from 1990–2024.

The workflow integrates:

* Landsat-based historical LULC classification (1990, 2000, 2010)
* ESA WorldCover 2020
* Dynamic World 2024
* Ecosystem Service Value (ESV) estimation
* LULC transition analysis
* District-level ecosystem service assessment
* Random Forest validation
* Sensitivity analysis
* Statistical analysis
* Reproducible manuscript figures

---

# Study Area

**Manipur, Northeast India**

### Districts analysed

* East Imphal
* West Imphal
* Bishnupur
* Chandel
* Churachandpur
* Senapati
* Tamenglong
* Thoubal
* Ukhrul

---

# Study Workflow

## Phase I – Historical LULC Mapping (1990–2010)

Landsat imagery was processed using:

* Cloud masking
* Surface reflectance correction
* Spectral index generation

### Spectral indices

* NDVI
* NDWI
* NDBI
* SAVI

### Random Forest Classification

Historical LULC maps were generated for:

| Year | Data Source             |
| ---- | ----------------------- |
| 1990 | Landsat                 |
| 2000 | Landsat                 |
| 2010 | Landsat                 |
| 2020 | ESA WorldCover (10 m)   |
| 2024 | Dynamic World V1 (10 m) |

---

## Phase II – LULC Change Assessment

Generated outputs:

* District-wise area statistics
* State-level area statistics
* Landscape stability assessment
* Class persistence analysis
* LULC transition matrices

---

## Phase III – Ecosystem Service Valuation (ESV)

Benefit-transfer coefficients were applied to:

| LULC Class           | ESV Applied |
| -------------------- | ----------- |
| Forestland           | Yes         |
| Cropland             | Yes         |
| Grassland/Shrubland  | Yes         |
| Open/Barren/Built-up | Yes         |
| Water Bodies         | Yes         |
| Wetlands             | Yes         |

### Outputs

* District ESV estimates
* State ESV estimates
* Temporal ESV trends
* Ecosystem service hotspot ranking

---

## Phase IV – Transition-Based ESV Impact Assessment

Quantified:

* Positive ESV transitions
* Negative ESV transitions
* District-level ESV impacts
* State-level ESV impacts

### Examples

* Forestland → Cropland
* Cropland → Forestland
* Forestland → Built-up
* Wetland → Cropland

---

## Phase V – Spatial ESV Mapping

Generated:

* ESV raster (1990)
* ESV raster (2024)
* ESV gain–loss raster (1990–2024)

---

## Phase VI – Validation

### Visual Validation

Representative landscape classes:

| Validation Class     | Representative Area      |
| -------------------- | ------------------------ |
| Forestland           | Tamenglong–Ukhrul hills  |
| Cropland             | Imphal Valley            |
| Open/Barren/Built-up | Imphal urban region      |
| Wetland              | Loktak wetland periphery |

### Random Forest Validation

Computed:

* Overall Accuracy (OA)
* Producer Accuracy (PA)
* User Accuracy (UA)
* F1-score
* Cohen's Kappa

### Classification Performance

| Metric            | Value  |
| ----------------- | ------ |
| Overall Accuracy  | 74.17% |
| Kappa Coefficient | 0.699  |

---

## Phase VII – Statistical Analysis

### Ecosystem Service Dynamics

* Annualized ESV change rates
* District ESV trends
* State ESV trends

### Inequality Analysis

* Coefficient of Variation (CV)
* Gini Index

### Stability Analysis

* Landscape persistence
* District rank stability
* Spearman correlation

### Sensitivity Analysis

* Coefficient Elasticity of Sensitivity (CES)

### Exploratory Statistics

* ANOVA-based district comparison

---

# Repository Structure

```text
Repository/
│
├── Notebook/
│   └── Manipur_LULC_ESV_Reproducible_Complete_GoogleColab.ipynb
│
├── DATA/
│   ├── CSV/
│   ├── Figures/
│   ├── Tables/
│   └── Validation/
│
├── Supplementary/
│   └── Manuscript_Supplementary_Material.pdf
│
└── README.md
```

---

# Main Dataset Files

## LULC and ESV Tables

* Manipur_9Districts_OptionB_LULC_Area_1990_2024.csv
* Manipur_9Districts_OptionB_ESV_Long_1990_2024.csv
* Manipur_9Districts_Total_ESV_1990_2024.csv
* Manipur_State_Total_ESV_1990_2024.csv

## Transition and ESV Impact Outputs

* Transition_ESV_Impact_Districtwise_All_Periods.csv
* Transition_ESV_Impact_StateLevel_All_Periods.csv
* Top_ESV_Gain_Transitions_1990_2024.csv
* Top_ESV_Loss_Transitions_1990_2024.csv
* Transition_Gain_Loss_Summary_1990_2024.csv
* Transition_Percent_Contribution_To_ESV_Gain_1990_2024.csv
* Transition_Percent_Contribution_To_ESV_Loss_1990_2024.csv
* Districtwise_Net_ESV_Impact_1990_2024.csv
* Periodwise_Net_ESV_Impact.csv
* Periodwise_State_ESV_Change_Rates.csv

## Validation Outputs

* RF_Accuracy_Summary.csv
* RF_Accuracy_Summary_OA_Kappa.csv
* RF_Classwise_Accuracy_PA_UA_F1.csv
* RF_Producer_Accuracy.csv
* RF_User_Accuracy.csv
* RF_Confusion_Matrix.csv
* RF_Validation_Confusion_Matrix_Full_0_8.csv
* RF_Validation_Confusion_Matrix_Clean_Classes.csv
* RF_Variable_Importance.csv
* RF_Validation_Samples_2020_ESA_Reference.csv
* ESA2020_DW2020_Agreement.csv
* Validation_and_Uncertainty_Summary.csv

## Statistical Analysis Outputs

* State_ESV_Trend_Statistics.csv
* District_ESV_Trend_Statistics.csv
* District_ESV_Ranks_By_Year.csv
* District_Rank_Stability_Spearman.csv
* District_ESV_Inequality_Statistics.csv
* District_Ecosystem_Service_Driver_Contribution.csv
* Classwise_ESV_Contribution_By_Year.csv
* Classwise_ESV_Change_1990_2024.csv
* Landscape_Class_Stability_1990_2024.csv
* Exploratory_ANOVA_District_ESV_Across_Years.csv
* ESV_Coefficient_Sensitivity_CES.csv

---

# Manuscript Figures

The notebook automatically exports publication-quality:

* PNG
* TIFF (LZW compressed)
* PDF

at **600 dpi**.

### Major outputs

* Historical LULC maps
* Visual validation panels
* State ESV trend
* District ESV trend
* District hotspot ranking
* ESV gain–loss maps
* Transition impact figures
* Random Forest confusion matrix
* Class-wise RF accuracy
* Sensitivity analysis
* Statistical analysis figures

---

# Software Environment

## Google Earth Engine

Used for:

* Image processing
* Random Forest classification
* Spatial analysis

## Google Colab

Used for:

* Statistical analysis
* Figure generation
* Data export

## Python Packages

* earthengine-api
* geemap
* numpy
* pandas
* matplotlib
* scipy
* scikit-learn

---

# Reproducibility Statement

This repository contains:

* Complete source code
* Processed datasets
* Validation outputs
* Statistical outputs
* Publication figures

allowing full reproduction of all results reported in the manuscript.

---

# Supplementary Material

All CSV files contained within the `DATA/CSV/` directory constitute the supplementary data accompanying the manuscript.

These files include:

* LULC area statistics
* Ecosystem service value estimates
* Transition-based ESV impacts
* Validation metrics
* Random Forest accuracy assessment
* Sensitivity analysis
* Statistical analysis outputs
* Ecosystem service hotspot rankings

These supplementary files enable independent verification and reproduction of all reported results.

---

# Citation

If using this repository, please cite:

**Lourembam RM et al.**

*Remote Sensing-Based Assessment of Land Use/Land Cover Dynamics and Ecosystem Service Value Change in Manipur, Northeast India (1990–2024).*

Manuscript under review.

---

# Contact

**Dr. Romen Meitei Lourembam**
BRIC–Institute of Bioresources and Sustainable Development (IBSD)
Imphal, Manipur, India
