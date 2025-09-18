# **Bank Customer Segmentation with KMeans**

## Overview
This project demonstrates customer segmentation using **dummy bank data** generated programmatically. The goal is to cluster customers into meaningful groups based on their **average account balance**, **annual revenue**, and **satisfaction levels**. 

We apply **KMeans Clustering**, visualize clusters, and derive actionable business strategies for branch management.

---

## Steps
1. **Data Generation**  
   - Created a random DataFrame simulating bank customer data.  
   - Features: `Number_of_Customers`, `Annual_Revenue ($)`, `Customer_Satisfaction (1-10)`.  

2. **Preprocessing**  
   - Normalized data (since features are on different scales).  
   - Applied **Elbow Method** & **Silhouette Score** to choose optimal `k`.  

3. **Clustering**  
   - Fit KMeans and assigned each branch to a cluster.  
   - Visualized results using scatter plots, pairplots, and heatmaps.  

4. **Interpretation & Strategy**  
   - Identified 5 customer clusters.  
   - Example findings:  
     - **Prestigious Customers** (high balance, high revenue, high satisfaction).  
     - **At-Risk Customers** (low revenue, low satisfaction).  
     - **Unprofitable Customers** (negative contribution).  

---

## Key Insights
- Higher account balances generally align with higher revenue.  
- Satisfaction varies across clusters, with the most profitable customers also being the most satisfied.  
- Management strategies are proposed per cluster, focusing on **growth, retention, and restructuring**.  

---

## Technologies
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Seaborn / Matplotlib  

---

By: 
Regina Mulei
Email: reginangina@gmail.com
