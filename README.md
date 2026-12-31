# Customer Segmentation and Persona Profiling using K-Means

This project groups online retail customers into different segments using the **K-Means Clustering** algorithm. The goal is to understand customer behavior and create simple customer personas for marketing ideas.

## Project Overview
Use customer data from `online_retail.csv` (1,000 rows) to group customers based on their shopping behavior, such as spending, browsing time, return rate, and discount usage.

## Methodology
1. **Load Data:** Load the dataset and check basic statistics.
2. **Exploratory Data Analysis (EDA):** Explore categorical features (segment, payment method, region), numerical distributions, outliers, and correlation heatmap.
3. **Data Preprocessing:**
   - Fill missing values using the **Median**.
   - Handle outliers using **IQR Clipping** to keep all 1,000 rows.
   - Apply **Standard Scaling** on the 7 main features before clustering.
4. **Building the K-Means Model:**
   - Use the **Elbow Method** and **Silhouette Score** to find the best number of clusters.
   - Choose **`k = 5`** to train the K-Means model.
5. **Customer Persona Profiling:** Summarize the 5 customer groups based on the average values of each cluster.

## Customer Personas (5 Clusters)
- **Cluster 0 – Low-Spenders:** Customers who spend less compared to other groups.
- **Cluster 1 – Deal Seekers:** Customers who buy often and like to use discounts.
- **Cluster 2 – Window Shoppers:** Customers who spend a lot of time browsing the website.
- **Cluster 3 – High-Return Customers:** Customers who have a high return rate and contact support more often.
- **Cluster 4 – Big Spenders:** High-value customers with high monthly spending and order value.

## Tools & Libraries
- Python
- Google Colab / Jupyter Notebook
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn (StandardScaler, KMeans, Silhouette Score)
