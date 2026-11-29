# econ3916-lab22-clustering

# Clustering Economies with K-Means

## Objective

I used K-Means clustering to see whether countries could be grouped based on their economic and development indicators and how these groups compared to the World Bank's income classifications.

## Methodology

- Loaded 10 development indicators from the World Bank's World Development Indicators dataset.
- Removed regional aggregates and countries with insufficient data, leaving 209 countries.
- Replaced missing values with the median of each variable.
- Standardized the variables using StandardScaler so that they were measured on the same scale.
- Fitted a K-Means model with K=4 and examined the average characteristics of each cluster.
- Used the elbow method and silhouette scores to compare K values from 2 to 10.
- Used Principal Component Analysis (PCA) to visualize the clusters in two dimensions.
- Compared the clusters to the World Bank's income groups.
- Used AI to generate a reusable function that selects K based on the highest silhouette score and checked its results against my original calculations.

## Key Findings

- After cleaning the dataset, I had 209 countries. About 18.2% of the Gini index values were replaced with the median, which could affect how some countries were clustered.
- The K-Means model with K=4 produced clusters of 53, 11, 51, and 94 countries. Smaller clusters were more sensitive to extreme values.
- K=2 had the highest silhouette score of 0.2729, compared to 0.2065 for K=4. The relatively low scores suggest that the groups are not very distinct.
- The first two principal components explained 54.8% of the total variance.
- The clusters did not completely match the World Bank's income groups. Cluster 2 contained 50 high-income economies, while Cluster 3 contained 27 high-income economies alongside economies from other income groups. This suggests that income alone does not capture all aspects of economic development.
- The AI-generated function passed all checks in Round 1, with a 0% difference from my original results. However, changing the number of initializations affected the silhouette scores and the selected K, showing that model settings can influence the results.

## Challenge: California Housing

I applied the same clustering methods to the California Housing dataset. K=2 had the highest silhouette score of 0.3328. The two clusters were mainly separated by geographic location rather than income or housing characteristics. I labeled the clusters Southern California and Northern California based on their average latitude and longitude. This showed that clusters are not necessarily economically distinct, even when economic variables are included in the model.
