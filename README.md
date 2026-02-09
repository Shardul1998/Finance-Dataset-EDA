# Credit Default Risk – Exploratory Data Analysis (Python)

## Project Overview
This project focuses on performing **Exploratory Data Analysis (EDA)** on a financial credit default dataset to understand patterns and factors associated with customer default behavior. The analysis aims to extract meaningful insights that can support risk assessment and serve as a foundation for predictive modeling.

The dataset reflects a **real-world credit risk scenario**, where default events are rare and financial behavior plays a key role in determining risk.

---

## Dataset
- **Source:** Kaggle  
- **Link:** https://www.kaggle.com/datasets/mdraiesh9648/financial-dataset?select=Default.csv  
- **File Used:** `Default.csv`

### Dataset Description
The dataset contains **10,000 customer records** with the following variables:
- `default` – Whether the customer defaulted (Yes / No)
- `student` – Student status (Yes / No)
- `balance` – Credit card balance
- `income` – Annual income

---

## Tools & Technologies
- **Python**
- **Pandas & NumPy** – data manipulation
- **Matplotlib & Seaborn** – data visualization
- **Jupyter Notebook** – analysis workflow

---

## Analysis Performed
The EDA covers:
- Data cleaning and preprocessing
- Missing value and data quality checks
- Univariate analysis (distributions of income, balance, default)
- Bivariate analysis (balance vs default, income vs default, student vs default)
- Multivariate analysis (income vs balance colored by default)
- Correlation analysis using a heatmap

---

## Key Insights
- **Default is a rare event**, resulting in a highly imbalanced target variable.
- **Credit balance is the strongest indicator of default risk**, showing a clear separation between defaulters and non-defaulters.
- **Income alone has limited predictive power**, with significant overlap between default groups.
- **Student status shows minor variation**, suggesting it may interact with financial variables rather than act as a standalone predictor.

---

## Conclusion
The exploratory analysis highlights that **financial behavior, particularly credit utilization, is more influential than demographic attributes** in explaining default risk. These insights provide a strong foundation for building classification models such as logistic regression while accounting for class imbalance.


