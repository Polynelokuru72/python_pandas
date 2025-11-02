

# 🐼 **Pandas Roadmap: Beginner → Advanced**

A comprehensive guide to mastering **Pandas** — from zero to expert — designed to prepare you for **data cleaning**, **exploratory data analysis (EDA)**, and **data science workflows**.

---

## 📘 **Table of Contents**

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Core Data Structures](#core-data-structures)
4. [Data Inspection](#data-inspection)
5. [Selection & Indexing](#selection--indexing)
6. [Data Operations](#data-operations)
7. [Data Cleaning & Transformation](#data-cleaning--transformation)
8. [Grouping, Aggregation & Pivoting](#grouping-aggregation--pivoting)
9. [Merging, Joining & Concatenation](#merging-joining--concatenation)
10. [Datetime & Time Series](#datetime--time-series)
11. [Categorical Data & Encoding](#categorical-data--encoding)
12. [Advanced Topics](#advanced-topics)
13. [Practice Projects & Datasets](#practice-projects--datasets)
14. [Recommended Resources](#recommended-resources)

---

## 🧠 **1. Introduction**

**Pandas** = *Python Data Analysis Library*

It provides two key data structures:

* **Series** → 1D labeled array
* **DataFrame** → 2D labeled data table (like Excel)

It’s built on top of **NumPy**, and it’s essential for **data cleaning, exploration, and feature engineering**.

---

## ⚙️ **2. Getting Started**

### Installation

```bash
pip install pandas numpy matplotlib openpyxl
```

### Importing Pandas

```python
import pandas as pd
import numpy as np
```

### Reading Data

```python
df = pd.read_csv("data.csv")
df = pd.read_excel("data.xlsx")
df = pd.read_json("data.json")
df = pd.read_sql(query, connection)
```

### Exporting Data

```python
df.to_csv("output.csv", index=False)
df.to_excel("output.xlsx", index=False)
```

---

## 🧩 **3. Core Data Structures**

### Series

```python
s = pd.Series([10, 20, 30], index=['a','b','c'])
```

### DataFrame

```python
data = {'Name': ['Alice', 'Bob'], 'Age': [25, 30]}
df = pd.DataFrame(data)
```

### Basic Attributes

```python
df.shape       # (rows, columns)
df.columns     # column names
df.index       # row labels
df.dtypes      # data types
```

---

## 🔍 **4. Data Inspection**

```python
df.head()          # First 5 rows
df.tail(3)         # Last 3 rows
df.info()          # Summary
df.describe()      # Statistics
df.sample(5)       # Random rows
df.memory_usage()  # Memory info
```

---

## 🎯 **5. Selection & Indexing**

### Selecting Columns

```python
df['Age']
df[['Name', 'Age']]
```

### Selecting Rows

```python
df.loc[0]        # by label
df.iloc[0]       # by position
df.iloc[0:3]     # slicing rows
```

### Conditional Selection

```python
df[df['Age'] > 25]
df[(df['Age'] > 25) & (df['Gender'] == 'F')]
```

### Setting New Index

```python
df.set_index('Name', inplace=True)
df.reset_index(inplace=True)
```

---

## ⚙️ **6. Data Operations**

### Adding & Removing Columns

```python
df['Age_in_10yrs'] = df['Age'] + 10
df.drop('Age_in_10yrs', axis=1, inplace=True)
```

### Renaming Columns

```python
df.rename(columns={'Name': 'FullName'}, inplace=True)
```

### Sorting

```python
df.sort_values(by='Age', ascending=False)
df.sort_index()
```

### Unique & Value Counts

```python
df['Gender'].unique()
df['Gender'].value_counts()
```

---

## 🧹 **7. Data Cleaning & Transformation**

### Handling Missing Data

```python
df.isnull().sum()
df.dropna(subset=['Age'], inplace=True)
df['Salary'].fillna(df['Salary'].mean(), inplace=True)
```

### Handling Duplicates

```python
df.duplicated().sum()
df.drop_duplicates(inplace=True)
```

### Changing Data Types

```python
df['Age'] = df['Age'].astype(int)
```

### Replacing Values

```python
df['Gender'].replace({'M': 'Male', 'F': 'Female'}, inplace=True)
```

### String Operations

```python
df['Name'] = df['Name'].str.upper()
df['Email'].str.contains('@')
```

### Binning & Categorizing

```python
df['AgeGroup'] = pd.cut(df['Age'], bins=[0,18,30,50,100], labels=['Teen','Young','Adult','Senior'])
```

---

## 📊 **8. Grouping, Aggregation & Pivoting**

### GroupBy

```python
df.groupby('Gender')['Salary'].mean()
df.groupby(['Department', 'Gender']).agg({'Salary':['mean','max']})
```

### Pivot Table

```python
pd.pivot_table(df, values='Salary', index='Department', columns='Gender', aggfunc='mean')
```

### Crosstab

```python
pd.crosstab(df['Department'], df['Gender'])
```

---

## 🔗 **9. Merging, Joining & Concatenation**

### Merge (SQL-style)

```python
pd.merge(df1, df2, on='id', how='inner')
pd.merge(df1, df2, left_on='A', right_on='B', how='outer')
```

### Join (using index)

```python
df1.join(df2, how='left')
```

### Concatenate (stacking)

```python
pd.concat([df1, df2], axis=0)   # vertical
pd.concat([df1, df2], axis=1)   # horizontal
```

---

## ⏰ **10. Datetime & Time Series**

### Convert & Extract

```python
df['Date'] = pd.to_datetime(df['Date'])
df['Year'] = df['Date'].dt.year
df['Month'] = df['Date'].dt.month
df['Day'] = df['Date'].dt.day
```

### Set Index & Resample

```python
df.set_index('Date', inplace=True)
df.resample('M').mean()   # monthly average
```

### Time Filtering

```python
df['2024-01':'2024-03']
```

---

## 🧮 **11. Categorical Data & Encoding**

```python
df['Gender'] = df['Gender'].astype('category')
df['Gender'].cat.codes        # numerical codes

# One-hot encoding
pd.get_dummies(df, columns=['Department'])
```

---

## 🚀 **12. Advanced Topics**

### Apply & Lambda

```python
df['Score2'] = df['Score'].apply(lambda x: x**2)
```

### Map

```python
df['Gender_Code'] = df['Gender'].map({'Male': 1, 'Female': 0})
```

### Query Method

```python
df.query("Age > 30 and Gender == 'Male'")
```

### Window Functions

```python
df['RollingAvg'] = df['Sales'].rolling(window=3).mean()
```

### MultiIndex (Hierarchical Indexing)

```python
df.set_index(['Department', 'Gender'], inplace=True)
df.loc[('IT', 'Male')]
```

### Performance Optimization

```python
df = df.astype({'col1': 'category', 'col2': 'float32'})
df.info(memory_usage='deep')
```

---

## 💻 **13. Practice Projects & Datasets**

| Project                         | Description                                                   |
| ------------------------------- | ------------------------------------------------------------- |
| **Titanic Data Analysis**       | Explore survival patterns using grouping and filtering        |
| **Student Performance Dataset** | Compute summary statistics and visualize scores               |
| **Sales Data Cleaning**         | Handle missing values, duplicates, and merge multiple sources |
| **Stock Time Series**           | Analyze stock trends and compute moving averages              |

### Free Datasets:

* [Kaggle Datasets](https://www.kaggle.com/datasets)
* [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/index.php)
* [Data.gov](https://data.gov)

---

## 📚 **14. Recommended Resources**

* 📘 [Official Pandas Docs](https://pandas.pydata.org/docs/)
* 🎓 [Kaggle Pandas Course](https://www.kaggle.com/learn/pandas)
* 📗 *Python for Data Analysis* by Wes McKinney
* 💻 [Pandas Tutorial by DataCamp](https://www.datacamp.com/courses/pandas-foundations)
* 📺 [FreeCodeCamp Pandas Crash Course (YouTube)](https://www.youtube.com/watch?v=vmEHCJofslg)

---

## ✅ **Final Goal**

By mastering everything above, you’ll be able to:

* Import, clean, and prepare raw data
* Transform and merge multiple data sources
* Create meaningful summaries for reports and dashboards
* Transition smoothly into **data cleaning**, **EDA**, and **visualization**

---


