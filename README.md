# E-COMMERCE SALES DATASET ANALYSIS
*A data analysis project that explores product sales, customer behavior, and store performance using Excel.*


## 📊 Project Overview
The goal of this project is to analyze an **E-commerce sales dataset** and transform raw transactional data into meaningful business insights.  
The analysis focuses on understanding **product performance, customer purchasing patterns, store performance, and regional sales trends**.

Using Microsoft Excel tools such as **Pivot Tables, VLOOKUP, statistical analysis, and visualization**, the project identifies high-performing products, regions with strong sales, and customer loyalty behavior.  
These insights help businesses improve **inventory planning, marketing strategies, and sales decision-making**.

---

## 🗂️ Data Source
The dataset used in this project is a **structured E-commerce sales dataset** consisting of:

- **1 Fact Table**
  - `Sales_Fact` (2000 rows, 8 columns)

- **3 Dimension Tables**
  - `Product_Dim` (100 rows, 7 columns)
  - `Store_Dim` (20 rows, 5 columns)
  - `Customer_Dim` (500 rows, 8 columns)

### Key Variables
- Customer ID
- Product ID
- Store ID
- Quantity
- Unit Price
- Discount
- Payment Type
- Total Amount
- Product Category
- Region
- Loyalty Level

These tables help analyze **product sales, customer demographics, and store performance**. :contentReference[oaicite:0]{index=0}

---

## 🛠️ Tools & Technologies
- **Spreadsheet Tool:** Microsoft Excel
- **Excel Functions:** VLOOKUP, MAX, MIN, COUNT
- **Data Analysis:** Excel Analysis ToolPak
- **Visualization:** Charts and Pivot Tables
- **Documentation:** GitHub README & Project Report

---

## 🧹 Data Cleaning & Preparation
Several preprocessing steps were performed to make the dataset suitable for analysis:

1. Cleaned and trimmed text fields to remove unwanted spaces.
2. Converted and formatted data types where necessary.
3. Handled missing values in multiple columns.
4. Replaced missing **loyalty level values** using the most frequently occurring category.
5. Filled missing **stock and cost values** using average calculations.
6. Calculated missing **quantity, unit price, and discount** values using Excel formulas.
7. Combined datasets using **VLOOKUP** to retrieve store and product details.

These steps ensured the dataset was **consistent, complete, and ready for analysis**. :contentReference[oaicite:1]{index=1}

---

## 🔍 Exploratory Data Analysis (EDA)

The following analytical questions were explored during the project:

- Which products have the **highest and lowest sales volume**?
- Which **store and region generate the most revenue**?
- What **product categories perform best**?
- How do **customer loyalty levels** influence sales?
- Which products have **higher cost but lower sales value**?


---

## 💡 Key Insights

- **Portable Power Bank** is the most sold product in the dataset.
- **Wireless Bluetooth Speaker** recorded the lowest number of units sold.
- **South region** has the highest total sales, while the **West region** has the lowest.
- **Sports category** generates the highest sales value, whereas **Beauty products** contribute the least.
- **Store 8** recorded the highest sales value, while **Store 5** had the lowest.
- The majority of customers belong to the **Platinum loyalty level**. 

---

## 🚀 Recommendations

Based on the analysis, the following actions are recommended:

- Increase inventory for **high-demand products** such as power banks.
- Improve marketing strategies in **low-performing regions**.
- Increase stock for **high-value categories like sports products**.
- Review pricing or promotion strategies for **low-selling items**.
- Focus on **loyalty programs** to retain high-value customers.

These strategies can help businesses **increase revenue and improve operational efficiency**. :contentReference[oaicite:3]{index=3}

---

## ⚙️ How to Use

To explore this project:

1. Download the Excel project files from this repository.
2. Open the dataset using **Microsoft Excel**.
3. Navigate through the worksheets containing:
   - Cleaned datasets
   - Pivot table analysis
   - Statistical analysis
   - Visualizations
4. Review the charts and summaries to understand key insights.

You can also modify the dataset or dashboards to perform **additional business analysis or visualizations**.

---

⭐ *If you found this project useful, feel free to star the repository!*
