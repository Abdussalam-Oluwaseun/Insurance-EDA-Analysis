# Insurance EDA Analysis

## Overview

This project analyzes the relationship between policyholder attributes and insurance charges. The goal is to identify which factors contribute most strongly to high-cost claims and uncover patterns that can support better risk assessment and decision-making.

The dataset analyzed in this project represents a total of **$17.76M** in insurance charges.

## Objective

The analysis was designed to decode the complex relationship between customer demographics, lifestyle indicators, and medical insurance charges. Special attention was given to understanding how age, smoking habits, BMI, region, and family size affect overall cost exposure.

## Technical Process

### Data Cleaning and Preprocessing

- Categorized continuous age values into life-stage groups: **Teenager, Young Adult, Adult, Middle-Aged, Senior, and Elderly**.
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

Smoking status emerged as the strongest driver of higher insurance charges. Gender distribution was relatively balanced overall, but the smoking population skewed more male, which increased the risk profile for that segment.

### 2. BMI and Regional Cost Patterns

The **Southeast** region recorded the highest total charges. This appears to align with the region also showing the highest average BMI, suggesting a meaningful relationship between regional health indicators and insurance liability.

### 3. The Children Paradox

An inverse relationship appeared between number of children and insurance charges: policyholders with more children tended to have lower charges. This may point to more conservative risk behavior or policy-selection differences among families and could be relevant for future product strategy.

### 4. Age Dynamics

Most policyholders were concentrated in the **Young to Middle-Aged** categories, but average BMI peaked in the **Senior** and **Elderly** groups at **31.66 to 31.79**. These groups may represent strong candidates for health-intervention or targeted wellness campaigns.

## Tools Used

- **Language:** Python (Google Colab)
- **Libraries:** Pandas, Matplotlib, Seaborn

## Project File

- `EDA_on_Insurance_Data.ipynb` — main notebook containing the exploratory data analysis.

## Summary

This project shows that insurance charges are driven most heavily by smoking behavior, BMI, age, and regional health patterns. The findings provide a practical foundation for pricing strategy, customer segmentation, and preventive health initiatives.