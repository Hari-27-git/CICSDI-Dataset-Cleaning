Cyber Security Dataset Cleaning – CICIDS/CIC-IDS Style Features

This project focuses on cleaning and preprocessing a large cybersecurity network traffic dataset containing 79 features and over 225K rows. The goal is to make the dataset analysis-ready by removing duplicates, fixing data types, handling missing values, and preparing it for ML-based intrusion detection.

📌 Dataset Overview

Total rows (original): 225,745

Total columns: 79

Final rows after cleaning: 223,112

Label column: BENIGN or attack classes

Dataset type: Network flow features (CICIDS-style)

📊 Steps Performed in the Project

1️⃣ File Loading

Uploaded CSV using Google Colab’s files.upload().

Handled filename variations like
cyber security project sheet.csv and
cyber security project sheet (1).csv.


2️⃣ Initial Data Inspection

Used:

df.head()
df.tail()
df.info()
df.describe()

Checked:

Basic statistics

Column types

Ranges (min/max)

Summary of network flow features


3️⃣ Missing Value Check

df.isnull().sum()

Result:
✔ No missing values in any of the 79 columns.


4️⃣ Duplicate Detection and Removal

df.duplicated().sum()   # 2633 duplicates
df = df.drop_duplicates()

Final dataset shape:
✔ 223,112 rows
✔ 79 columns


5️⃣ Column Name Fixing

Removed unwanted whitespace:

df.columns = df.columns.str.strip()


6️⃣ Numeric Conversion and Cleaning

Example:

df['Total Length of Fwd Packets'] = pd.to_numeric(
    df['Total Length of Fwd Packets'], errors='coerce'
)

Handled:

Non-numeric issues

NaN conversion

Inf / -Inf handling

7️⃣ Imputation

Calculated mean:

avg = df['Total Length of Fwd Packets'].mean()

Filled missing values:

df['Total Length of Fwd Packets'].fillna(avg, inplace=True)

8️⃣ Final Dataset Verification

Checked:

Data types

Missing values

Duplicate removal

Shape integrity


Everything confirmed clean and ready for modeling.

📈 Visualizations

Generated plots such as:

Distribution of numerical features

Correlation heatmaps

Flow statistics
(Notebook contains code using matplotlib, seaborn, numpy)

📦 Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Google Colab

🚀 How to Run This Project

1. Download the notebook from this repository


2. Open Google Colab


3. Upload the CSV file


4. Run all cells step-by-step


5. Clean dataset will be produced as df

📌 Project Goal

This project is part of a cybersecurity analysis pipeline where the cleaned data will later be used for:

Intrusion Detection

ML classification

Dataset standardization

Anomaly detection research
