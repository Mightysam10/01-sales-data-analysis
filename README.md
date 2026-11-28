📊 Sales Data Analysis Using Python

Project Overview

This project explores product sales data using Python to identify revenue trends, evaluate product performance, and generate actionable business insights.

The analysis uses Python's data analysis and visualisation libraries to transform raw sales records into meaningful information that can support data-driven business decisions.

🎯 Project Objectives

- Calculate total revenue and units sold.
- Identify the best and lowest-performing products.
- Analyse revenue contributions by product.
- Examine average sales volume across products.
- Investigate relationships between sales variables.
- Detect potential outliers in sales revenue.
- Present findings through visualisations.

🛠️ Tools and Technologies

- Python 3.14
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

📁 Dataset Description
The dataset contains 10 sales records covering three products:

Column| Description
Product| Product name
Category| Product category
Units_Sold| Number of units sold
Unit_Price| Price per unit
Revenue| Total revenue per transaction

All records belong to the Electronics category.

🔍 Analysis Performed

1. Data inspection and quality assessment.
2. Missing-value and duplicate checks.
3. Descriptive statistical analysis.
4. Revenue and sales calculations.
5. Product-level performance analysis.
6. Outlier detection using the IQR method.
7. Correlation analysis.
8. Data visualisation using bar charts, pie charts, box plots and heatmaps.

📈 Key Findings

Overall Performance

- Total Revenue: 33,000
- Total Units Sold: 70
- Average Revenue per Transaction: 3,300
- Missing Values: 0
- Duplicate Records: 0
- Revenue Outliers Detected: 0

Revenue by Product

Product| Total Revenue| Contribution
Laptop| 14,400| 43.64%
Phone| 12,000| 36.36%
Tablet| 6,600| 20.00%

Sales Volume

Product| Units Sold
Laptop| 18
Phone| 30
Tablet| 22

Key Insights

- Laptops generated the highest revenue, contributing approximately 43.64% of total revenue.
- Phones recorded the highest sales volume, with 30 units sold.
- Tablets generated the lowest revenue, contributing 20% of total revenue.
- Phone sales recorded the highest average units per transaction.
- The correlation analysis showed a negative relationship (-0.69) between units sold and unit price.

💡 Business Recommendations

1. Maintain strong laptop sales performance and investigate opportunities to increase revenue further.
2. Explore strategies to convert the high demand for phones into additional revenue.
3. Investigate tablet sales performance and identify opportunities for improvement.
4. Use pricing and sales-volume analysis to support product-level decisions.
5. Collect more sales records over time to improve the reliability of future analysis.

📊 Visualisations

The Jupyter Notebook includes:

- Total revenue by product bar chart.
- Revenue contribution pie chart.
- Sales revenue distribution box plot.
- Correlation heatmap.
- Product sales performance visualisation.

🚀 How to Run This Project

1. Clone or download this repository.
2. Install Python and the required libraries.
3. Open the notebook using Jupyter Notebook or JupyterLab.
4. Run the notebook cells sequentially to reproduce the analysis.

Install the required libraries:

pip install pandas numpy matplotlib seaborn jupyter

📌 Conclusion

This project demonstrates how Python can be used to inspect, analyse and visualise sales data to uncover meaningful business insights.

It highlights the importance of data quality, statistical analysis and visualisation in supporting informed business decisions.

---

Project Type: Exploratory Data Analysis (EDA)
Author: Mightysam10
Tools: Python, Pandas, NumPy, Matplotlib, Seaborn

---

## 📊 Project Visualizations

### 1. Product Sales Performance
![Product Sales Performance](images/sales_performance.png)

### 2. Revenue Contribution by Product
![Revenue Contribution](images/revenue_contribution.png)

### 3. Correlation Heatmap
![Correlation Heatmap](images/correlation_heatmap.png)

### 4. Revenue Distribution
![Revenue Distribution](images/revenue_distribution.png)
