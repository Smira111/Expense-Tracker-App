# 💰 Expense Tracker App — Data Science Project

> A complete data-driven expense tracking system with dynamic Streamlit dashboard, synthetic data generation, EDA, and financial insights.

[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-red?logo=streamlit)](https://streamlit.io)
[![Pandas](https://img.shields.io/badge/Pandas-2.0+-green?logo=pandas)](https://pandas.pydata.org)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

---

## 📌 Project Overview

The **Expense Tracker App** is an end-to-end data science project that helps users:
- Track daily expenses across multiple categories
- Visualize spending patterns and trends
- Compare income vs expenses month-over-month
- Detect overspending with budget alerts
- Generate automatic financial insights

This project simulates how FinTech companies like **CRED, Google Pay, Mint, Paytm** analyze user financial data.

---

## 🎯 Problem Statement

Individuals and businesses struggle to:
- Understand where their money goes each month
- Identify overspending categories
- Plan budgets based on historical trends
- Get actionable insights from raw transaction data

---

## 💡 Solution

A Python-powered data pipeline that:
1. Generates/ingests expense data
2. Cleans and preprocesses it
3. Performs EDA and feature engineering
4. Visualizes insights via an interactive dashboard

---

## 🛠️ Tech Stack

| Layer | Tools |
|-------|-------|
| Language | Python 3.10+ |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Dashboard | Streamlit |
| Data Storage | CSV (synthetic/uploaded) |

---

## 📁 Folder Structure

```
Expense-Tracker-App/
│
├── data/
│   ├── expenses.csv              ← Raw synthetic dataset
│   └── cleaned_expenses.csv     ← Cleaned + feature-engineered data
│
├── src/
│   ├── generate_data.py         ← Synthetic data generator
│   ├── clean_data.py            ← Cleaning & preprocessing
│   └── eda.py                   ← EDA + chart generation
│
├── outputs/
│   └── insights_summary.csv     ← Key financial insights
│
├── images/
│   ├── category_bar.png
│   ├── expense_pie.png
│   ├── monthly_trend.png
│   ├── weekday_counts.png
│   └── payment_method.png
│
├── app.py                       ← 🚀 Streamlit Dashboard
├── main.py                      ← Pipeline runner
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation & Setup

### Step 1: Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/Expense-Tracker-App.git
cd Expense-Tracker-App
```

### Step 2: Create virtual environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Mac/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install dependencies
```bash
pip install -r requirements.txt
```

---

## 🚀 How to Run

### Option A: Run full pipeline (generate + clean + EDA)
```bash
python main.py
```

### Option B: Run Streamlit dashboard directly
```bash
streamlit run app.py
```

The dashboard opens at `http://localhost:8501`

---

## 📊 Dashboard Features

| Feature | Description |
|---------|-------------|
| 📂 Upload CSV | Use your own expense data |
| 🔍 Live Filters | Filter by month, category, type, payment method |
| ➕ Add Expense | Log new transactions in the sidebar |
| 📊 KPI Cards | Total expense, income, savings, budget status |
| 🥧 Pie Chart | Category-wise expense distribution |
| 📈 Line Chart | Monthly income vs expense vs budget |
| 🗓️ Heatmap | Category × Month spending matrix |
| 🧠 Auto Insights | AI-generated financial observations |
| ⬇️ Download | Export filtered data as CSV |

---

## 📸 Key Outputs

- Category-wise bar chart
- Monthly trend line chart (income vs expense vs budget)
- Expense distribution pie chart
- Weekday transaction heatmap
- Payment method breakdown
- Financial health savings rate gauge
- Auto-generated insights panel

---

## 🎓 Interview Questions This Project Covers

1. What is an expense tracker and why is it useful?
2. How did you handle missing/inconsistent data?
3. What kind of feature engineering did you perform?
4. How do you detect overspending in the data?
5. What is your tech stack and why did you choose it?
6. How did you build the interactive dashboard?
7. How would you extend this with machine learning?
8. What real-world FinTech applications use similar systems?
9. How did you generate synthetic data for testing?
10. What are the key business insights your project generates?

---

## 🚀 Future Improvements

- [ ] Bank API integration (Plaid, Razorpay)
- [ ] ML-based spend prediction (ARIMA, Prophet)
- [ ] Budget alerts via email/SMS
- [ ] Mobile app (Flutter/React Native)
- [ ] OCR receipt scanning
- [ ] Financial goal tracking module
- [ ] Multi-user support with authentication

---

## 👤 Author

Built for **Data Science / Data Analyst / Business Analyst** portfolio and placement preparation.

---

## 📄 License

MIT License — free to use and modify for educational purposes.
