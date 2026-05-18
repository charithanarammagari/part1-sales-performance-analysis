#  E-Commerce Customer Segmentation using RFM and K-Means Clustering



##  Project Title
E-Commerce Customer Segmentation using RFM Analysis and K-Means Clustering



##  Business Problem
In the highly competitive e-commerce industry, understanding customer behavior is crucial for improving customer retention, increasing sales, and designing targeted marketing strategies.

The company wants to:
- Identify high-value customers
- Understand purchasing patterns
- Segment customers into meaningful groups
- Design personalized marketing campaigns

This project aims to solve these problems by analyzing transaction-level data and grouping customers based on their behavior.



##  Dataset Description
The dataset contains transaction-level data of an e-commerce platform.

###  Columns:
- InvoiceNo → Unique transaction ID
- StockCode → Product ID
- Description → Product name
- Quantity → Number of items purchased
- InvoiceDate → Date of purchase
- UnitPrice → Price per unit
- CustomerID → Unique customer identifier
- Country → Customer location

###  What each row represents:
Each row represents a **single product purchased by a customer in a transaction**.



##  Data Cleaning Summary
Before analysis, the dataset was cleaned to ensure accuracy:

- Removed records with missing **CustomerID**
- Removed transactions with **negative or zero Quantity**
- Removed records with **zero or negative UnitPrice**
- Converted **InvoiceDate** to datetime format
- Created a new column **TotalPrice = Quantity × UnitPrice**
- Removed invalid or duplicate entries (if present)

These steps ensure that the data is consistent and suitable for analysis.



##  Feature Engineering Summary
Customer-level features were created using **RFM Analysis**:

- **Recency (R)** → Number of days since the customer’s last purchase  
- **Frequency (F)** → Total number of purchases made by the customer  
- **Monetary (M)** → Total amount spent by the customer  

These features help in understanding customer engagement and value.



##  Exploratory Data Analysis (EDA) Insights
Several insights were obtained from the data:

- Certain countries contribute significantly higher sales
- A few products generate most of the revenue
- Customer purchase frequency varies widely
- Order values are skewed with presence of outliers
- High-value customers can be identified based on spending patterns

These insights help in understanding overall business performance and customer behavior.



##  Clustering Approach
Customer segmentation was performed using **K-Means clustering**:

- Selected RFM features for clustering
- Applied **StandardScaler** to normalize data
- Used the **Elbow Method** to determine optimal number of clusters
- Trained the **K-Means model**
- Assigned each customer to a cluster

This grouped customers based on similarity in purchasing behavior.



##  Cluster Interpretation
Based on RFM values, customers were segmented into:

- **High Value Loyal Customers** → Frequent, recent, high spenders  
- **New Customers** → Recently joined but low activity  
- **Occasional Buyers** → Moderate activity and spending  
- **At-Risk / Churned Customers** → Inactive and low engagement  

Each cluster represents a distinct type of customer behavior.



##  Final Business Recommendations
Based on the segmentation, the following strategies are recommended:

- **High Value Customers** → Loyalty programs, VIP benefits, exclusive offers  
- **New Customers** → Welcome discounts, onboarding campaigns  
- **Occasional Buyers** → Personalized recommendations, engagement offers  
- **At-Risk Customers** → Win-back campaigns, reactivation discounts  

These strategies help improve retention, engagement, and revenue.



##  How to Run the Project

1. Clone the repository  
2. Install required libraries:
                 pip install -r requirements.txt

3. Open the notebook:
               jupyter notebook notebook.ipynb

4. Run all cells step by step



##  Project Outcome
This project successfully segments customers into meaningful groups, enabling data-driven decision-making and targeted marketing strategies.


##  Author
Your Name : N.Charitha Reddy