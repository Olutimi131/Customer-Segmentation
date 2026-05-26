CUSTOMER SEGMENTATION Using K-Means Clustering
A Machine Learning unsupervised learning project that segments mall customers into distinct groups based on their spending behavior and income using K-Means Clustering.

DATASET
Source: Mall Customers Dataset
File: Mall_Customers.csv
Features: CustomerID, Gender, Age, Annual Income, Spending Score


OBJECTIVE
To identify distinct customer segments to help businesses:

Target the right customers
Personalize marketing strategies
Improve customer experience


RESULTS
Successfully identified multiple customer clusters visualized by spending score and income patterns:
ClusterDescription
Red = High Income, High Spending
Blue = High Income, Low Spending
Green = Medium Income, Medium Spending
Yellow = Low Income, Low Spending
Violet = kLow Income, High Spending

TECH STACK
Language: Python 3.12
Libraries: NumPy, pandas, scikit-learn, Matplotlib
Algorithm: K-Means Clustering
Environment: UV virtual environment


WORKFLOW
Data Collection — Loaded Mall Customers dataset
Data Processing — Cleaned and prepared features
Finding Optimal Clusters — Used Elbow Method to determine best K value
Model Training — Applied K-Means Clustering
Visualization — Plotted clusters with color-coded scatter plot