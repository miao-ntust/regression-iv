# Regression Datasets for Closed-Form Implied Volatility Formulas  

This repository provides the regression datasets used in our paper on enhancing the applicability of Li’s (2008) closed-form implied volatility (IV) formula via a two-stage regression framework.

---

## Overview

Due to subrange modeling, four regression-based formulas are developed:

- RF : Full-range model
- RA : Subrange A model
- RB : Subrange B model
- RC : Subrange C model

The rules and domain ranges for these models follow **Table 6 in the paper**.

Each formula is constructed using a **two-stage regression framework**, and since the datasets differ between stages, separate CSV files are provided.

---

## Files in This Repository

Eight CSV files are included:

| Model | Stage 1 | Stage 2 |
|-------|---------|---------|
| Full-range | RF1.csv | RF2.csv |
| Subrange A | RA1.csv | RA2.csv |
| Subrange B | RB1.csv | RB2.csv |
| Subrange C | RC1.csv | RC2.csv |

### Naming Convention

Filename format:

ModelName + StageNumber

Examples:
- RF1.csv → Full-range, Stage 1
- RA2.csv → Subrange A, Stage 2

---

## Stage 1 Regression (Equation 11 in the paper)

Stage 1 estimates integrated volatility v̂ as a polynomial in y, conditional on (τ, x).

Regression form:

v̂ = α₀(τ, x) + α₁(τ, x)·y + α₂(τ, x)·y² + α₃(τ, x)·y³ + α₄(τ, x)·y⁴  

### Stage 1 Dataset Columns

Each Stage 1 CSV file (RF1.csv, RA1.csv, RB1.csv, RC1.csv) contains:

- tau  → τ (time to maturity)
- x    → moneyness
- y    → standardized price variable
- v_hat → fitted integrated volatility v̂

---

## Stage 2 Regression (Equation 13 in the paper)

Stage 2 models the Stage 1 coefficients α₀ through α₄ as functions of (τ, x).

Regression specification:

αᵢ(τ, x) = Σⱼ (aᵢⱼ + bᵢⱼ·τ^(1/m) + cᵢⱼ·τ^(-1/n)) · |x|ʲ

### Stage 2 Dataset Columns

Each Stage 2 CSV file (RF2.csv, RA2.csv, RB2.csv, RC2.csv) contains:

- tau     → τ
- x       → moneyness
- alpha0  → α₀(τ, x)
- alpha1  → α₁(τ, x)
- alpha2  → α₂(τ, x)
- alpha3  → α₃(τ, x)
- alpha4  → α₄(τ, x)

---

## Notes

- All variables τ, x, y, and v̂ follow the definitions provided in the paper.
- Subrange boundaries and sampling grids are described in Table 6.
- These datasets are provided solely for replication and academic verification purposes.

---

## Citation

If you use these datasets in academic research, please cite the corresponding paper.

---

## Contact

For questions regarding replication or dataset structure, please contact the authors listed in the paper.
