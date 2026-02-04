# aiml-intern-tasks
Intern ML tasks: Iris classification and California housing price prediction (notebook + script/UI versions).

# ML Intern Tasks (2/3): Iris + House Price Prediction

This repo contains two ML tasks, each provided in **both formats**:
- **Notebook (.ipynb)**: easy to review, includes outputs/plots
- **Python script (.py)**: clean runnable code (and UI if using Gradio)

---

## 1) Iris Flower Classification

**Goal:** Predict iris species (setosa / versicolor / virginica) from 4 measurements.

**Dataset:** `sklearn.datasets.load_iris()` (built-in)

**Workflow**
- Load dataset into a Pandas DataFrame
- Basic checks (`head`, `shape`, class distribution)
- Simple visualization
- Train/test split
- Train classifier (e.g., StandardScaler + KNN)
- Evaluate using accuracy, confusion matrix, and classification report

**Files**
- Notebook: `Iris_Classification.ipynb`
- Script/App: `Iris_app.py`

---

## 2) House Price Prediction (California Housing)

**Goal:** Predict median house value from 8 numeric features (income, rooms, location, etc.).

**Dataset:** `sklearn.datasets.fetch_california_housing()` (built-in)

**Important note about units**
- Target values are in **$100,000 units**.
  - Example: prediction `1.43` ≈ **$143,000**

**Workflow**
- Load dataset into a Pandas DataFrame
- Quick exploration (`describe`, simple plots)
- Train/test split
- Train regression model (e.g., StandardScaler + Ridge)
- Evaluate using MAE, RMSE, and R²
- (Optional) Display prediction in USD for clarity

**Files**
- Notebook: `House_Price_Prediction.ipynb`
- Script/App: `House_app.py`

---

## How to Run

### Option A: Run notebooks in Colab (recommended)
Open:
- `Iris_Classification.ipynb`
- `House_Price_Prediction.ipynb`
and run all cells.

### Option B: Run scripts locally
Install dependencies:
```bash
pip install numpy pandas scikit-learn matplotlib gradio

Run :
python Iris_app.py
python House_app.py


Outputs

Iris: predicted species + accuracy, confusion matrix, classification report

House: predicted value (with unit context) + MAE, RMSE, R² on test set
