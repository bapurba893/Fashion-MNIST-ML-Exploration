# 🧠 ML Experiments on Fashion-MNIST

[![Python 3.8+](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/scikit--learn-Latest-orange.svg)](https://scikit-learn.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-ff6f00.svg)](https://tensorflow.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A comprehensive machine learning assignment exploring **ensemble methods**, **clustering**, and **dimensionality reduction** on the Fashion-MNIST dataset.

## 📋 Overview

This project investigates three fundamental machine learning paradigms using the Fashion-MNIST dataset (60,000 grayscale 28×28 images of clothing items across 10 classes):

| Section | Techniques | Metrics |
|---------|------------|---------|
| **1. Ensemble Methods** | Decision Tree, Random Forest (Bagging), AdaBoost (Boosting) | Accuracy, Precision, Recall, F1-score |
| **2. Clustering** | K-Means, Hierarchical Agglomerative, DBSCAN | Purity, ARI, NMI, Noise Ratio |
| **3. Dimensionality Reduction** | PCA, t-SNE, UMAP | Explained variance, Visual separation |

## 🎯 Key Findings

### Ensemble Learning
- **Random Forest** significantly outperformed AdaBoost (88.4% vs 58.8% validation accuracy)
- Bagging (Random Forest) proved much more effective than boosting for this dataset
- Decision tree baseline achieved 79.7% accuracy

### Clustering
| Method | Purity | ARI | NMI | Noise Ratio |
|--------|--------|-----|-----|-------------|
| K-Means | 0.580 | 0.365 | 0.511 | 0.000 |
| Hierarchical | 0.553 | 0.362 | 0.552 | 0.000 |
| DBSCAN | 0.702 | 0.494 | 0.640 | 0.883 |

- DBSCAN achieved highest purity but labeled 88% of samples as noise
- K-Means with k=10 gave moderate purity but mixed visually similar classes
- Clusters aligned with visual similarity, not semantic labels

### Dimensionality Reduction
- **t-SNE** and **UMAP** produced much clearer class separation than PCA
- PCA explained only ~37% variance with 2 components
- Nonlinear methods significantly outperformed linear PCA for visualization

## 📁 Repository Structure
