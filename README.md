# 🏥 Insurance Dataset Analysis

A complete **Exploratory Data Analysis (EDA) and Data Preprocessing project** using Python and the Insurance dataset.

The project analyzes factors such as **age, BMI, number of children, smoking status, gender, region, and insurance charges** to understand their relationships with medical insurance costs.

---

## 📌 Project Overview

The main objective of this project is to understand the insurance dataset through:

* Exploratory Data Analysis (EDA)
* Data cleaning
* Duplicate removal
* Categorical data encoding
* Feature engineering
* Feature scaling
* Correlation analysis
* Pearson correlation analysis

The target variable in this analysis is **`charges`**, which represents the medical insurance charges.

---

## 📂 Dataset

The dataset is loaded from:

```text
data/insurance.csv
```

### Features

| Feature    | Description                    |
| ---------- | ------------------------------ |
| `age`      | Age of the individual          |
| `sex`      | Gender                         |
| `bmi`      | Body Mass Index                |
| `children` | Number of children/dependents  |
| `smoker`   | Whether the person is a smoker |
| `region`   | Residential region             |
| `charges`  | Medical insurance charges      |

---

## 🛠️ Technologies & Libraries

The project uses:

* 🐍 Python
* 🐼 Pandas
* 🔢 NumPy
* 📊 Matplotlib
* 📈 Seaborn
* 🧮 SciPy
* 🤖 Scikit-learn

---

## 🔍 Exploratory Data Analysis

The following EDA techniques are performed:

### Dataset Inspection

* Dataset shape
* First and last records
* Data types
* Statistical summary
* Column information
* Missing-value checking

```python
df.shape
df.head()
df.tail()
df.info()
df.describe()
df.isnull().sum()
```

### Data Visualization

The project uses several visualizations:

* Histograms
* KDE plots
* Pair plots
* Count plots
* Box plots
* Correlation heatmap

Example:

```python
sns.histplot(df['age'], kde=True)
```

---

## 🧹 Data Cleaning & Preprocessing

A copy of the original dataset is created before preprocessing:

```python
df_cleaned = df.copy()
```

### Removing Duplicates

Duplicate records are removed:

```python
df_cleaned.drop_duplicates(inplace=True)
```

### Encoding Gender

The `sex` column is converted into numerical values:

```text
male   → 0
female → 1
```

and renamed to:

```text
is_female
```

### Encoding Smoking Status

The `smoker` column is converted into:

```text
no  → 0
yes → 1
```

and renamed to:

```text
is_smoker
```

### One-Hot Encoding

The `region` column is converted into separate binary columns:

```text
region_northeast
region_northwest
region_southeast
region_southwest
```

---

## ⚙️ Feature Engineering

A new feature called **`bmi_category`** is created using BMI ranges.

| BMI Range     | Category    |
| ------------- | ----------- |
| `< 18.5`      | Underweight |
| `18.5 – 24.9` | Normal      |
| `25 – 29.9`   | Overweight  |
| `>= 30`       | Obese       |

The categorical BMI feature is then converted into dummy variables.

---

## 📏 Feature Scaling

Standardization is applied to:

```python
['age', 'bmi', 'children']
```

using Scikit-learn's `StandardScaler`.

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()

df_cleaned[cols] = scaler.fit_transform(df_cleaned[cols])
```

This transforms the selected numerical features to a standardized scale.

---

## 📊 Correlation Analysis

A correlation heatmap is used to understand relationships between numerical variables.

```python
sns.heatmap(
    df.corr(numeric_only=True),
    annot=True,
    cmap='Blues'
)
```

The project also calculates **Pearson correlation coefficients** between selected features and the target variable `charges`.

```python
from scipy.stats import pearsonr
```

The resulting dataframe contains:

```text
Feature
Pearson Correlation
```

and is sorted according to the correlation value.

---

## 📈 Project Workflow

```text
Dataset
   ↓
Data Loading
   ↓
Data Inspection
   ↓
Exploratory Data Analysis
   ↓
Data Cleaning
   ↓
Categorical Encoding
   ↓
Feature Engineering
   ↓
Feature Scaling
   ↓
Correlation Analysis
   ↓
Feature Extraction
```

---

## 💡 Key Learning Outcomes

Through this project, I practiced:

* Loading datasets with Pandas
* Understanding dataset structure
* Detecting missing values
* Removing duplicate records
* Data visualization using Matplotlib and Seaborn
* Encoding categorical variables
* One-hot encoding
* Feature engineering
* Feature scaling
* Pearson correlation
* Selecting features based on correlation

---

## 📁 Project Structure

```text
Insurance_Project/
│
├── data/
│   └── insurance.csv
│
├── .gitignore
├── Insurance.ipynb
├── requirements.txt
└── README.md
```

### 📌 File Description

| File / Folder      | Description                                                    |
| ------------------ | -------------------------------------------------------------- |
| `data/`            | Contains the insurance dataset                                 |
| `insurance.csv`    | Dataset used for EDA and data analysis                         |
| `.gitignore`       | Specifies files and folders that should not be tracked by Git  |
| `Insurance.ipynb`  | Jupyter Notebook containing the complete EDA and preprocessing |
| `requirements.txt` | Contains all Python libraries required for the project         |
| `README.md`        | Project documentation                                          |

---

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/opyadav-07/insurance-cost-prediction-ml.git
```

### 2. Navigate to the Project Directory

```bash
cd insurance-cost-prediction-ml
```

### 3. Create a Virtual Environment

Creating a virtual environment is recommended to keep project dependencies isolated.

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

All required libraries are listed in `requirements.txt`.

Install them using:

```bash
pip install -r requirements.txt
```

### 6. Run the Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
Insurance.ipynb
```

You can also open the notebook using **JupyterLab** or **VS Code**.

---

## 📦 Requirements

The `requirements.txt` file contains the dependencies required to run this project.

```text
numpy
pandas
matplotlib
seaborn
scipy
scikit-learn
jupyter
```

Install all dependencies with:

```bash
pip install -r requirements.txt
```

Using `requirements.txt` makes it easier for anyone cloning the repository to install all the required libraries with a single command.

---

## 🔮 Future Improvements

The current project focuses on **EDA and preprocessing**. Possible future improvements include:

* Build a Linear Regression model
* Compare multiple regression algorithms
* Perform train-test splitting
* Evaluate models using MAE, MSE and R²
* Perform hyperparameter tuning
* Create a complete insurance cost prediction application
* Deploy the final model as a web application

---

## 👨‍💻 Author

**Om Prakash Kr**

B.Tech — Computer Science Engineering

Specialization: Data Science

---

## ⭐ If you found this project useful

Consider giving the repository a ⭐ on GitHub!
