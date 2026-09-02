# Ethereum Address Risk Analysis

A Data Science project focused on analyzing **Ethereum address behavior** to identify patterns associated with potentially risky activity.

The project explores transaction behavior, ERC20 token activity, smart-contract interactions, and behavioral indicators through **Exploratory Data Analysis (EDA)**, data preprocessing, and **Principal Component Analysis (PCA)**.

> **Domain:** Decentralized Finance (DeFi) · Blockchain Security · Risk Modeling · Data Science

---

## 🎯 Project Objectives

The main objective is to understand and characterize Ethereum addresses according to their transactional behavior and risk profile.

The project addresses several business and data-science objectives:

* 🔎 Identify potentially risky Ethereum addresses
* 🛡️ Support fraud and operational-risk analysis
* 📊 Segment addresses according to their activity profiles
* 🚨 Identify anomalous transactional behaviors
* 🧠 Understand the behavioral factors associated with risky addresses
* 📉 Reduce dimensionality and multicollinearity before predictive modeling

The `FLAG` variable represents the target class:

* `0` → Normal address
* `1` → Risky address

---

## 📊 Dataset

The dataset contains **9,841 Ethereum addresses** and transactional/behavioral variables describing their activity.

The features cover several categories:

### Transaction behavior

* Number of sent and received transactions
* Transaction values
* Average, minimum and maximum transaction values
* Time between transactions
* Total transaction count

### Ethereum activity

* Total Ether sent
* Total Ether received
* Ether balance
* Ether sent to contracts

### Smart contracts

* Number of created contracts
* Transactions involving contracts
* Contract-related transaction values

### ERC20 activity

* ERC20 transaction counts
* ERC20 Ether/token volumes
* Unique sending and receiving addresses
* Unique tokens
* ERC20 contract interactions
* Most frequently sent/received token types

### Target

`FLAG` is used as the risk indicator.

The dataset contains:

| Class        | Addresses | Percentage |
| ------------ | --------: | ---------: |
| Normal (`0`) |     7,662 |     77.86% |
| Risky (`1`)  |     2,179 |     22.14% |

This represents a **3.52:1 class imbalance**.

---

## 🔬 Methodology

The analysis follows a structured Data Science pipeline:

```text
Raw Ethereum Data
       │
       ▼
Exploratory Data Analysis
       │
       ├── Data structure
       ├── Missing values
       ├── Distributions
       ├── Outliers
       ├── Categorical variables
       └── Correlations
       │
       ▼
Data Preprocessing
       │
       ├── Remove identifiers
       ├── Handle missing values
       ├── Encode categorical variables
       └── Standardize numerical features
       │
       ▼
Principal Component Analysis
       │
       ├── Dimensionality reduction
       ├── Multicollinearity reduction
       ├── 2D visualization
       └── Feature interpretation
       │
       ▼
Future Risk Modeling
       │
       ├── Classification
       ├── Clustering
       ├── Anomaly Detection
       └── Explainability
```
