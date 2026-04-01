# 🛒 Smart Cart — Customer Segmentation

A machine learning project that segments retail customers into distinct groups 
using unsupervised learning techniques, helping businesses better understand 
their customer base for targeted marketing.

---

## 📌 Problem Statement
Given a dataset of retail customers with demographic and purchasing data, 
identify natural groupings of customers without any predefined labels.

---

## 🔧 Tech Stack
- Python, Pandas, NumPy
- Scikit-learn (KMeans, Agglomerative Clustering, PCA, StandardScaler)
- Matplotlib, Seaborn
- Kneed (Elbow detection)

---

## 🗂️ Project Workflow

1. **Data Preprocessing**
   - Filled missing `Income` values with median
   - Derived `Age` from birth year
   - Calculated `Customer_Tenure_Days` from joining date
   - Computed `Total_Spending` across all product categories
   - Simplified `Education` → Undergraduate / Graduate / Postgraduate
   - Simplified `Marital_Status` → Partner / Alone

2. **Outlier Removal**
   - Removed customers with Age > 90 or Income > 600,000

3. **Encoding & Scaling**
   - One-Hot Encoding on categorical columns
   - StandardScaler for feature normalization

4. **Dimensionality Reduction**
   - PCA reduced features to 2D (visualization) and 3D (clustering)

5. **Optimal K Selection**
   - Elbow Method using WCSS
   - Silhouette Score analysis
   - Selected **K = 4**

6. **Clustering**
   - K-Means Clustering
   - Agglomerative Clustering (Ward linkage)
   - 3D scatter plot visualization of clusters

7. **Cluster Analysis**
   - Compared clusters by income, spending, age, and family structure
   - Generated cluster summary statistics

---

## 📊 Results
Customers were segmented into **4 distinct clusters** based on their 
income levels, total spending, family size, and demographic features.

---

## 📁 Dataset
`smartcart_customers.csv` — retail customer dataset with demographic, 
purchase history, and campaign response data.

---

## 🚀 How to Run
```bash
git clone https://github.com/yourusername/smart-cart.git
cd smart-cart
pip install -r requirements.txt
jupyter notebook Smart-Cart.ipynb
```

---

## 📦 Requirements
```
pandas
numpy
matplotlib
seaborn
scikit-learn
kneed
```
