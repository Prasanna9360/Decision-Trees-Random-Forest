# 🌳 Decision Trees & Random Forest - Heart Disease Prediction

## 📌 Project Overview
This project implements Decision Tree and Random Forest models to predict heart disease using a classification dataset. It compares model performance, analyzes overfitting, and evaluates feature importance.

---

## 🎯 Objective
- Understand Decision Tree algorithm
- Analyze overfitting and control tree depth
- Implement Random Forest for better accuracy
- Interpret feature importance
- Evaluate models using cross-validation

---

## 🛠️ Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📂 Project Structure
Decision-Trees-Random-Forest/  
│── heart.csv  
│── decision_tree_rf.ipynb  
│── README.md  
│── requirements.txt  
│── images/  
  ├── decision_tree.png  
  ├── confusion_matrix.png  
  ├── feature_importance.png  
  ├── random_forest_accuracy.png  

---

## ▶️ How to Run

1. Clone the repository:
   git clone https://github.com/your-username/Decision-Trees-Random-Forest.git

2. Navigate to folder:
   cd Decision-Trees-Random-Forest

3. Install dependencies:
   pip install -r requirements.txt

4. Run the notebook:
   Open decision_tree_rf.ipynb

---

## ⚙️ Steps Performed

### 1. Data Preprocessing
- Loaded dataset using Pandas
- Checked for missing values

### 2. Decision Tree Model
- Trained Decision Tree Classifier
- Visualized the tree structure
- Evaluated using accuracy and confusion matrix

### 3. Overfitting Analysis
- Limited tree depth using `max_depth`
- Compared performance with default tree

### 4. Random Forest Model
- Trained ensemble model using multiple trees
- Compared accuracy with Decision Tree

### 5. Feature Importance
- Identified most important features affecting prediction

### 6. Cross Validation
- Evaluated model using 5-fold cross-validation

---

## 📊 Visualizations

### 🌳 Decision Tree Visualization
![Decision Tree](images/decision_tree.png)

### 🔹 Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

### 📊 Feature Importance
![Feature Importance](images/feature_importance.png)

### 🌲 Model Comparison
![Random Forest Accuracy](images/random_forest_accuracy.png)

---

## 📈 Model Performance

- Decision Tree Accuracy: **0.9853658536585366**
- Random Forest Accuracy: **0.9853658536585366**
- Cross Validation Score: **[1.         1.         1.         1.         0.98536585]**
- Mean Accuracy: **0.9970731707317073**

---

## 🔍 Key Insights
- Decision Trees are easy to interpret but prone to overfitting
- Limiting depth helps reduce overfitting
- Random Forest improves accuracy by combining multiple trees
- Feature importance helps understand key factors influencing prediction

---

## 🚀 Conclusion
Random Forest provides better generalization compared to a single Decision Tree and is more robust for classification problems.

---

## 👨‍💻 Author
Prasanna G