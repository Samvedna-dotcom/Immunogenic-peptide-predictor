# 🧬 ML-Based Immunogenic Peptide Predictor

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)
![ROC-AUC](https://img.shields.io/badge/ROC--AUC-0.883-brightgreen)
![Status](https://img.shields.io/badge/Status-Complete-success)

> Predicting immunogenic peptides for vaccine development 
> using machine learning and physicochemical features.


## 👩‍🔬 About This Project

This project develops a machine learning model to predict 
whether a peptide sequence is immunogenic - a key step in 
vaccine design and immunotherapy development.

**Developed by:** Samvedna  
**Background:** PhD in Biological Sciences & Engineering  
**Duration:** 4 days  

---

## 🎯 Project Aim

To build a classifier that distinguishes immunogenic 
from non-immunogenic peptides using:
- Amino acid composition
- Physicochemical properties
- Structural propensity features

---

## 📊 Results

| Model | Accuracy | ROC-AUC |
|-------|----------|---------|
| Logistic Regression | 80.5% | **0.883** 🏆 |
| SVM | 80.2% | 0.876 |
| Random Forest | 79.0% | 0.874 |

**Best Model:** Logistic Regression with ROC-AUC of 0.883
> This score falls within the range of published 
> immunogenicity prediction tools (0.75-0.90)

---

## 🔬 Methodology

### 1. Data Collection
- **Positive examples:** Experimentally validated 
  epitopes from IEDB database
- **Negative examples:** Generated non-immunogenic 
  peptide sequences
- **Total dataset:** 10,000 peptides (balanced)
- **Peptide length:** 9 amino acids (MHC Class I)

### 2. Feature Extraction (39 features)
- **Amino Acid Composition** - frequency of all 20 AAs
- **Physicochemical Properties:**
  - Molecular weight
  - Hydrophobicity (GRAVY score)
  - Isoelectric point
  - Aromaticity
  - Instability index
- **Structural Features:**
  - Helix, sheet, turn fractions
  - Net charge
  - Aromatic count

### 3. Machine Learning Models
- Logistic Regression
- Random Forest (100 trees)
- Support Vector Machine (RBF kernel)

### 4. Evaluation
- 80/20 train-test split
- Stratified sampling
- ROC-AUC as primary metric

---

---

## 🛠️ Tools & Libraries

```python
# Core
Python 3.8+
Jupyter Notebook

# Data
pandas
numpy

# Bioinformatics
biopython

# Machine Learning
scikit-learn

# Visualization
matplotlib
seaborn
```

---

## 🚀 How to Run

### 1. Clone this repository
```bash
git clone https://github.com/YOUR-USERNAME/immunogenic-peptide-predictor.git
```

### 2. Install dependencies
```bash
pip install pandas numpy biopython scikit-learn matplotlib seaborn
```

### 3. Run notebooks in order
Day1_Data_Collection.ipynb
Day2_Feature_Extraction.ipynb
Day3_Model_Training.ipynb
Day4_Predictor_Tool.ipynb
---

## 🔮 How to Predict a New Peptide

```python
# Load predictor
import pickle
import pandas as pd

model  = pickle.load(open('best_model.pkl', 'rb'))
scaler = pickle.load(open('scaler.pkl', 'rb'))

# Predict any 9-mer peptide
peptide = "GILGFVFTL"  # Influenza epitope
result  = predict_peptide(peptide)

print(result['prediction'])    # IMMUNOGENIC
print(result['immunogenic_prob'])  # 87.3%
```

---

## 📈 Key Visualizations

### ROC Curves
![ROC Curves](roc_curves.png)

### Feature Importance
![Feature Importance](feature_importance.png)

---

## ⚠️ Limitations & Future Work

### Current Limitations
- Negative dataset uses random peptides
  (not experimentally validated negatives)
- Only covers 9-mer peptides (MHC Class I)
- Homopolymeric sequences may be misclassified

### Future Improvements
- [ ] Add MHC Class II epitopes (12-20 mers)
- [ ] Use experimentally validated negatives
- [ ] Integrate AlphaFold structural features
- [ ] Deploy as web application
- [ ] Expand to emerging pathogen epitopes
- [ ] Add MHC allele-specific predictions

---

## 📚 References

1. Vita R, et al. (2019). The Immune Epitope Database 
   (IEDB): 2018 update. *Nucleic Acids Research.*

2. Nielsen M, Andreatta M. (2016). NetMHCpan-3.0; 
   improved prediction of binding to MHC class I 
   molecules. *Genome Medicine.*

3. Paul S, et al. (2016). Benchmarking predictions 
   of MHC class I restricted T cell epitopes. 
   *PLoS Computational Biology.*

---

## 👩‍💻 About the Author

**Samvedna**  
PhD in Biological Sciences & Engineering  
Specialization: Bispecific Antibody Design & 
Computational Immunology  

📧 sainisamvedna@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/samvedna-s-23259a7b/)  
🔬 [ORCID](https://orcid.org/my-orcid?orcid=0000-0002-3374-2970)  

---

## 📄 License

This project is open source under the 
[MIT License](LICENSE)

---

*Built as part of a bioinformatics internship 
application project - 2026*
