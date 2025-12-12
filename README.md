# Breast Cancer Classification using KNN & K-Means

This project classifies breast cancer tumors as **Malignant (M)** or **Benign (B)** using:

- **K-Nearest Neighbors (KNN)**
- **K-Means Clustering**
- Standard preprocessing techniques such as encoding and Min-Max scaling.

---

## 🧪 Dataset Description
The dataset contains breast cancer tumor measurements.

### Preprocessing Performed:
1. **Diagnosis column encoded**  
   - M → 1 (Malignant)  
   - B → 0 (Benign)
2. **Dropped unnecessary columns:**  
   - `id`  
   - `Unnamed: 32`
3. **Min-Max Normalization** applied to all features except diagnosis.
4. **Train-Test Split:**  
   - 80% Training  
   - 20% Testing  

---

## 🧩 K-Means Clustering (Unsupervised)
- Number of clusters: **k = 2**
- Clusters were mapped to actual labels using **majority voting**
- Evaluated using:
  - Cluster accuracy
  - Confusion matrix
  - PCA visualization (2D)

---

## 👨‍🏫 KNN Classification (Supervised)
- KNN trained on **scaled training data**
- `k = 5`
- Evaluated on test data using:
  - Accuracy
  - Precision
  - Recall
  - F1-score
  - Confusion Matrix
  - Classification Report

---

## 📊 Evaluation Metrics
The following metrics were generated after training the model:

- **Accuracy**
- **Precision**
- **Recall**
- **F1 Score**
- Visualization for clusters & confusion matrices

---

## 📁 Project Structure
