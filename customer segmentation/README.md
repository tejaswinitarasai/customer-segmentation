Customer Segmentation using K-Means Clustering

- Intern ID: CITS3758
- project name:Customer Segmentation using K-Means Clustering


---

Project Overview

This project uses the K-Means Clustering algorithm to segment customers based on their Annual Income and Spending Score. The objective is to identify groups of customers with similar purchasing behavior and provide insights for business decision-making.

---

Dataset Information

- Dataset: Mall Customers Dataset
- Total Records: 200

Features Used

- Annual Income (k$)
- Spending Score (1–100)

---

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Jupyter Notebook
- VS Code

---

AI Technique Used

- Type: Unsupervised Learning
- Algorithm: K-Means Clustering
- Number of Clusters: 5
- Initialization: k-means++
- Random State: 42

---

Project Structure

customer-segmentation/
│
├── data/
│   ├── Mall_Customers.csv
│   └── customer_segments.csv
│
├── model/
│   └── customer_segmentation_model.pkl
│
├── notebooks/
│   └── customer segmentation.ipynb
│
├── outputs/
│   ├── elbow_method.png
│   └── customer_clusters.png
│
├── requirements.txt
└── README.md

---

Workflow

1. Import required libraries.
2. Load the dataset.
3. Explore and clean the data.
4. Select Annual Income and Spending Score as features.
5. Apply the Elbow Method.
6. Train the K-Means clustering model.
7. Visualize customer segments.
8. Save the trained model.
9. Export the clustered dataset.

---

Visualizations

- Elbow Method plot to determine the optimal number of clusters.
- Customer segmentation scatter plot showing five clusters and their centroids.

---

Output Files

- "outputs/elbow_method.png"
- "outputs/customer_clusters.png"
- "model/customer_segmentation_model.pkl"
- "data/customer_segments.csv"

---

Conclusion

This project demonstrates how Artificial Intelligence techniques such as clustering can be used to analyze customer behavior. The K-Means algorithm successfully identified five distinct customer groups, providing valuable insights for targeted marketing and customer management.