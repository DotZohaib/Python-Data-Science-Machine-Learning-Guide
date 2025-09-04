
# Python Data Science & Machine Learning 


---

## 🛠 Libraries Used
1. **NumPy**: For numerical operations.
2. **Pandas**: For handling datasets (CSV, Excel, etc.).
3. **Matplotlib & Seaborn**: For visualization (graphs, plots).
4. **Scikit-learn**: For ML models (train, test, predict).

---

## 📂 Load Data
```python
import pandas as pd

# Load CSV file
data = pd.read_csv('filename.csv')
print(data.head())
```

---

## ❌ Check Null Values
```python
print(data.isnull().sum())
```

---

## 🔁 Check Duplicate Values
```python
print(data.duplicated().sum())
```

---

## 🧠 Choose Model Based on Data
- **Classification** (Yes/No, 0/1): LogisticRegression, DecisionTreeClassifier
- **Regression** (Numbers): LinearRegression
- **Clustering** (Groups): KMeans

---

## ✂️ Train-Test Split
```python
from sklearn.model_selection import train_test_split

X = data.drop('target', axis=1)
y = data['target']

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

---

## 📊 Plot Graphs
```python
import matplotlib.pyplot as plt
import seaborn as sns

sns.heatmap(data.corr(), annot=True)
plt.show()
```

---

## 🔧 Fit (Train) the Model
```python
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)
```

---

## 📈 Score the Model
```python
print(model.score(X_test, y_test))
```

---

## 🔮 Predict
```python
predictions = model.predict(X_test)
print(predictions)
```

---

## 📓 Example Notebook
Save all this code in a `DataScience.ipynb` Jupyter Notebook for easy execution.
```bash
jupyter notebook DataScience.ipynb
```

---

### 🚀 Summary
1. Install libraries (NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn)
2. Load data
3. Check null/duplicate values
4. Choose correct ML model
5. Train-test split
6. Fit and score
7. Predict
8. Visualize graphs

---
