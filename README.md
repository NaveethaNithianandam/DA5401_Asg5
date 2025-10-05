# **DA5401 Assignment \#5 – Manifold Visualization with t-SNE and Isomap**

## **Student Information**

**Name:** NAVEETHA NITHIANANDAM  
**Roll Number:** DA25D005

---

## **Project Overview**

This document accompanies my submission for **DA5401 Assignment \#5**.  
 The objective of the assignment is to explore **data veracity challenges** in **multi-label classification** using manifold learning techniques, specifically **t-SNE** and **Isomap**, on the **Yeast Dataset**.

The assignment involves:

* Performing preprocessing and label simplification for visualization.  
* Applying **t-SNE** with varying perplexities to investigate local structures.  
* Using **Isomap** to capture global manifold properties.  
* Identifying and analyzing data veracity issues such as:  
  * Noisy or ambiguous labels.  
  * Outliers.  
  * Hard-to-learn samples.  
* Comparing t-SNE and Isomap visualizations and interpreting manifold complexity.

---

## **Tasks Completed**

### **Part A: Preprocessing and Initial Setup**

* Loaded the Yeast dataset (`X` with 86 features, `Y` with 14 labels).  
* Reported dataset shape (instances × features).  
* Created simplified target variable with:  
  * Two most frequent single-label classes.  
  * Most frequent multi-label combination.  
  * An “Other” category.  
* Standardized features using **StandardScaler**, emphasizing the importance of scaling for distance-based techniques.

### **Part B: t-SNE and Veracity Inspection**

**t-SNE Implementation**

* Applied **t-SNE** with multiple perplexity values (5, 30, 50).  
* Selected final perplexity based on clearer separation and reduced crowding.

**Visualization**

* Generated 2D scatter plots colored by simplified target labels.

**Veracity Inspection**

* **Noisy/Ambiguous Labels:** Overlapping regions where one label appears inside clusters of another.  
* **Outliers:** Isolated points/clusters far from the main distribution.  
* **Hard-to-Learn Samples:** Areas with heavy mixing of label colors, making classification challenging.

### **Part C: Isomap and Manifold Learning**

**Isomap Implementation**

* Reduced dataset to 2D using **Isomap**.  
* Explained difference from t-SNE:  
  * t-SNE preserves **local neighborhoods**.  
  * Isomap preserves **global structure**.

**Visualization**

* Created 2D scatter plots with the same coloring scheme.

**Comparison and Analysis**

* **t-SNE:** Better for exploring local label structures and clusters.  
* **Isomap:** Provided insights into the overall manifold structure.  
* **Manifold Complexity:** Observed non-linear, curved manifolds indicating higher difficulty for classifiers.

---

## **Results and Findings**

* **t-SNE** effectively highlighted **local ambiguities** and regions of overlapping categories.  
* **Isomap** revealed broader **global trends**, making it easier to see how classes are distributed across the manifold.  
* Both methods exposed **data veracity challenges**, especially noisy labels and mixed regions.  
* These challenges directly impact classifier performance, as noisy, overlapping samples reduce separability.

**Key Insight:**

* **t-SNE** is well-suited for spotting small-scale issues (local noise, ambiguous samples).  
* **Isomap** excels at understanding the **overall manifold curvature** and global complexity.

---

## **Conclusion**

**Effectiveness of Manifold Learning:**

* Both t-SNE and Isomap revealed critical data quality issues in the Yeast dataset.  
* Visual inspections highlighted the challenges in multi-label classification due to noisy labels, outliers, and hard-to-learn regions.

**Trade-offs:**

* **t-SNE:** Better for local veracity inspection.  
* **Isomap:** Better for global manifold understanding.

**Final Recommendation:**  
 For real-world multi-label biological data analysis:

* Use **t-SNE** for **error analysis** and identification of mislabeled/ambiguous samples.  
* Use **Isomap** to understand the **global manifold structure**, guiding classifier selection and complexity.

---

## **Contact**

For any queries regarding this submission, please feel free to contact me.