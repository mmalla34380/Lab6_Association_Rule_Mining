Lab 6: Association Rule Mining using Apriori and FP-Growth
Course: MSCS 634 – Data Mining
Lab Title: Association Rule Mining with Apriori and FP-Growth
________________________________________
1. Project Overview
This lab explores how association rule mining techniques can be applied to uncover meaningful relationships within retail transaction data. Using the Apriori and FP-Growth algorithms, the objective is to discover frequent itemsets and derive rules that highlight customers’ purchasing patterns. These insights can support business decisions related to:
•	Targeted marketing strategies
•	Stock and inventory planning
•	Personalized product recommendations
•	Understanding customer buying behaviors
________________________________________
2. Dataset Overview
Dataset: Online Retail
Source: UCI Machine Learning Repository
Description:
The dataset captures over a year’s worth of transactions (01/12/2010–09/12/2011) from a UK-based online retailer. It includes details such as product descriptions, quantities purchased, prices, dates, and customer identifiers.
Important Attributes:
InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country
Preprocessing Activities:
•	Removed missing or null entries
•	Limited data to customers located in the United Kingdom
•	Removed canceled orders and entries with negative quantities
•	Transformed data into a basket-format matrix suitable for market basket analysis
________________________________________
3. Tools and Libraries
The following tools were used to process the data and perform analysis:
•	Python (Jupyter Notebook environment)
•	pandas for data cleaning and transformation
•	mlxtend for Apriori, FP-Growth, and rule generation
•	matplotlib and seaborn for visualizations
•	openpyxl for Excel file handling
________________________________________
4. Methodology
Step 1: Data Cleaning & Preparation
•	Filtered UK-only transactions
•	Removed invalid entries
•	Created a one-hot encoded basket matrix grouped by InvoiceNo
Step 2: Exploratory Analysis
•	Identified and visualized the top 10 most commonly purchased items
Step 3: Frequent Itemset Extraction
Apriori Algorithm:
•	Applied with minimum support of 0.02
•	Extracted sets of items frequently purchased together
FP-Growth Algorithm:
•	Used same minimum support (0.02)
•	Delivered faster and more memory-efficient results compared to Apriori
Step 4: Generating Association Rules
•	Used a minimum confidence threshold of 0.5
•	Computed support, confidence, and lift for each rule
•	Visualized confidence vs. lift to interpret rule strength
________________________________________
5. Key Findings
•	The most purchased item was WHITE HANGING HEART T-LIGHT HOLDER
•	Strong correlations were observed primarily among decorative home products
•	FP-Growth executed significantly faster and handled scalability better
•	Rules with lift values above 2 highlight strong product bundling potential
________________________________________
6. Business Applications
The extracted rules can be leveraged in several business areas:
•	Product recommendation engines
•	Optimizing store or webpage layout
•	Inventory stocking and forecasting
•	Designing promotional bundles based on real customer basket patterns
________________________________________
7. Apriori vs. FP-Growth: Performance Summary
Metric	Apriori	FP-Growth
Speed	Slower	Much faster
Memory Efficiency	Higher consumption	Lower consumption
Scalability	Limited on large datasets	Highly scalable
________________________________________
8. Challenges and Resolutions
•	Handling frozenset outputs: Converted to string format for visualization purposes
•	Apriori slowdowns: Managed computation by lowering support thresholds and limiting dataset size
•	Sparse matrix creation: Used efficient grouping and unstacking to generate the basket structure
________________________________________
9. Submitted Files
•	Lab6_Association_Rule_Mining.ipynb – Full implementation and results
•	Online Retail.xlsx – Original dataset
•	README.md – Detailed documentation
________________________________________
10. Conclusion
This lab demonstrated how Apriori and FP-Growth algorithms can extract actionable patterns from retail transaction data. The comparison highlighted FP-Growth as the more efficient method, especially for large datasets. The generated association rules offer valuable insights for enhancing retail decision-making in marketing, inventory planning, and customer behavior modeling.

