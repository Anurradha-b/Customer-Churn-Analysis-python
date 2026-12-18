# Customer-Churn-Analysis-python
Customer Churn and Customer Behaviour Analysis using Python, Pandas, NumPy, Matplotlib and Seaborn. Includes data cleaning, exploratory data analysis, visualization, customer segmentation and business insights. 
# 📊 Customer Churn & Customer Behaviour Analysis

## 📌 Project Overview

This project focuses on analysing customer churn and customer behaviour in a telecommunications company using Python.

Customer churn occurs when customers stop using a company's products or services and switch to another service provider.

The main objective of this project is to understand customer behaviour, identify customer segments associated with higher churn rates, and provide business recommendations that can help improve customer retention.

This project demonstrates an end-to-end data analytics workflow, starting from raw data exploration and cleaning to data visualization, customer segmentation and business insights.

---

## 🎯 Business Problem

A telecommunications company is experiencing customer loss. Management wants to understand why customers are leaving and which customer groups are more likely to discontinue their services.

The company needs data-driven insights to improve customer satisfaction, reduce churn and maintain long-term customer relationships.

### Business Objectives

1. Identify the total number of customers and churned customers.
2. Calculate the overall customer churn percentage.
3. Analyse customer churn across different contract types.
4. Understand the relationship between customer tenure and churn.
5. Analyse the impact of monthly charges on customer churn.
6. Identify customer groups associated with higher churn rates.
7. Analyse customer behaviour based on payment methods and internet services.
8. Segment customers based on their tenure.
9. Provide actionable business recommendations to improve customer retention.

---

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Python | Data analysis and programming |
| Jupyter Notebook | Writing and executing Python code |
| NumPy | Numerical operations |
| Pandas | Data manipulation and cleaning |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| GitHub | Project documentation and portfolio management |

---

## 📂 Dataset Information

**Dataset:** Telco Customer Churn Dataset

**File name:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`

The dataset contains telecommunications customer information, including:

- Customer identification
- Gender
- Senior citizen status
- Partner and dependent information
- Customer tenure
- Contract type
- Internet service
- Payment method
- Monthly charges
- Customer churn status

For this analysis, selected relevant columns were used to focus on customer behaviour and churn patterns.

---

## 🔍 Project Workflow

### 1. Data Loading and Exploration

- Imported the required Python libraries.
- Loaded the customer dataset using Pandas.
- Examined the first and last records.
- Checked dataset dimensions and column names.
- Used `info()`, `describe()` and `nunique()` to understand the dataset structure.
- Identified numerical and categorical columns.

### 2. Data Cleaning and Preprocessing

Performed data quality checks to prepare the dataset for analysis.

- Selected relevant columns.
- Checked missing values using `isnull()`.
- Practised missing value treatment using Mean, Median and Mode.
- Identified duplicate records using `duplicated()`.
- Removed duplicate records using `drop_duplicates()`.
- Inspected data types.
- Analysed potential outliers using statistical methods.
- Reviewed extreme values before deciding whether they should be retained.

### 3. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand customer behaviour and identify patterns.

**Univariate Analysis:**
- Customer churn distribution.
- Gender distribution.
- Contract type distribution.
- Monthly charges distribution.
- Customer tenure distribution.

**Bivariate Analysis:**
- Contract Type vs Churn.
- Gender vs Churn.
- Payment Method vs Churn.
- Monthly Charges vs Churn.
- Customer Tenure vs Churn.

### 4. Data Visualization

Used Matplotlib and Seaborn to create visual representations of customer behaviour.

Visualizations include:

- Count plots
- Histograms
- Box plots
- Heatmaps
- Multiple plots using subplots

These visualizations help identify differences between customer groups and understand churn patterns.

### 5. GroupBy and Aggregation Analysis

Used Pandas GroupBy and aggregation functions to summarize customer information.

Analyses included:

- Average monthly charges by contract type.
- Average customer tenure by churn status.
- Total customers by contract type.
- Multiple statistical aggregations using `agg()`.
- Minimum, maximum and average values.

### 6. Customer Churn Rate Analysis

Converted the Churn column into numerical values:

- No = 0
- Yes = 1

Calculated churn percentages to compare customer segments.

**Churn Rate Formula:**

Churn Rate = (Number of Churned Customers / Total Customers) × 100

Analysed churn percentages across:

- Contract types.
- Payment methods.
- Internet service categories.
- Customer tenure segments.

### 7. Multivariate Analysis

Analysed multiple variables together to understand customer behaviour.

Techniques used:

- Crosstab analysis.
- Pivot table analysis.
- Correlation analysis.
- Correlation heatmap.

Studied relationships between customer tenure, monthly charges and customer churn.

### 8. Customer Segmentation

Created customer segments based on tenure.

| Customer Segment | Tenure |
|---|---|
| New Customers | Up to 12 months |
| Regular Customers | Above 12 and up to 48 months |
| Long-term Customers | Above 48 months |

This segmentation helps understand customer lifecycle stages and identify groups that may require different retention strategies.

### 9. Business Insights and Recommendations

Based on the analysis, the project focuses on the following business strategies:

- Improve onboarding and early customer engagement.
- Investigate contract types associated with higher churn.
- Review payment methods and possible billing difficulties.
- Evaluate pricing and monthly charges.
- Introduce customer loyalty and retention programmes.
- Improve customer support and service experience.
- Monitor churn percentages across different customer segments.

---

## 📈 Key Business Questions Answered

1. How many customers are leaving the company?
2. What is the overall customer churn percentage?
3. Which contract types have higher churn rates?
4. Does customer tenure have a relationship with churn?
5. Are monthly charges different between retained and churned customers?
6. Does payment method have an association with customer churn?
7. Which internet service categories have higher churn percentages?
8. Which customer tenure segment needs more attention?
9. How can the company improve customer retention?

---

## 💡 Business Value of the Project

This analysis demonstrates how customer data can be used to support business decisions.

The insights can help a telecommunications company:

- Understand customer behaviour.
- Identify customer groups with higher churn rates.
- Improve customer retention strategies.
- Evaluate pricing and subscription plans.
- Improve customer engagement.
- Make data-driven business decisions.

---

## 📚 Python Concepts Practised

This project helped me apply the following Python and Pandas concepts:

- Variables and data types.
- Lists and data selection.
- Pandas DataFrames and Series.
- Data filtering and indexing.
- Missing value handling.
- Duplicate identification and removal.
- Data type conversion.
- Statistical analysis.
- GroupBy and aggregation.
- Lambda functions and conditional logic.
- Crosstab and pivot tables.
- Correlation analysis.
- Data visualization.
- CSV file export.

---

## 📁 Project Structure

```text
Customer-Churn-Analysis/
│
├── Customer Churn Analysis.ipynb
│
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── cleaned_customer_data.csv
│
└── README.md
```

---

## ⚙️ How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/your-username/Customer-Churn-Analysis.git
```

**Step 2:** Navigate to the project folder.

```bash
cd Customer-Churn-Analysis
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**Step 4:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open the Customer Churn Analysis notebook and execute the cells.

Make sure the dataset CSV file is available in the project directory and update the dataset path in the notebook if required.

---

## 🚀 Future Improvements

The project can be extended with:

- Interactive dashboards using Power BI.
- Advanced customer segmentation.
- SQL-based customer analysis.
- Machine learning models for churn prediction.
- Customer churn risk classification.
- Predictive analytics to identify customers who may leave.

---

## 👩‍💻 Author

**Anuradha Bawkar**

Aspiring Data Analyst | Python | SQL | Excel | Data Analytics

This project is part of my Data Analytics learning journey and demonstrates my practical understanding of data cleaning, exploratory data analysis, data visualization and business insights.

---

⭐ If you find this project useful, feel free to explore the notebook and share your feedback.

