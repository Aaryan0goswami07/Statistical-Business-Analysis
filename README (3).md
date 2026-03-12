# 📊 Week 7: Statistical Business Analysis
## Introduction to Statistics for Data Science

A comprehensive statistical analysis project demonstrating hypothesis testing, correlation analysis, confidence intervals, and regression modeling.

---

## 🎯 Project Overview

This project applies statistical methods to real business data to derive actionable insights.

**Datasets:**
- sales_data.csv (100 transactions)
- customer_churn.csv (500 customers)

**Key Analyses:**
✅ Descriptive statistics (mean, median, std dev, skewness, kurtosis)  
✅ 3 hypothesis tests (ANOVA, t-tests)  
✅ Correlation analysis (Pearson correlation)  
✅ 95% confidence intervals  
✅ Linear regression analysis  

---

## 📁 Repository Structure

```
week7_statistics/
├── statistical_analysis.ipynb   # Jupyter Notebook (19 cells, 7-day structure)
├── sales_data.csv                # Sales transactions dataset
├── customer_churn.csv            # Customer churn dataset
├── statistical_report.pdf        # Comprehensive PDF report
├── hypothesis_tests_results.txt  # Hypothesis test results
├── requirements.txt              # Python dependencies
└── README.md                     # This file
```

---

## 🚀 Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Open Jupyter Notebook
jupyter notebook statistical_analysis.ipynb
```

---

## 📊 Key Statistical Findings

### Descriptive Statistics
- **Mean Sales:** $123,650 ± $100,161
- **Median Sales:** $97,956
- **Coefficient of Variation:** 81% (high variability)
- **Skewness:** 0.88 (right-skewed distribution)

### Hypothesis Testing Results

**Test 1: Regional Sales Comparison (ANOVA)**
- H₀: Mean sales equal across regions
- Result: **No significant difference** (p=0.097)
- Conclusion: Uniform pricing strategy is justified

**Test 2: Churn vs Tenure (T-test)**
- H₀: Tenure is equal for churned/non-churned
- Result: **Highly significant** (p<0.001)
- Finding: Churned customers have 6 months tenure vs 40 months
- Action: Target customers with <6 months tenure

**Test 3: Customer Value Analysis (T-test)**
- H₀: High-value and low-value customers order same quantity
- Result: **Highly significant** (p<0.001)
- Finding: High-value customers order 6.4 units vs 3.1 units
- Action: Implement volume-based promotions

### Correlation Analysis
- **Quantity ↔ Total_Sales:** r=0.688 (Moderate positive)
- **Price ↔ Total_Sales:** r=0.646 (Moderate positive)
- **Tenure ↔ TotalCharges:** r=-0.006 (No correlation)

### Confidence Intervals (95%)
- **Total Sales:** $123,650 ± $19,874 [$103,776, $143,525]
- **Quantity:** 4.78 ± 0.51 [4.27, 5.29]
- **Tenure:** 36.5 ± 1.8 months [34.7, 38.4]

### Regression Analysis
- **Model:** Sales = -$3,639 + $26,630 × Quantity
- **R²:** 0.474 (47.4% variance explained)
- **Interpretation:** Each additional unit adds $26,630 in revenue
- **Significance:** p<0.001 (Highly significant)

---

## 🎯 Business Recommendations

1. **Volume-Based Promotions**
   - Each additional unit adds $26,630 in revenue
   - Implement tiered pricing: 5+ units = 10% off

2. **Churn Prevention**
   - Churn rate: 10.6%
   - Critical period: <6 months tenure
   - Action: Onboarding program + 3-month check-in

3. **Customer Segmentation**
   - High-value customers order 2× more (6.4 vs 3.1 units)
   - Create VIP program for high-volume buyers

4. **Regional Strategy**
   - No significant regional differences (p=0.097)
   - Maintain uniform pricing across regions
   - Focus marketing spend on high-potential customers

5. **Sales Forecasting**
   - Use regression model: Sales = -$3,639 + $26,630 × Quantity
   - 47.4% accuracy for sales prediction
   - Track variance for model refinement

---

## 🛠️ Technical Stack

**Libraries:**
- pandas 2.0+ — Data manipulation
- scipy 1.11+ — Statistical tests
- numpy 1.24+ — Numerical computations
- matplotlib 3.7+ — Visualization
- seaborn 0.12+ — Statistical plots

**Statistical Methods:**
- Descriptive statistics
- D'Agostino-Pearson normality test
- Pearson correlation coefficient
- One-way ANOVA (F-test)
- Independent samples t-test
- 95% confidence intervals
- Linear regression (OLS)

---

## 📈 Methodology

### Day 1: Descriptive Statistics
Calculate mean, median, mode, standard deviation, variance, skewness, kurtosis, coefficient of variation

### Day 2: Distribution Analysis
Test for normality, create histograms, analyze distribution shape

### Day 3: Correlation Analysis
Calculate Pearson correlation, create correlation matrix, interpret relationships

### Day 4: Hypothesis Testing
Formulate null/alternative hypotheses, perform ANOVA and t-tests, interpret p-values

### Day 5: Confidence Intervals
Calculate 95% CI, determine margin of error, interpret results

### Day 6: Regression Analysis
Perform linear regression, calculate R², assess model fit, interpret coefficients

### Day 7: Business Insights
Translate statistical findings into actionable business recommendations

---

## 📦 Deliverables

✅ statistical_analysis.ipynb (19 cells)  
✅ statistical_report.pdf (comprehensive report)  
✅ hypothesis_tests_results.txt (all test results)  
✅ sales_data.csv & customer_churn.csv  
✅ Complete documentation  

---

## 📧 Support

**Course:** Week 7 — Introduction to Statistics  
**Project:** Statistical Business Analysis  
**Python:** 3.9+  
**Key Focus:** Hypothesis testing, correlation, regression

---

**For detailed statistical methodology, see statistical_report.pdf**
