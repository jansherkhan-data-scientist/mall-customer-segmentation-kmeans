# 🛍️ Mall Customer Segmentation using K-Means Clustering

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Machine Learning](https://img.shields.io/badge/Machine-Learning-green.svg)](https://scikit-learn.org/)
[![KMeans](https://img.shields.io/badge/Algorithm-K--Means-orange.svg)](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📋 Project Overview

This project applies **K-Means clustering**, an unsupervised machine learning algorithm, to segment mall customers based on their **annual income** and **spending score**. The goal is to identify distinct customer groups to enable targeted marketing strategies and improve business decision-making.

### Key Question
> *"How can we group mall customers into meaningful segments to optimize marketing efforts and maximize ROI?"*

## 🎯 Business Problem

Malls and retail businesses need to understand their customers better to:
- Personalize marketing campaigns
- Optimize product placement and inventory
- Increase customer lifetime value
- Reduce marketing waste and costs
- Improve customer satisfaction through relevant offers

## 📊 Dataset

**Source:** Mall Customers Dataset (200 customer records)

| Feature | Description | Range |
|---------|-------------|-------|
| CustomerID | Unique customer identifier | 1-200 |
| Gender | Male / Female | - |
| Age | Customer age in years | 18-70 |
| Annual Income (k$) | Yearly income in thousands | $15k - $137k |
| Spending Score (1-100) | Customer spending behavior score | 1 (low) - 100 (high) |

## 🔧 Methodology

### Steps Performed:

1. **Data Loading & Exploration**
   - Loaded CSV dataset using pandas
   - Checked for missing values (none found)
   - Performed statistical analysis on all features

2. **Feature Selection**
   - Selected `Annual Income (k$)` and `Spending Score (1-100)`
   - These two features best represent customer purchasing power and behavior

3. **K-Means Clustering**
   - Used `n_clusters = 5` (optimal number for this dataset)
   - Applied `random_state = 42` for reproducible results
   - Used `n_init = 10` to ensure convergence
   - Trained model on all 200 customers

4. **Analysis & Visualization**
   - Plotted clusters with centroids using matplotlib
   - Analyzed each segment's demographic characteristics
   - Generated actionable business recommendations

## 📈 Results

### Customer Segments Identified:

| Cluster | Segment Name | Size | Avg Income | Spending Score | Gender (F/M) |
|---------|--------------|------|------------|----------------|--------------|
| 0 | Standard Customers | 42 (21%) | $55k | 49 | 24 / 18 |
| 1 | Premium Spenders | 44 (22%) | $87k | 82 | 22 / 22 |
| 2 | Impulse Buyers | 35 (17.5%) | $26k | 79 | 27 / 8 |
| 3 | Conservative Spenders | 39 (19.5%) | $88k | 17 | 21 / 18 |
| 4 | Budget Shoppers | 40 (20%) | $26k | 21 | 23 / 17 |

### Key Insights:

1. **22% of customers (44 people)** are premium spenders with high income - ideal for luxury product marketing
2. **17.5% are impulse buyers** with low income but high spending - potential debt risk, need financial flexibility
3. **Females dominate** the high-spending low-income group (27 vs 8 males) - targeted campaigns for young women
4. Two "problematic" segments identified:
   - High income / Low spending → Engagement issue (39 customers)
   - Low income / High spending → Financial risk (35 customers)

## 💡 Business Recommendations

| Segment | Recommended Strategy |
|---------|---------------------|
| **Premium Spenders** (Cluster 1) | Exclusive loyalty program, early access to new products, premium product lines, VIP events |
| **Impulse Buyers** (Cluster 2) | "Buy Now, Pay Later" options, flash sales, limited-time offers, installment plans |
| **Conservative Spenders** (Cluster 3) | Educational content, product value demonstrations, free samples, testimonials |
| **Budget Shoppers** (Cluster 4) | Discount clubs, bundle deals, economy product line, price-match guarantees |
| **Standard Customers** (Cluster 0) | Email newsletters, occasional coupons, standard loyalty points, seasonal promotions |

## 📸 Visualizations

### Customer Segments Plot
*[The scatter plot showing 5 distinct clusters with centroids marked in red]*

The visualization clearly shows:
- 5 well-separated customer groups
- Centroids (cluster centers) marked with red X
- Clear patterns of income vs spending behavior

### Cluster Distribution
*[Bar chart showing the size of each customer segment]*

Distribution is fairly balanced, with each cluster representing 17.5% to 22% of total customers.

## 🚀 How to Run

### Prerequisites:
```bash
Python 3.8 or higher
pip (Python package manager)
