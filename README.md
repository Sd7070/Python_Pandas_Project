# 🏦 Banking Data Analysis Project

## 📌 Project Overview
This project is a comprehensive analysis of a banking dataset using **Python** and **Pandas**. The goal is to derive actionable business insights from customer, account, transaction, and loan data. The analysis covers data cleaning, customer segmentation, transaction behavior, credit risk assessment, and cross-selling opportunities.

## 📂 Project Structure
```
├── Datasets/                 # Contains the raw CSV files
│   ├── bank_customers.csv    # Customer demographics
│   ├── bank_accounts.csv     # Account details and balances
│   ├── bank_transactions.csv # Transaction logs
│   ├── bank_loans.csv        # Loan information
├── Pandas_Project.ipynb      # Main Jupyter Notebook with analysis code
├── Project_QA_Report.pdf     # Generated PDF report with answers to business questions
├── README.md                 # Project documentation
└── .gitignore                # Files to ignore in version control
```

## 📊 Analysis Workflow
The analysis is structured into **7 Levels**, progressing from basic cleaning to advanced insights:

1.  **Data Cleaning & Preparation**: Handling missing values (e.g., Age), standardizing categorical data (Gender), and fixing data types.
2.  **Customer Analysis**: Analyzing customer demographics, age distribution, and city-wise density.
3.  **Account Analysis**: Evaluating account balances, active vs. inactive accounts, and identifying high-net-worth individuals (HNIs).
4.  **Transaction Analysis**: Analyzing credit/debit patterns, channel usage (UPI vs. NetBanking vs. ATM), and monthly trends.
5.  **Loan Analysis**: Assessing loan portfolio, default rates by loan type, and interest rate distribution.
6.  **Cross-Dataset Insights**: Merging datasets to find high-value customers, cross-sell targets, and risky borrowers.
7.  **Advanced Pandas**: Using complex `groupby`, `merge`, and `apply` operations for deeper analysis.

## 🔑 Key Business Insights & Scenarios
This project addresses specific business scenarios (detailed in `Project_QA_Report.pdf`):

- **Scenario 1: Customer Profitability**
  - **Finding:** Identified top high-net-worth customers for premium wealth management.
  - **Action:** Target top 10% of customers (Balance > ₹300k).

- **Scenario 2: Loan Risk Management**
  - **Finding:** **Education Loans** have the highest default rate (**26.18%**), making them the riskiest segment.

- **Scenario 3: Digital Transformation**
  - **Finding:** Digital channels (UPI + NetBanking) account for **51%** of transactions.
  - **Action:** Strategy to migrate the remaining 49% of physical users to digital platforms.

- **Scenario 4: Cross-Sell Strategy**
  - **Finding:** Identified customers with high savings balances (> ₹150k) but **no active loans**.
  - **Target:** Specific customers like Amit (Pune) and Rohit identified for loan offers.

- **Scenario 5: Branch Expansion**
  - **Finding:** **Bangalore** and **Mumbai** have the highest customer density.
  - **Action:** Prioritize these cities for new branch openings.

- **Scenario 6: Fraud Detection**
  - **Finding:** Used IQR (Interquartile Range) to detect 49 anomalies (transactions > ₹15,048).

## 🚀 How to Run
1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    ```
2.  **Install dependencies**:
    ```bash
    pip install pandas matplotlib notebook fpdf
    ```
3.  **Run the Notebook**:
    - Open `Pandas_Project.ipynb` in Jupyter Notebook or JupyterLab.
    - Run all cells to reproduce the analysis.

## 🛠 Technologies Used
- **Python**
- **Pandas** (Data Manipulation)
- **Matplotlib** (Visualization)
- **Jupyter Notebook** (Interactive Analysis)
- **FPDF** (Report Generation)

## 📜 License
This project is for educational purposes.
