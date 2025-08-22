# Online Shopping Dataset - Pandas Assignment

This project involves data cleaning, analysis, and visualization using the Pandas library in Python. The dataset is related to customer transactions in an online shopping context.

## 📁 Dataset

- File: `data.csv`
- Rows: ~52,000
- Contains information like:
  - CustomerID
  - Gender
  - Location
  - Transaction_Date
  - Product_SKU, Description, Quantity
  - Online/Offline Spend
  - Discount, Coupon, GST, Delivery Charges

## ✅ Tasks Completed

1. **Data Loading**
   - Loaded the CSV file into a Pandas DataFrame

2. **Exploration**
   - Displayed head, dtypes, and summary statistics using `.describe()`

3. **Data Cleaning**
   - Handled missing values:
     - Numeric columns: filled with mean, median, or 0
     - Categorical columns: filled with mode or placeholder values like `'NoCode'`, `'UNKNOWN_SKU'`

4. **Data Analysis**
   - Created new column `'Total'` = `Online_Spend + Offline_Spend`
   - Filtered and sorted data
   - Grouped by categorical columns and calculated means

5. **Visualization**
   - Plotted histograms for numerical columns
   - Plotted bar charts for categorical frequency

## 🧪 Technologies Used

- Python 3.x
- Pandas
- Matplotlib

## 📌 How to Run

1. Make sure `data.csv` is in the same folder
2. Run the main Python script using:
   ```bash
   python assignment.py
