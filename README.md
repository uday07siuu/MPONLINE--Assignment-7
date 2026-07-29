# AI-ML Assignment 7

# Customer Segmentation using K-Means Clustering and PCA

---

## Author Details

**Name:** Uday Pratap Singh

**Registration Number:** 23BAI10540

**Application Number:** IN26011163

**Batch:** 1(A)

---

# Objective

The objective of this assignment is to segment mall customers into different groups using the K-Means Clustering algorithm based on customer characteristics. Principal Component Analysis (PCA) is used to reduce the dimensionality of the dataset and visualize customer clusters in two dimensions. This helps businesses understand customer behavior and improve marketing strategies.

---

# Dataset

Mall Customer Segmentation Dataset

https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

---

# Libraries Used

- Pandas
- NumPy
- Matplotlib
- Scikit-learn
  - StandardScaler
  - LabelEncoder
  - KMeans
  - PCA

---

# Methodology

### Data Understanding

- Loaded the dataset using Pandas.
- Displayed the first five records.
- Identified numerical and categorical features.
- Displayed dataset information and summary statistics.

### Data Preprocessing

- Checked for missing values.
- Removed the CustomerID column.
- Encoded categorical variables.
- Standardized numerical features using StandardScaler.

### Model Development

- Used the Elbow Method to determine the optimal number of clusters.
- Trained a K-Means Clustering model with K = 5.
- Assigned cluster labels to every customer.
- Applied PCA to reduce the dataset into two principal components.

### Visualization

- Generated the Elbow Curve.
- Visualized customer clusters.
- Displayed PCA-based scatter plot for better understanding of customer segments.

---

# Results

- Successfully segmented customers into five distinct clusters.
- The Elbow Method indicated that five clusters provide an optimal balance between accuracy and simplicity.
- PCA effectively reduced the dataset into two principal components while preserving most of the important information.
- The visualization clearly showed different customer groups based on purchasing behavior and annual income.

---

# Observations

1. Five customer clusters were identified using K-Means.
2. PCA simplified high-dimensional data into a two-dimensional representation.
3. Different clusters represent different spending patterns and income levels.
4. Customer segmentation can help businesses create targeted marketing campaigns.

---

# Conclusion

Customer segmentation using K-Means Clustering successfully grouped customers according to their characteristics. The Elbow Method helped determine the optimal number of clusters, while PCA provided a simple and effective way to visualize the clustering results. Businesses can use these customer groups for personalized marketing, customer retention, and product recommendations. Although K-Means performs well for spherical clusters, it may not produce accurate results for irregularly shaped data. PCA reduces computational complexity and makes complex datasets easier to interpret through visualization.

---

