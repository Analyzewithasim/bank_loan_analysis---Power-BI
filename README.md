# bank_loan_analysis---Power-BI

**Bank Loan Analysis Dashboard** built in **Power BI** to help lending teams track loan applications, funded amounts, repayments, and risk factors.  
The dashboard provides insights into **month-to-date (MTD), year-to-date (YTD), and month-over-month (MoM)** trends while classifying loans into **Good vs Bad categories**, enabling better **risk management and profitability monitoring**.

## 🎯 Business Problem
Banks process thousands of loan applications monthly, but not all loans are profitable or safe.  
The challenge was to identify:
- Why YTD performance was lagging in certain areas.
- Which customer segments carried higher loan default risks.
- How loan demand and funding trends compared month-over-month.
---
## ✅ Goals of the Dashboard
- Monitor **Total Loan Applications, Funded Amounts, Amount Received, Average Interest Rate, and Debt-to-Income (DTI)**.  
- Compare **current vs previous performance** using MTD, PMTD, YTD, and MoM metrics.  
- Segment loans into **Good vs Bad** to evaluate portfolio quality.  
- Provide **interactive analysis** by loan purpose, state, term, employee length, and home ownership.
---
## 🛠️ Key Features & Measures

### 📌 Loan Applications
```DAX
Total Loan Applications = COUNT(financial_loan[id])

MTD Loan Applications =
CALCULATE(TOTALMTD([Total Loan Applications], 'Date Table'[Date]))

PMTD Loan Applications =
CALCULATE([Total Loan Applications],
    DATESMTD(DATEADD('Date Table'[Date], -1, MONTH))
)

MoM Loan Applications =
([MTD Loan Applications] - [PMTD Loan Applications]) / [PMTD Loan Applications]
```
### 📌 Funded Amount
```
Good Loan % =
CALCULATE([Total Loan Applications],
    financial_loan[Good vs Bad Loan] = "Good Loan"
) / [Total Loan Applications]

Bad Loan % =
CALCULATE([Total Loan Applications],
    financial_loan[Good vs Bad Loan] = "Bad Loan"
) / [Total Loan Applications]
```
### 📌 Averages (Interest Rate & DTI)
```
Avg Interest Rate = AVERAGE(financial_loan[int_rate])
Avg DTI = AVERAGE(financial_loan[dti])
```
---
## 📸 Dashboard Previews
### Summary Dashboard
![Dashboard 1](https://github.com/Analyzewithasim/bank_loan_analysis---Power-BI/blob/main/Summary.png)

### Overview Dashboard
![Dashboard 2](https://github.com/Analyzewithasim/bank_loan_analysis---Power-BI/blob/main/Overview.png)

### Details Dashboard
![Dashboard 3](https://github.com/Analyzewithasim/bank_loan_analysis---Power-BI/blob/main/Details.png)

---
## 📂 Project Structure
- **Data Source**: financial_loan.csv.  
- **Power BI File**: `Project.pbix`  
- **Documentation**: Includes SQL queries, data dictionary, and domain knowledge notes.
---
## 🔑 Insights Delivered
- Identified **rising loan applications** but slower funding approvals, signaling stricter lending policies.  
- Highlighted **high-risk categories** (states & purposes with more bad loans).  
- Observed **increasing average DTI**, indicating higher borrower risk.  
- Enabled **data-driven decisions** to balance growth with portfolio safety.
## 💼 Business Impact
- Improved **portfolio monitoring** by separating good vs bad loans.  
- Enhanced **risk assessment** for better credit policy decisions.  
- Supported **profitability optimization** by aligning approvals with safer loan categories.
---
## 🧑‍💻 Tech Stack
- **Power BI** (Data Modeling, DAX, Interactive Visuals)  
- **SQL** (Data extraction & KPI logic validation)
---
## 📢 About Me
I’m a **Data Analyst** skilled in **Power BI, SQL, Python, Excel, and Data Modeling**, passionate about turning raw data into actionable insights.  
Let’s connect: [LinkedIn](https://www.linkedin.com/in/analyzewithasim/)  
