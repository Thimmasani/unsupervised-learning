# Unsupervised Learning

Hands-on notebooks that teach unsupervised learning from first principles to an end-to-end project. No machine learning background is needed, only basic Python and school maths.

| Module | Status |
|---|---|
| [1. K-means clustering](01-kmeans/) | Ready |

## Module 1: K-means

**[Lesson and project](01-kmeans/01_kmeans_masterclass.ipynb)**

- **Groundwork:** data as points, distance, mean and variance, and k-means worked by hand
- **Concepts:** scaling, k-means from scratch in NumPy, k-means++, choosing k, failure modes, Gaussian mixtures and large data
- **Project:** customer segmentation for an online retailer, from messy data to a business recommendation

**[Assignment](01-kmeans/02_kmeans_assignment.ipynb)** (100 marks), with automatic checks on the coding tasks

### Project result

Four customer segments, chosen using inertia, silhouette, the gap statistic and bootstrap stability. They differ clearly on 90-day churn, which was not used for clustering.

![Heatmap of the four segment centres and a PCA view of the segments](01-kmeans/images/segments.png)

### When k-means fails

![K-means compared with DBSCAN and Gaussian mixtures on three difficult datasets](01-kmeans/images/failure-modes.png)

> All datasets are synthetic, generated for teaching. They contain no real customer data, and the groups are cleaner than real ones usually are.

## Run it

Use Python 3.11 or later, from the project folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m ipykernel install --sys-prefix --name kmeans-course --display-name "Python (kmeans-course)"
jupyter lab
```
