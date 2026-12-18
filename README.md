# Customer Segmentation using K-Means Clustering

**Prodigy InfoTech – Machine Learning Internship | Task 02**

## Project Overview
This project implements the K-Means Clustering algorithm to segment mall customers based on their Annual Income and Spending Score.

The objective is to identify different customer groups and understand their purchasing behaviour using unsupervised machine learning.

## Dataset
- Dataset: Mall Customers Dataset
- Total customers: 200
- Features used:
  - Annual Income (k$)
  - Spending Score (1–100)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow
1. Imported and explored the dataset.
2. Performed statistical analysis.
3. Checked missing values.
4. Visualized customer data.
5. Applied feature scaling using StandardScaler.
6. Used the Elbow Method to identify the optimal number of clusters.
7. Implemented K-Means Clustering with K = 5.
8. Visualized customer segments and cluster centroids.
9. Analysed the characteristics of each cluster.

## Visualizations

### 1. Elbow Method
![Elbow Method](elbow_method.png)

The Elbow Method was used to determine the optimal number of clusters. Based on the graph, K = 5 was selected.

### 2. Customer Segmentation
![Customer Clusters](customer_clusters.png)

The visualization displays five customer segments using different colours, with red markers representing cluster centroids.

## Results
The K-Means algorithm successfully divided 200 customers into five clusters based on their annual income and spending score.

These segments help identify different spending patterns and customer behaviours.

## Conclusion
This project demonstrates how unsupervised machine learning can be used for customer segmentation. Retail businesses can use these insights to understand customer behaviour and develop targeted marketing strategies.

## How to Run
1. Clone this repository.
2. Install dependencies using:

```bash
pip install -r requirements.txt
```

3. Open `Customer_Segmentation_KMeans.ipynb` in Google Colab or Jupyter Notebook.
4. Run the notebook cells.

## Author
Michelle Solomon

**Internship:** Prodigy InfoTech – Machine Learning
