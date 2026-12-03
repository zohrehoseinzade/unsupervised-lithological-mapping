# Lithological Mapping: DAE vs. Clustering Algorithms

## 📌 Overview
Lithological mapping from multispectral images is challenging due to the similar spectral signatures of rock units and limited reference information. This study investigates how features learned by a **Denoising Autoencoder (DAE)** affect the performance of five clustering algorithms for lithological mapping.

## 📍 Study Area & Data
- **Location:** Southwestern part of the 1:100,000 Kajan geological map sheet, central Iran.
- **Data Source:** Seven Sentinel-2A bands on a 10 m grid.
- **Classes:** 11 lithological classes based on field data.
- **Data Splitting (Spatial Separation):** To prevent data leakage, a 400 m block with an 80 m buffer was used.
  - Training: 28,012 labeled pixels
  - Validation: 8,553 labeled pixels
  - Testing: 8,334 labeled pixels
- **Preprocessing:** Only training-area spectra were used for preprocessing and DAE fitting. Reference labels were strictly used for matching clusters to rock types, tuning settings (validation), and final assessment.

## ⚙️ Methodology
The study compares **scaled raw spectra** against **DAE-learned features** using five different clustering algorithms:
1. K-Means
2. Gaussian Mixture Model (GMM)
3. Agglomerative Clustering
4. BIRCH
5. Spectral Clustering

## 📊 Evaluation Metrics
Models were evaluated using:
- Overall Accuracy (OA)
- Cohen’s Kappa
- Matthews Correlation Coefficient (MCC)
- Silhouette Score
- *Visual comparison with geological and field data*

## 🏆 Key Results

### 1. Numerical Performance
- **Impact of DAE:** DAE increased the Overall Accuracy (OA) for most algorithms:
  - K-Means: 0.4701 ➔ **0.5898**
  - Agglomerative: 0.5244 ➔ **0.6268**
  - BIRCH: 0.4785 ➔ **0.5208**
  - Spectral: 0.5893 ➔ **0.6098**
- **Exception:** DAE *decreased* performance for GMM (0.6459 ➔ 0.6073).
- **Best Overall Model:** Raw GMM (Kappa = 0.5517, MCC = 0.5621).
- **Best DAE-Based Model:** DAE + Agglomerative Clustering (Kappa = 0.5148, MCC = 0.5216).
- *Note:* Changes in the Silhouette score did not consistently align with the match to reference data.

### 2. Geological Validation
- **Best Spatial Reproduction:** DAE + K-Means and DAE + Spectral Clustering most accurately reproduced the main lithological framework.
- **Artifacts:** DAE + GMM produced false linear patterns that were not related to actual geology.

## 💡 Conclusion
The results from this single image demonstrate that the effectiveness of DAE highly depends on the chosen clustering algorithm. The findings strongly support the necessity of combining numerical metrics with geological assessment for accurate lithological mapping.

---
*Keywords: Lithological Mapping, Sentinel-2, Denoising Autoencoder (DAE), Clustering, K-Means, GMM, Spectral Clustering, Central Iran*
