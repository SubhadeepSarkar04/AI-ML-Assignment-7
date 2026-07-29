# Customer Segmentation using K-Means Clustering and PCA

**Author:** Subhadeep Sarkar 

**Registration Number:** 23BAI10977 

**Application Number:** IN26010913

**Batch Number:** 1A

**Email ID:** subhadeep.23bAI10977@vitbhopal.ac.in  

## Objective
The objective of this project is to segment mall customers into distinct behavioral groups based on demographic details, annual income, and spending scores using K-Means clustering, and visualize the segments in 2D using Principal Component Analysis (PCA).

## Dataset Link
- [Kaggle: Mall Customer Segmentation Dataset](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

## Libraries Used
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `kaggle`

## Methodology
1. **Data Understanding**: Identified numerical (`Age`, `Annual Income`, `Spending Score`) and categorical (`Gender`) attributes.
2. **Data Preprocessing**:
   - Confirmed zero missing values.
   - Dropped non-informative identifier `CustomerID`.
   - Binary encoded `Gender` (`Male`: 1, `Female`: 0).
   - Standardized features using `StandardScaler`.
3. **Model Development**:
   - Used the Elbow Method (WCSS) to select optimal clusters ($K = 5$).
   - Trained `KMeans` with $K = 5$ to assign cluster labels.
   - Applied `PCA(n_components=2)` for dimensionality reduction.
4. **Visualization**: Plotted the Elbow Curve, Customer Segment distributions, and 2D PCA Cluster projections.

## Results
- **Optimal Clusters ($K$):** 5 distinct customer groups.
- **PCA Variance Explained:** Component 1 (33.69%) + Component 2 (26.23%) = **59.92% Total Variance Explained**.
- **Segments Identified**:
  1. *High Income, High Spending*: Target VIP Customers.
  2. *High Income, Low Spending*: Potential growth segment.
  3. *Low Income, High Spending*: Impulsive shoppers.
  4. *Low Income, Low Spending*: Frugal shoppers.
  5. *Average Income, Moderate Spending*: Mainstream baseline customers.

## Conclusion
This project successfully performs customer segmentation by combining K-Means Clustering ($K=5$), identified via the Elbow Method) with Principal Component Analysis (PCA) to categorize shoppers into five distinct behavioral profiles based on standardized Age, Annual Income, and Spending Score features. By reducing the dataset's dimensionality down to two principal components—which capture (59.92%) of the total variance—the pipeline produces well-separated cluster boundaries ranging from high-value loyalists to budget-conscious spenders, offering a robust, data-driven foundation for targeted retail marketing strategies.
