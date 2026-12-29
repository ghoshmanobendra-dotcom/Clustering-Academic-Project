# Cereal Product Segmentation for Nutritional Strategy

## Problem Statement
Health-conscious consumers make it important for cereal makers and retailers to understand how products are positioned and where the market is underserved. This project groups 74 breakfast cereals by five nutrients (calories, protein, fat, sugars, and vitamins and minerals) to support portfolio and marketing decisions.

## Approach
1. **EDA:** checked data types, duplicates, distributions, correlations and manufacturer counts.
2. **Preprocessing:** replaced the invalid `Sugars = -1` (Quaker Oatmeal) with the median and standardised the five features.
3. **K-Means:** compared k = 2 to 10 using elbow and silhouette plots.
4. **Hierarchical:** built a Ward dendrogram and compared Ward, complete and average linkage.
5. **DBSCAN:** tuned `eps` and `min_samples` to find unusual products.
6. **Visualisation:** projected the clusters onto two PCA components (62.7% of variance).

## Summary of Findings

### Model comparison
| Method | Setting | Result |
|---|---|---|
| K-Means | k = 6 | Silhouette 0.342 |
| Hierarchical (Ward) | 6 clusters | Silhouette 0.291, ARI 0.654 with K-Means |
| DBSCAN | eps = 1.5, min_samples = 5 | 1 dense group, 15 unusual products |

K-Means is used for segmentation and DBSCAN for spotting unusual products. The modest silhouette score shows that the segments overlap.

### K-Means segments (cluster averages)
| Segment | Products | Calories | Protein (g) | Fat | Sugars | Vitamins and Minerals |
|---|---|---|---|---|---|---|
| Sweet cereals | 22 | 111.8 | 1.7 | 0.8 | 11.8 | 25.0 |
| Light, low-sugar | 22 | 100.0 | 2.4 | 0.3 | 3.4 | 21.6 |
| Energy-dense | 12 | 121.7 | 2.7 | 2.5 | 8.2 | 22.9 |
| High-protein | 8 | 95.0 | 4.6 | 1.2 | 4.5 | 21.9 |
| Fortified | 6 | 116.7 | 2.7 | 0.8 | 6.3 | 100.0 |
| Very low calorie | 4 | 57.5 | 2.2 | 0.0 | 0.0 | 6.2 |

### Key insights
- Sweet and light cereals make up 44 of the 74 products.
- Kelloggs (23) and General Mills (22) have the most products.
- General Mills and Kelloggs each have 8 products in the sweet segment.
- **Market gap:** no cereal combines at least 4 g protein, at most 5 g sugar and a vitamins and minerals value of 100.

## Business Recommendations
1. **Develop a high-protein, low-sugar, fully fortified cereal** to target the gap above, after checking consumer demand and cost.
2. **Review sugar levels in the sweet segment**, where reformulation could appeal to health-conscious buyers.
3. **Market the high-protein and very low calorie products** on those strengths, since both segments are small.

## Limitations
- The dataset is small (74 products).
- The problem statement gives values per 100 g, but the calorie range (50 to 160 kcal) suggests they are per serving. Confirm this before making nutrition claims.
- The data has no sales or price information, so demand for the market gap is untested.

## Repository Structure
| File | Contents |
|---|---|
| `01_KMeans.ipynb` | K-Means clustering |
| `02_Hierarchical.ipynb` | Hierarchical clustering |
| `03_DBSCAN.ipynb` | DBSCAN clustering |
| `cereal.csv` | Dataset |

## How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
jupyter notebook
```
Open any of the three notebooks and run all cells. Keep `cereal.csv` in the same folder.

## Tech Stack
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, SciPy, Jupyter
