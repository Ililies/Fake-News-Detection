# Fake News Detection

## CS432 - Artificial Intelligence Project

### Project Overview
This project uses Machine Learning and Natural
Language Processing to classify English news
articles as real or fake.

### Dataset
ISOT Fake News Dataset.

The dataset is divided into:
- Training: 30,922 articles
- Validation: 3,819 articles
- Testing: 3,823 articles

Validation and testing sizes are reported
after removing exact content overlap.

### Algorithms
- Logistic Regression
- Linear Support Vector Machine (SVM)

### Feature Extraction
TF-IDF with unigrams and bigrams.

### Results

| Model | Validation Accuracy | Test Accuracy |
|---|---|---|
| Logistic Regression | 98.17% | 97.54% |
| Linear SVM | 98.87% | 98.59% |

Best Model: Linear SVM.

### Installation

pip install notebook pandas numpy scikit-learn matplotlib joblib

### How to Run
1. Obtain the dataset files separately.
2. Place train.zip and val_test.zip in the project folder.
3. Start Jupyter Notebook.
4. Open Fake_News_Parts_2_3.ipynb.
5. Run the cells in order.

### Ethical Considerations
The model provides predictions based on learned
text patterns and should not replace independent
fact-checking.

### Tools
- Python
- Jupyter Notebook
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- GitHub
