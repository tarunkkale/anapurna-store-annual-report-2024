Annapurna Store Sales Analysis Dashboard (Excel Project)

📊 Project Objective

Annapurna Store wanted to analyze its 2024 annual sales performance to understand customer behavior and improve sales strategy for 2025.
The goal of this project is to find key sales trends, top-performing channels, and customer insights using Excel dashboards.

🧾 Dataset Overview

The dataset contains customer, order, and sales details for 2023.

Main Columns Used:

Order ID

Customer ID

Gender

Age

Order Date

State

Category

Amount (Sales)

Sales Channel (Amazon, Myntra, etc.)

Order Status

🧹 Data Cleaning & Preparation

To make the dataset ready for analysis, the following steps were performed:

Removed duplicate and blank rows.

Checked and corrected spelling errors in Channel and Category names.

Formatted the Order Date column properly (Date format).

Converted numeric fields (like Sales Amount) into proper number format.

🆕 Created Two New Columns:

Month Name:

Extracted from the Order Date using Excel formula →
=TEXT(E2,"mmmm")

Used to analyze monthly trends in orders and sales.

Age Group:

Created using conditional logic →
=IF(Age<13,"Teen",IF(Age<=30,"Adult","Senior"))

Used to compare purchase behavior across different age groups.

These two columns helped in answering time-based and demographic questions in the report.

❓ Business Questions Answered

Which month got the highest sales and orders?
➡️ March recorded the highest sales and order count.

What is the overall order status distribution?
➡️ Delivered – 28,628 (92%)
➡️ Cancelled – 844 (3%)
➡️ Returned – 1,045 (3%)
➡️ Refunded – 517 (2%)

Who purchased more — men or women?
➡️ Women (64%) purchased more than men (36%).

Which are the top 5 states contributing to sales?
➡️ 1️⃣ Bengaluru – ₹1,764.6M
➡️ 2️⃣ Hyderabad – ₹1,370.3M
➡️ 3️⃣ New Delhi – ₹1,160.4M
➡️ 4️⃣ Chennai – ₹922.9M
➡️ 5️⃣ Mumbai – ₹915.9M

What is the relation between age and gender based on number of orders?
➡️ Senior women (55.5%) placed the most orders, followed by senior men (24.5%).

Which sales channels contributed the most?
➡️ Amazon (35%) and Myntra (23%) are the top-performing channels.

Which category had the highest sales?
➡️ Sarees and Kurtas were the most selling categories.

📈 Insights Summary

📅 March was the peak month for sales and orders.

🚚 92% of orders were successfully delivered — showing strong logistics and customer satisfaction.

👩‍🦰 Women customers, especially senior women, are the biggest buyers.

📍 Bengaluru and Hyderabad contribute the highest sales volume.

🛒 Amazon and Myntra are the top-performing platforms.

⚙️ Tools & Techniques Used

Microsoft Excel

Data Cleaning (Remove duplicates, handle blanks)

Data Transformation (Created Month & Age Group columns)

Data Analysis using Pivot Tables

Data Visualization using Charts, Slicers, and Conditional Formatting

Excel Functions Used:
IF(), TEXT(), VLOOKUP(), COUNTIF(), SUMIFS(), PivotTable, Slicer

🧠 Key Learnings

How to clean and prepare raw sales data for analysis.

Creating new calculated columns to add business insights.

Using Pivot Tables and Charts to create interactive dashboards.

Translating raw data into meaningful business insights for decision-making.

🪄 Conclusion

This Excel dashboard provides a complete overview of Annapurna Store’s sales performance in 2024.
It clearly shows that senior women customers, especially from Bengaluru and Hyderabad, contribute most to sales.
By focusing on these customer groups and top channels (Amazon, Myntra), the business can increase sales in 2025.
