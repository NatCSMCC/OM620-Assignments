# OM620: Tools and Technologies for Business Analytics
## Fall 2026 with Majid Karimi

### *Note:*
#### If you have trouble seeing the images, right click on one and select "Open image in new tab"

### Introduction:
The repository "OM620-Assignments" includes my group assignments created during this class. Assignment 1 and 2 are compiled in a single notebook. Assignment 
2 draws on feedback from Assignment 1. Mistakes and missing information were addressed in Assignment 2. These assignments draw from the concepts of data cleaning and transformation. The assignments were completed using Python and the Jupyter notebooks in VS Code. Both of the assignments use the same transaction dataset. There are 760,460 rows and 9 columns in this dataset. We used pandas for data cleaning and transformation, NumPy for calculations, nrom from SciPy to find z-scores, and mquantiles from SciPy to do non-parametric analysis.

### Goal: 
Safety stock is extra inventory kept on hand to reduce risk of a stockout. Since demand can change, we wanted to calculate the best amount of safety stock for each item to avoid both stockouts and having too much inventory. The raw data need to first be cleaned because it was disorganized and had errors. After, the cleaned data was used to calculate safety stock.

### Brief description of the two assignments: 
#### Assignment 1:
Focuses on 'Data Cleaning' where we cleaned and organized raw transaction data. We formatted data frames, did inspections to identify outliers and missing values, extracted country codes, organized the data for analysis, and  created a Finished Goods (FG) and make-to-stock (MTS) subset.

#### Assignment 2: 
Uses the cleaned data from Assignment 1 to do a safety stock calculations. We aggregated the cleaned data by SKU numbers and calculated the safety stock at 75%, 90%, and 95% service levels. For the side quest at the end of Assignment 2, we used a non-parametric method using actual demand distributions to compare.

### File Descriptions within this repository:
transaction_data.csv: 

holds 760,460 rows and 9 columns

<img src="./images/transactiondata.png" alt="Alt text description" width="500">

meta_data.csv:

holds descriptions of the columns

<img src="./images/metadata.png" alt="Alt text description" width="500">

notebooks:

Assignment1and2.ipynb (this is the notebook with the compiled assignments) 


# How to view this notebook:

## 1. Download the repository
## 2. Launch VS Code
## 3. Select 

