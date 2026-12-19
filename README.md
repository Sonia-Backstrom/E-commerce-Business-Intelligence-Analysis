# Business-Data-Analysis-
E-commerce Business Intelligence Analysis
An end-to-end exploratory data analysis project using Python to investigate an online retail transaction dataset. The project examines data quality, prepares transaction records for analysis, measures sales performance, identifies leading products and markets, and explores customer behaviour through segmentation.
Project focus: Turning raw e-commerce transaction data into clear business insights and actionable recommendations.

Table of contents
- Project overview
- Business questions
- Tools and technologies
- Dataset
- Data cleaning and preparation
- Key results
- Analysis and visualisations
- Customer segmentation
- Business recommendations
- Repository structure
- How to run the project
- Limitations and assumptions
- Author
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
- Python — analysis and data preparation
- pandas — data manipulation and aggregation
- NumPy — numerical operations
- Matplotlib — data visualisation
- Seaborn — statistical visualisation
- Jupyter Notebook — analysis environment
- LaTeX — detailed project report
See [requirements.txt](requirements.txt) for the Python dependencies.
Dataset
The project uses an online retail transaction dataset with the following fields:
Field	Description
InvoiceNo	Transaction or invoice identifier
StockCode	Product identifier
Description	Product description
Quantity	Number of units in the transaction line
InvoiceDate	Date and time of the invoice
UnitPrice	Price per unit
CustomerID	Customer identifier
Country	Customer's country
The original dataset contains 541,909 rows and 8 columns.

The raw dataset is not included in this repository. Add it locally in the path expected by the notebook, or update the notebook's data-loading cell. Make sure you have the right to share the dataset before publishing it.
Data cleaning and preparation
The initial data-quality review identified missing customer IDs, missing descriptions, exact duplicate rows, cancellation invoices, negative quantities, and non-positive unit prices.

The cleaning workflow recorded in the analysis was:
Preparation step	Rows remaining
Original dataset	541,909
Remove exact duplicate rows	536,641
Remove cancellation invoices (invoice numbers beginning with C)	527,390
Keep rows where Quantity > 0	526,054
Keep rows where UnitPrice > 0	524,878
The final cleaned transaction dataset therefore contains 524,878 rows and 8 original columns, before adding the derived revenue field.

Revenue was calculated as:
df["Revenue"] = df["Quantity"] * df["UnitPrice"]
After cleaning, the dataset still contained 132,186 missing CustomerID values. These records can contribute to transaction-level sales analysis, but customer-level segmentation requires an identified customer and therefore uses records with a non-missing CustomerID.
Key results
The analysis produced the following headline KPIs:
KPI	Result
Total revenue	£10,642,110 (approximately)
Total orders	19,960
Unique customers	4,338
Average order value	£533.17 (approximately)
Total products sold	5,572,420
Monthly revenue
- Highest-revenue month: November 2011 — £1,503,866.78
- Lowest-revenue month: February 2011 — £522,545.56
The monthly trend shows a strong increase in revenue in the later months of 2011, reaching its highest point in November. December 2011 is incomplete in the dataset, so its value should not be compared directly with full months.
Analysis and visualisations
The charts are available in [](reports/images/).
Monthly revenue trend

The monthly revenue chart tracks sales value from December 2010 through December 2011. Revenue reaches its highest observed level in November 2011. The lower December 2011 value reflects an incomplete month in the dataset and should be interpreted with caution.
Revenue contribution by customer segment

Loyal Customers are the dominant revenue segment, contributing approximately 73.02% of the revenue represented in the customer segment summary. At Risk and Big Spenders are the next largest contributors, while Hibernating customers contribute the smallest share.
Average purchase frequency by segment

Loyal Customers have the highest average purchase frequency, at approximately 9.89 orders. Champions follow at approximately 5.54 orders. Recent Customers and Hibernating customers have the lowest average frequency, at approximately one order each.
Customer segmentation analysis

The customer-count chart shows that Loyal Customers form the largest segment, followed by Recent Customers and Others. Champions are a smaller group by customer count, despite their relatively high average purchase frequency and revenue per customer.
Top 10 countries by revenue

The United Kingdom is the largest revenue-generating country by a substantial margin in the chart. The Netherlands and EIRE follow, with Germany and France also appearing among the leading markets. The distribution indicates a strong concentration of revenue in the United Kingdom.
Top 10 best-selling products by quantity

PAPER CRAFT , LITTLE BIRDIE is the highest-ranked product by units sold, followed by MEDIUM CERAMIC TOP STORAGE JAR and WORLD WAR 2 GLIDERS ASSTD DESIGNS. This ranking reflects sales volume rather than revenue.
Top 10 products by revenue

DOTCOM POSTAGE is the highest-ranked item by revenue in the chart, followed by REGENCY CAKESTAND 3 TIER and PAPER CRAFT , LITTLE BIRDIE. The comparison with the quantity ranking illustrates that products selling the most units are not necessarily the products generating the most revenue.
Customer segmentation
The customer segment summary from the analysis is shown below. Revenue percentages and segment metrics are retained from the analysis output.
Customer segment	Customers	Total revenue (£)	Average revenue (£)	Average frequency	Average recency	Revenue share (%)
Loyal Customers	1,273	6,489,173.47	5,097.54	9.89	20.08	73.017002
At Risk	492	583,488.67	1,185.95	2.48	16.13	6.565488
Big Spenders	253	525,255.52	2,076.11	2.44	107.00	5.910242
Recent Customers	966	421,527.15	436.36	1.00	221.70	4.743077
Others	910	401,380.67	441.08	1.90	104.47	4.516386
Champions	212	391,819.63	1,848.21	5.54	128.82	4.408804
Hibernating	232	74,563.78	321.40	1.00	18.59	0.839001
Segment interpretation
- Loyal Customers: The largest segment and the main revenue contributor. Their high average purchase frequency makes retention especially important.
- At Risk: A meaningful revenue-contributing group that may benefit from targeted re-engagement.
- Big Spenders: A smaller group with high average revenue per customer. Personalised offers and service may help maintain their value.
- Recent Customers: A relatively large group with low average purchase frequency. Encouraging a second purchase may help convert them into repeat customers.
- Others: Customers outside the more clearly defined behavioural groups. Further analysis may help identify opportunities within this segment.
- Champions: A smaller segment with high average purchase frequency and high average revenue per customer. Loyalty initiatives may help retain them.
- Hibernating: The smallest revenue contributor in the segment summary. Carefully targeted win-back activity could be tested.
Business recommendations
Based on the observed results:
1. Protect the loyal customer base. Loyal Customers account for approximately 73% of segment revenue. Prioritise retention, customer experience, and relevant loyalty initiatives.
2. Encourage second purchases. Recent Customers have an average frequency of one order. Test follow-up communications and relevant product recommendations to encourage repeat purchases.
3. Re-engage at-risk customers. Use targeted campaigns and measure whether customers return and generate incremental revenue.
4. Develop high-value customer relationships. Big Spenders and Champions have high average revenue per customer. Consider personalised experiences rather than relying only on broad discounts.
5. Plan inventory around product demand. Use both quantity and revenue rankings: volume leaders and revenue leaders are not identical.
6. Review geographic concentration. The United Kingdom dominates the country revenue chart. Monitor this dependence while evaluating opportunities in other markets.
7. Use complete periods for trend comparisons. Treat December 2011 as a partial period when comparing monthly performance.
Repository structure
ecommerce-business-intelligence-analysis/
├── README.md
├── requirements.txt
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
How to run the project
1. Clone the repository
git clone https://github.com/<your-username>/ecommerce-business-intelligence-analysis.git
cd ecommerce-business-intelligence-analysis
Replace <your-username> with your GitHub username.
2. Create a virtual environment
python -m venv .venv
Activate it:

Windows
.venv\Scripts\activate
macOS / Linux
source .venv/bin/activate
3. Install dependencies
pip install -r requirements.txt
4. Add the dataset
Place the original dataset in the location expected by the notebook, or update the notebook's file path to point to your local copy.
5. Run the notebook
jupyter notebook
Open notebooks/ecommerce_business_intelligence_analysis.ipynb and run the cells in sequence.
Limitations and assumptions
- Removing negative-quantity records also removes non-cancellation returns or adjustments. The reported revenue therefore represents the cleaned positive-quantity transaction records, not net sales after all returns.
- Revenue is calculated from quantity multiplied by unit price. It is not profit because product costs, overhead, and other expenses are not included.
- Exact duplicate removal assumes fully identical rows are duplicate records.
- Customer segmentation depends on available customer identifiers; rows with missing CustomerID cannot be assigned to an identified customer.
- December 2011 is a partial period in the monthly revenue chart.
- Average order value is based on the KPI calculation in the notebook; interpretation should follow the notebook's order-level aggregation method.
- Some chart values are not printed directly on the bars. Where exact values are not available in the analysis output, the report describes relative rankings rather than inventing precise figures.
Author
Your Name
aspiring Data Analyst | Python • SQL • Data Analytics
- GitHub: your GitHub profile
- LinkedIn: your LinkedIn profile
Update the author details and profile links before publishing.
This project was completed as a data analytics portfolio project to demonstrate data cleaning, exploratory analysis, KPI development, customer segmentation, visualisation, and business communication
