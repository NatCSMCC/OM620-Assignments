# OM620: Tools and Technologies for Business Analytics
## Fall 2026 with Majid Karimi
## Link to my repository: [OM620-Assignments](https://github.com/NatCSMCC/OM620-Assignments)

### *Note:*
#### If you have trouble seeing the images, right click on one and select "Open image in new tab"


### Introduction:
This project shows how Python and Jupyter notebooks within VS Code can be used to clean, transform, and analyze transaction data to help with inventory planning. The repository "OM620-Assignments" is a compilation of my group assignments created during this class into 2 parts. Both of the parts use the same transaction dataset. There are 760,460 rows and 9 columns in this dataset. 

### Overview and Goals: 
Safety stock is extra inventory kept on hand to reduce risk of a stockout. Since demand can change, we wanted to calculate the best amount of safety stock for each item to avoid both stockouts and having too much inventory. The raw data need to first be cleaned because it was disorganized and had errors. After, the cleaned data was used to calculate safety stock.

#### Part 1: Cleaning and Preparing Transaction Data
Focuses on 'Data Cleaning' where we cleaned and organized raw transaction data. We formatted data frames, did inspections to identify outliers and missing values, extracted country codes, organized the data for analysis, and  created a Finished Goods (FG) and make-to-stock (MTS) subset.

#### Part 2: Calculating and Analyzing Safety Stock
Uses the cleaned data from Part 1 to do a safety stock calculations. We aggregated the cleaned data by SKU numbers and calculated the safety stock at 75%, 90%, and 95% service levels. At the end of Part 2, we used a non-parametric method using actual demand distributions to compare.

###  Python Libraries Used:

1. pandas: Data cleaning, inspection, filtering, and transformation.
2. NumPy: Numerical calculations.
3. SciPy (norm): Calculating z-scores for different service levels.
4. SciPy (mquantiles): Non-parametric analysis using actual demand distributions.

### File Descriptions within this repository:

### data:

_transaction_data.csv:_ 

holds 760,460 rows and 9 columns

<img src="./images/transactiondata.png" alt="Alt text description" width="500">

_meta_data.csv:_

holds descriptions of the columns

<img src="./images/metadata.png" alt="Alt text description" width="500">

### notebooks:

Assignment1and2.ipynb (this is the notebook with the compiled assignments) 


# How to view this notebook:

1. Download the repository zip file under the green "Code" button
2. Unzip the file in your file explorer
3. Launch VS Code (assuming Python is already installed - if not, do so)
4. Select "open file" in VS Code
5. Select the unzipped GitHub clone folder that you just downloaded and extracted
6. Make sure that any datafiles (.csv) are unzipped within your file explorer
7. Install the jupyter extension in VS Code
8. Install the necessary packages (pip install pandas numpy scipy jupyter)
9. Run all

# Let's look at the notebook:

## Part 1: Clean and Prepare Transaction Data

### Step 1: Data Cleaning and Preparation

<img src="./images/a1s1.png" alt="Alt text description" width="500">

Here, we are focusing on data cleaning. We want to inspect and fix any issues/errors in the dataset. After importing Pandas and NumPy, we loaded the transaction dataset. 

We used .info() and .sample() to understand the data and see some examples. Putting 5 inside the () shows 5 random samples.

<img src="./images/a1s2.png" alt="Alt text description" width="500">

### Step 2: Correcting Column Names

After running, we can see the column names do not match the naming convention in the metadata. 
We changed them to this:

sku_numb3r - has a 3 instead of an e → change to sku_number  

Manufacturing Site - has capitalization and a space → change to manufacturing_site  

Division Code - has capitalization and a space → change to division_code

<img src="./images/a1s3.png" alt="Alt text description" width="500">


### Step 3: Data inspection and Identifying Outliers

Here, we wanted to see if the numerical columns and identity values look correct using .describe()

We can see that there are three things that needed to be addressed: lead time, unit price, and order quantity.

<img src="./images/a1s4.png" alt="Alt text description" width="500">

__Lead time__ values were abnormally high (up to 2,800 days). Most were 28 days exactly.

__Unit price__ has a negative minimum (-1,018). Prices should not be negative numbers. 

__Order quantity__ also has a negative (-135). 

### Step 4: Correct Lead Times and Unit Price

#### Lead Time:

10 transactions had unusually high lead times. The values had added 00 to the correct number (21 → 2,100 and 28 → 2,800).

#### Unit Price:

There were also 10 negative unit prices. They seem to be normal prices with a negative sign added accidentally.
We used .abs() to convert them into positive numbers.

#### Order Quantity:

There were also 39,107 negative order quantities, but this could be due to returns/cancellations, so we didn't change these. 

<img src="./images/a1s5.png" alt="Alt text description" width="500">


### Step 5: Handling Missing Values 

We first used 

```
transactions.isna().sum()
```

to find the total amount of missing values.

The columns with missing values are sku_number (2,623), inventory_type (13,042), stocking_type (15,173), manufacturing_site (147,478), and division_code (53,231). The columns lead_time, unit_price, transaction_date, and order_quantity had no missing values.

We removed rows with missing SKU numbers, inventory types, and stocking tpes.

<img src="./images/a1s6.png" alt="Alt text description" width="500">

Regarding missing manufacturing sites and division codes, we used "Unknown" instead of removing the rows so we could keep more of the original transaction data.

<img src="./images/a1s7.png" alt="Alt text description" width="500">

### Step 6: Extract Country Codes

After examining manufacturing_site column using:

```
transactions_clean["manufacturing_site"].value_counts()
```

We created a new column called "country_code" and extrated the info from manufacturing_site.

<img src="./images/a1s8.png" alt="Alt text description" width="500">

We saw that there were US (USA), CA (Canada), PL (Poland), JP (Japan)

.str.startswith() helped us identify the country codes and .loc assigned them to the new column. Missing manufacturing site info was labeled "Unknown."

### Step 7: FG and MTS Filtering

To calculate safety stock, we needed to focus on items that are held in inventory (MTS) and those that are ready to sell (FG). 

This makes it so the dataset only contains relevant transactions. There were 360 unique SKUs, 20 manufacturing sites, and 55 divisions. This also includes the unknowns.

```
filtered_data["sku_number"].value_counts()

filtered_data["manufacturing_site"].value_counts()

filtered_data["division_code"].value_counts().count()
```

### Step 8: Analyze Transaction Quantities and Sales Values

We looked at the largest and smallest transactions based on order quantity. We used .sort_values() and .head(10) to

1. Arrange the values
2. Display first 10 results

Then we created a new column called total_sales_value by multiplying unit price x order quantity.

```
filtered_data["total_sales_value"] = (filtered_data["order_quantity"] * filtered_data["unit_price"])
filtered_data.sample(5)
```

Then, we were able to identify top and bottom 10 transactions based on total sales value. 

```
filtered_data.sort_values("total_sales_value", ascending = False).head(10)
```

## Findings:

- The analysis is again done on the FG and MTS subset, so we should end up with safety stock values for 360 SKUs.
- The lead times are now only 14, 21 or 28 days, which matters because lead time is part of the safety stock formula.
- The negative order quantities are now converted to positive values. This is important because the standard deviation of order quantity is part of the safety stock formula.

## From Data Cleaning to Safety Stock Analysis

The previous steps focused on cleaning, preparing, and validating the transaction data. This was necessary because safety stock calculations depend on accurate demand and lead time information. Now we can aggregate the transactions by SKU and calculate safety stock at 75%, 90%, and 95% service levels. Then we will compare these results with a non-parametric method that uses actual demand distributions instead assuming normal distribution.

# Part 2:

### Step 9: Clean the Data (Again)

We repeated the steps from the previous part here. Based on the feedback, we 

1. changed negative order quantities to be converted to positive values with .abs(). We had kept them previously because we believed they could be returns/cancellations.
2. Missing values were replaced with Unknown (to keep more data)
3. Corrected lead times and negative unit prices (again)

### Step 10: Group by SKU

The dataset has one row per transaction. Safety stock requires statistics for each individual item. So, we filtered the data to include FG and MTS and rows with known SKU.

We calculated these with .groupby() and .aggregate() which creates a summary table with one row per 360 SKU

<img src="./images/a2s2.png" alt="Alt text description" width="500">

### Step 11: Calculate Z-scores

We found the z-scores for each service level.

<img src="./images/a2s3.png" alt="Alt text description" width="500">

### Step 12: Calculate safety stock

Using this formula: 

**Safety stock = z × o × √L**

z: service level
o: standard deviation of order quant
L: Avg lead time

```
sku_stats["safety_stock_75"] = z_75 * sku_stats["std_quantity"] * np.sqrt(sku_stats["avg_lead_time"])
sku_stats["safety_stock_90"] = z_90 * sku_stats["std_quantity"] * np.sqrt(sku_stats["avg_lead_time"])
sku_stats["safety_stock_95"] = z_95 * sku_stats["std_quantity"] * np.sqrt(sku_stats["avg_lead_time"])
```

Safety stock **increases** as service level **increases**

### Step 13: Find Largest/Smallest/Average safety stock

_Here, we focused on 95% service level_

#### Largest:

The largest safety stock SKU was A4287F10, requiring about 347 units. There is high demand variability and long lead time (~26 days). Demand changes and restocking takes time, therefore, more inventory is needed. 

#### Smallest:

The smallest was 83AE2893, requiring about 35 units. Because of stable demand and short lead time (~14 days), less inventory necessary.

#### Average:

When we calculated average safety stock across 360 SKUs at 95% service level, we saw that average safety stock was ~102 units and median was ~49.
The average is higher than median because some items need more safety stock than others. 

_It is important to calculate safety stock separately for each SKU_

## Additional Analysis: Non-Parametric Safety Stock

### Goal: 

Normal safety stock formula assumes demand has a normal distribution. In reality, that is not always the case because of customer demand. Therefore, we calculated safety stock using non-parametric method (using actual order quant vs assuming normal distribution). 

- Calculate empirical quantiles

Here, we used mquantiles() from SciPy to calculate 75%, 90%, and 95% quantiles per SKU.

- Calculate non-parametric safety stock

We calculated results for each SKU and added them to the original safety stock table so we could compare.

- Comparing

We saw that some SKUs had similar results but others had large differences. Both methods resulted in average safety stock of ~102 units and both identified similar highly demand items as requiring more safety stock. 
The **non-parametric** shows actual order quantities instead of assuming demand follows normal distribition

<img src="./images/a2sq.png" alt="Alt text description" width="500">

## Findings:

1. Original dataset had 760,460 transactions and many data errors
2. We corrected outliers and negative unit prices
3. We handled missing values and organized data
4. We identified 360 unique FG and MTS SKUs
5. Safety stock was calculated at 3 service levels
6. SKU A4287F10 needed most safety stock (~347 units)
7. SKU 83AE2839 needed least (~35 units)
8. Non-parametric method showed that normal distribution sometimes overestimates/underestimates safety stock

# Overall: 
This project showed how Python can be used to clean data, analyze demand, and help with inventory planning. 
