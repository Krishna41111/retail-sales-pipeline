# Apex Retail: End-to-End Data Pipeline Portfolio 📊

Welcome to the data cleaning and analysis pipeline portfolio for Apex Retail! This repository contains the complete interactive Jupyter notebook and dataset tracking the entire operational workflow.

## 🚀 Portfolio Overview
Sarah, Lead Data Analyst at Apex Retail, tasked us with analyzing and standardizing daily sales exports. Our ERP system dumps daily transactions that are highly messy—containing duplicated transactions, inconsistent regional casing, null totals, and incorrect data formats.

This pipeline successfully:
- **Inspected & Audited** the shape and schema of the raw transaction records.
- **De-Duplicated & Cleansed** ERP values down to a clean, unique dataset.
- **Standardized Text Fields** across operational segments and regions.
- **Transformed & Fixed** empty transactional totals using custom product units and quantities.
- **Engineered Analytics Dimensions** including Month periods, price segments, weekend category flags, and high-value indicators.
- **Performed Advanced EDA** on Category Revenue, Customer Lifetime Value (CLV), Return Rate Ratios, and Price Volatility.
- **Generated Visualizations** outlining daily sales trends, regional distribution, unit-pricing boxplots and scatter plots.

---

## 📁 Repository Structure
- **`retail_pipeline.ipynb`**: The interactive Jupyter notebook containing the chronological challenges, code solutions, step-by-step descriptions, and outputs.
- **`retail_data_raw.csv`**: The messy ERP transactional sales database used as the raw dataset.

---

## 🛠️ How to Run Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/Krishna41111/retail-sales-pipeline.git
   ```
2. Install Python dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Startup Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open and run all cells in `retail_pipeline.ipynb`!

---

*This portfolio was created dynamically via the Data Analyst Training Hub portfolio publisher.*