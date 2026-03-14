# Insurance EDA Analysis

## Overview

This project analyzes the relationship between policyholder attributes and insurance charges. The goal is to identify which factors contribute most strongly to high-cost claims and uncover patterns that can support better risk assessment and decision-making.

The dataset analyzed in this project represents a total of **$17.76M** in insurance charges.

## Objective

The analysis was designed to decode the complex relationship between customer demographics, lifestyle indicators, and medical insurance charges. Special attention was given to understanding how age, smoking habits, BMI, region, and family size affect overall cost exposure.

## Technical Process

### Data Cleaning and Preprocessing

- Categorized continuous age values into life-stage groups: **Teenager, Young Adult, Adult, Middle-Aged Adult, Senior Adult, and Elderly**.
- Prepared grouped views of the dataset to make cost and risk trends easier to visualize and interpret.

### Analysis

- Performed segmented comparisons between **smokers and non-smokers**.
- Conducted **regional analysis** to identify geographic differences in insurance charges.
- Explored the relationship between **number of children**, **BMI**, **age groups**, and **charges**.

### Visualization

- Built a **dual-axis visualization** to compare the number of smokers with average BMI across age categories.
- Used visual analysis to highlight how health risk factors increase with age and how they align with charge patterns.

## Key Insights and Discoveries

### 1. Smoker Premium

Smoking status emerged as the strongest driver of higher insurance charges. Gender distribution was relatively balanced overall, but the smoking population skewed more male in the notebook output, with **159 male smokers** versus **115 female smokers**.

### 2. BMI and Regional Cost Patterns

The **Southeast** region recorded the highest total charges at **$5,363,689.76**. It also showed the highest average BMI at **33.36**, suggesting a meaningful relationship between regional health indicators and insurance liability.

### 3. The Children Paradox

An inverse relationship appeared between number of children and insurance charges: policyholders with more children tended to have lower charges. This may point to more conservative risk behavior or policy-selection differences among families and could be relevant for future product strategy.

### 4. Age Dynamics

Most policyholders were concentrated in the **Young Adult** and **Middle-Aged Adult** categories. In the smoker-focused age analysis, average BMI peaked in the **Senior Adult** and **Elderly** groups at **31.66** and **31.79**, respectively. In the overall age-category BMI view, the highest averages appeared in **Senior Adult** and **Elderly** as well, at approximately **31.51** and **32.02**. These groups may represent strong candidates for health-intervention or targeted wellness campaigns.

## Tools Used

- **Language:** Python (Google Colab)
- **Libraries:** Pandas, Matplotlib, Seaborn, ydata-profiling
- **Notebook utilities:** Jupyter widgets extension for interactive profiling output

## Project File

- `EDA_on_Insurance_Data.ipynb` — main notebook containing the exploratory data analysis.

## Summary

This project shows that insurance charges are driven most heavily by smoking behavior, BMI, age, and regional health patterns. The notebook also points to an inverse relationship between number of children and charges, which may be useful for family-oriented pricing or product strategy. Overall, the findings provide a practical foundation for pricing strategy, customer segmentation, and preventive health initiatives.