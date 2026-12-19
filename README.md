# E-commerce Business Intelligence Analysis

An end-to-end exploratory data analysis project using Python to investigate an online retail transaction dataset. The project examines data quality, prepares transaction records for analysis, measures sales performance, identifies leading products and markets, and explores customer behaviour through segmentation. This project was also completed as a data analytics portfolio project to demonstrate data cleaning, exploratory analysis, KPI development, customer segmentation, visualisation, and business communication

Project focus: Turning raw e-commerce transaction data into clear business insights and actionable recommendations.

Project overview
The purpose of this project is to analyse online retail transactions and understand the business's sales performance, product demand, geographic revenue distribution, and customer purchasing behaviour.

The work follows a practical data analytics workflow:
1. Inspect the dataset and assess data quality.
2. Identify missing values, duplicate records, cancellations, and invalid transaction values.
3. Clean the data using documented rules.
4. Calculate sales KPIs and monthly revenue.
5. Analyse product and country performance.
6. Segment customers and compare segment size, revenue contribution, and purchase frequency.
7. Communicate the findings through visualisations and a detailed report.
   
Business questions
The analysis addresses the following questions:
- What does the transaction dataset contain, and what data-quality issues need to be handled?
- How much revenue was generated, and how many orders, customers, and units were recorded?
- How did revenue change over time?
- Which countries generated the highest revenue?
- Which products sold the most units?
- Which products generated the most revenue?
- Which customer segments are largest?
- Which customer segments contribute the most revenue?
- How frequently does each customer segment purchase?
  
Tools and technologies
- Python - analysis and data preparation
- pandas - data manipulation and aggregation
- NumPy - numerical operations
- Matplotlib - data visualisation
- Seaborn - statistical visualisation
- Jupyter Notebook - analysis environment
- LaTeX - detailed project report

Dataset
The project uses an online retail transaction dataset with the following fields:
InvoiceNo	Transaction or invoice identifier
StockCode	Product identifier
Description	Product description
Quantity	Number of units in the transaction line
InvoiceDate	Date and time of the invoice
UnitPrice	Price per unit
CustomerID	Customer identifier
Country	Customer's country
The original dataset contains 541,909 rows and 8 columns.

The raw dataset is not included in this repository. 

The report contains full details of the analysis, answers to the questions and business recommendations.

Repository structure
```text
ecommerce-business-intelligence-analysis/
├── README.md
├── .gitignore
├── notebooks/
│   └── ecommerce_business_intelligence_analysis.ipynb
└── reports/
    ├── ecommerce_business_intelligence_report.tex
    ├── ecommerce_business_intelligence_report.pdf
    └── images/
        ├── Monthly Revenue Trend.png
        ├── Revenue Contribution by Customer Segment.png
        ├── Average Purchase Frequency by Segment.png
        ├── Customer Segmentation Analysis.png
        ├── Top 10 Countries by Revenue.png
        ├── Top 10 Best-Selling Products by Quantity.png
        └── Top 10 Products by Revenue.png
```

Author
Onyinyechi Sonia Bäckström
Data Analyst | Excel • PowerBI • Python • SQL • Data Analytics


