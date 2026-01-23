# Comparative Study of Classical and Quantum Machine Learning Models  
**Quantum Computing Coursework**

---

## Project Summary

- **Task**: Binary classification (fraud detection)  
- **Dataset**: Banknote Authentication (UCI Machine Learning Repository)  
- **Classical Models**:
  - Support Vector Classifier (Linear, Polynomial, RBF, Sigmoid)
  - Multi-Layer Perceptron (MLP)
  - K-Nearest Neighbours (KNN)
  - Random Forest
  - Gradient Boosting
- **Quantum Models**:
  - Quantum Support Vector Classifier (QSVC)
  - Quantum Neural Network (QNN)

Quantum models are implemented using **Qiskit Machine Learning** and executed on the **Qiskit Aer simulator** under **NISQ-era constraints**.

---

## Dataset

- **Name**: Banknote Authentication Dataset  
- **Source**: UCI Machine Learning Repository  
- **Access**: https://archive.ics.uci.edu/dataset/267/banknote+authentication  

The dataset consists of numerical features extracted from banknote images using wavelet transforms. Each instance is labelled as **genuine** or **forged**, making it suitable for fraud detection and binary classification experiments.

---

## Preprocessing Pipeline

The following preprocessing steps are applied:

1. Train–test split (80/20)
2. Feature standardisation using `StandardScaler`
3. Dimensionality reduction using PCA (2 components)
4. Min–Max scaling for quantum models only (to enable angle encoding)

All preprocessing operations are fitted on the training data and applied to the test data to prevent data leakage.

---

## Model Implementation

### Classical Machine Learning
Classical models are implemented using **scikit-learn**, providing strong and widely accepted baselines for comparison.

### Quantum Machine Learning
Quantum models are implemented using **Qiskit Machine Learning**:
- **QSVC** uses a quantum kernel based on state fidelity computed from a ZZ feature map.
- **QNN** is a parameterised quantum circuit model optimised using the COBYLA algorithm.

Quantum circuits are executed using the **SamplerV2** primitive on the Qiskit Aer simulator.

---

## Evaluation Methodology

Model performance is evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrices

Two evaluation settings are considered:
1. **Full test set**: classical models only
2. **Reduced test subset**: classical and quantum models evaluated on the same data to ensure fair comparison under computational constraints

---

## How to Run the Notebook

1. Upload `QC_coursework.ipynb` to Google Colab  
2. Run all cells sequentially from top to bottom  

Due to frequent Qiskit updates, Google Colab is recommended for reproducibility.

---

## Computational Considerations

Quantum models are trained and evaluated on reduced subsets of the dataset due to:
- quadratic scaling of quantum kernel computation  
- repeated circuit execution in variational algorithms  

Classical models are evaluated on the same subsets to maintain methodological fairness.  
No claims of quantum advantage are made.

---

## References

Key references include:
- Ajibosin & Cetinkaya (2024)
- Havlíček et al. (2019)
- Preskill (2018)
- Qiskit Machine Learning Documentation
- Scikit-learn Documentation  

The full reference list is provided in the accompanying coursework report.


