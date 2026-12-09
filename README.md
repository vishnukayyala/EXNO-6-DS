# EXNO-6-DS-DATA VISUALIZATION USING SEABORN LIBRARY

# Aim:
  To Perform Data Visualization using seaborn python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
```
 # Step 1: Include the necessary libraries

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

sns.set(style="whitegrid")

# Step 2: Read the dataset

df = sns.load_dataset("titanic")
print(df.head())

# Step 3: Visualize missing values

plt.figure(figsize=(8, 5))
sns.heatmap(df.isnull(), cbar=False, cmap='viridis', yticklabels=False)
plt.title("Missing Values Heatmap")
plt.show()
# Step 4: Countplot - Passenger Gender

plt.figure(figsize=(8, 5))
sns.countplot(data=df, x='sex', palette='pastel')
plt.title("Passenger Count by Gender")
plt.xlabel("Gender")
plt.ylabel("Count")
plt.show()

# Countplot - Passenger Class and Survival

plt.figure(figsize=(8, 5))
sns.countplot(data=df, x='survived', hue='class', palette='Set2')
plt.title("Survival Count by Passenger Class")
plt.xlabel("Survived (0 = No, 1 = Yes)")
plt.ylabel("Count")
plt.show()

# Step 5: Histogram - Age Distribution

plt.figure(figsize=(8, 5))
sns.histplot(data=df, x='age', bins=30, kde=True, color='skyblue')
plt.title("Age Distribution of Passengers")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()

# Step 6: Boxplot - Age across Passenger Classes

plt.figure(figsize=(8, 5))
sns.boxplot(data=df, x='pclass', y='age', palette='muted')
plt.title("Age Distribution across Passenger Classes")
plt.xlabel("Passenger Class")
plt.ylabel("Age")
plt.show()

# Step 7: Pairplot - Relationship between Features

sns.pairplot(
    df[['age', 'fare', 'pclass', 'survived']],
    hue='survived',
    palette='coolwarm'
)
plt.suptitle("Pairwise Relationships", y=1.02)
plt.show()

# Step 8: Correlation Heatmap

plt.figure(figsize=(10, 7))

corr_matrix = df.select_dtypes(include='number').corr()

sns.heatmap(
    corr_matrix,
    annot=True,
    cmap='Blues',
    linewidths=0.5
)

plt.title("Correlation Matrix Heatmap")
plt.show()
```

<img width="372" height="389" alt="image" src="https://github.com/user-attachments/assets/6168c7ee-e859-447f-b5b3-78c69d26b120" />
<img width="481" height="284" alt="image" src="https://github.com/user-attachments/assets/5db44277-3251-4131-8420-31bfbf283876" />
<img width="553" height="326" alt="Screenshot 2026-12-09 081926" src="https://github.com/user-attachments/assets/45bd36d3-c41c-4402-be34-e86603b77959" />
<img width="532" height="317" alt="Screenshot 2026-12-09 082027" src="https://github.com/user-attachments/assets/7389e414-f57d-46cc-9c67-563b9d9aa9e8" />
<img width="461" height="308" alt="Screenshot 2026-12-09 082129" src="https://github.com/user-attachments/assets/55189bc9-9f4e-4f62-82b0-e398f5b1fcfb" />
<img width="464" height="398" alt="Screenshot 2026-12-09 082215" src="https://github.com/user-attachments/assets/411a93cd-46cd-44a7-b3cc-76833b419f8a" />
<img width="292" height="83" alt="Screenshot 2026-12-09 082259" src="https://github.com/user-attachments/assets/505cb2c9-2938-4d72-9817-c6668006452e" />
<img width="432" height="320" alt="Screenshot 2026-12-09 082343" src="https://github.com/user-attachments/assets/e5d85bf6-c697-420c-9404-c78b0f4138fa" />

## Result:
 Performing Data Visualization using seaborn python library was successfully completed
