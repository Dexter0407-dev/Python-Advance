Bro, let's move to **Module 2 – Pandas**. This is one of the most important modules because many assessment questions combine data cleaning, filtering, feature engineering, grouping, aggregation and business analysis.

I've structured this as a GitHub-ready Markdown revision notebook. You can save it as:

`02_Pandas_Complete_Revision.md`

It focuses on syntax, formulas, practical examples, previous mock-paper patterns and complete answers rather than lengthy theory.

# **Advanced Python – Pandas Complete Revision**

## **1. Import Pandas and NumPy**

```
import pandas as pdimport numpy as np
```

- Pandas is used for handling tabular data.
- A DataFrame is a table containing rows and columns.
- A Series is a single column.

```
data = {    'Name': ['Amit', 'Riya', 'Raj'],    'Age': [22, 24, 21],    'Salary': [30000, 40000, 25000]}df = pd.DataFrame(data)print(df)
```

Output:

```
   Name  Age  Salary
0  Amit   22   30000
1  Riya   24   40000
2   Raj   21   25000
```

## **2. Reading and Writing Files**

### **2.1 Read CSV**

```
df = pd.read_csv('data.csv')
```

### **2.2 Read Excel**

```
df = pd.read_excel('data.xlsx')
```

### **2.3 Read a particular Excel sheet**

```
df = pd.read_excel('data.xlsx', sheet_name='Sales')
```

### **2.4 Read selected columns**

```
df = pd.read_excel(    'data.xlsx',    usecols=['Name', 'Age', 'Salary'])
```

### **2.5 Save DataFrame**

```
df.to_csv('output.csv', index=False)df.to_excel('output.xlsx', index=False)
```

**Important:** `index=False` prevents Pandas from saving the DataFrame index as an extra column.

### **Quick syntax**

| Task       | Syntax                                            |
| ---------- | ------------------------------------------------- |
| Read CSV   | `pd.read_csv('file.csv')`                         |
| Read Excel | `pd.read_excel('file.xlsx')`                      |
| Read sheet | `pd.read_excel('file.xlsx', sheet_name='Sheet1')` |
| Save CSV   | `df.to_csv('out.csv', index=False)`               |
| Save Excel | `df.to_excel('out.xlsx', index=False)`            |

## **3. Data Inspection**

This is usually the first step after reading a dataset.

```
print(df.head())print(df.tail())print(df.shape)print(df.columns)print(df.dtypes)print(df.info())print(df.describe())
```

### **Important commands**

| Command         | Purpose               |
| --------------- | --------------------- |
| `df.head()`     | First 5 rows          |
| `df.head(10)`   | First 10 rows         |
| `df.tail()`     | Last 5 rows           |
| `df.shape`      | Rows and columns      |
| `df.columns`    | Column names          |
| `df.dtypes`     | Data types            |
| `df.info()`     | Dataset information   |
| `df.describe()` | Statistical summary   |
| `df.size`       | Total number of cells |
| `df.ndim`       | Number of dimensions  |
| `df.index`      | Row index             |

### **Count unique values**

```
df['Category'].unique()
```

Returns unique values.

```
df['Category'].nunique()
```

Returns the number of unique values.

```
df['Category'].value_counts()
```

Returns the frequency of each category.

Example:

```
print(df['Payment_Mode'].value_counts())
```

Possible output:

```
UPI       50
Card      30
Cash      20
```

## **4. Selecting Columns and Rows**

### **4.1 Select one column**

```
df['Name']
```

### **4.2 Select multiple columns**

```
df[['Name', 'Age', 'Salary']]
```

Remember:

- One column → single square brackets.
- Multiple columns → double square brackets.

### **4.3 Select rows using iloc**

`iloc` uses integer positions.

```
df.iloc[0]
```

First row.

```
df.iloc[0:5]
```

First five rows.

```
df.iloc[0:5, 0:3]
```

First five rows and first three columns.

```
df.iloc[:, 0]
```

All rows of the first column.

```
df.iloc[:, 1:3]
```

All rows and columns at positions 1 and 2.

### **4.4 Select rows using loc**

`loc` uses labels and conditions.

```
df.loc[0]
```

```
df.loc[0:5, ['Name', 'Salary']]
```

```
df.loc[df['Age'] > 22]
```

### **Difference between loc and iloc**

| loc                         | iloc                   |
| --------------------------- | ---------------------- |
| Label-based                 | Position-based         |
| Uses column names           | Uses column positions  |
| `df.loc[0, 'Name']`         | `df.iloc[0, 0]`        |
| Can filter using conditions | Uses integer positions |

## **5. Handling Missing Values**

Very important for data cleaning questions.

Consider:

```
df.isnull().sum()
```

This gives the number of missing values in each column.

### **5.1 Find missing values**

```
df.isnull()
```

```
df.isnull().sum()
```

```
df['Age'].isnull().sum()
```

### **5.2 Remove missing values**

Remove rows containing at least one missing value:

```
df = df.dropna()
```

Remove rows only when a particular column is missing:

```
df = df.dropna(subset=['Age'])
```

### **5.3 Fill missing values with zero**

```
df['Sales'] = df['Sales'].fillna(0)
```

### **5.4 Fill missing values with mean**

```
df['Salary'] = df['Salary'].fillna(    df['Salary'].mean())
```

### **5.5 Fill missing values with median**

```
df['Age'] = df['Age'].fillna(    df['Age'].median())
```

### **5.6 Fill missing values with mode**

```
df['City'] = df['City'].fillna(    df['City'].mode()[0])
```

### **Mean vs Median vs Mode**

| Method | Best used for                              |
| ------ | ------------------------------------------ |
| Mean   | Numerical data without strong outliers     |
| Median | Numerical data containing outliers or skew |
| Mode   | Categorical data                           |

**Assessment pattern:**

Question: Fill missing satisfaction scores using the median.

```
df['satisfaction_score'] = df['satisfaction_score'].fillna(    df['satisfaction_score'].median())
```

## **6. Filtering Data**

This is one of the most frequently used Pandas operations.

Consider:

```
df = pd.DataFrame({    'Name': ['Amit', 'Riya', 'Raj', 'Neha', 'Karan'],    'Age': [22, 25, 21, 30, 27],    'Salary': [30000, 50000, 25000, 60000, 45000],    'City': ['Pune', 'Mumbai', 'Pune', 'Bangalore', 'Mumbai']})
```

### **6.1 Greater than**

```
df[df['Salary'] > 40000]
```

### **6.2 Less than**

```
df[df['Age'] < 25]
```

### **6.3 Equal to**

```
df[df['City'] == 'Pune']
```

### **6.4 Not equal to**

```
df[df['City'] != 'Pune']
```

### **6.5 Multiple conditions using AND**

```
df[    (df['Age'] > 22) &    (df['Salary'] > 40000)]
```

Both conditions must be true.

### **6.6 Multiple conditions using OR**

```
df[    (df['City'] == 'Pune') |    (df['City'] == 'Mumbai')]
```

At least one condition must be true.

### **6.7 NOT condition**

```
df[~(df['City'] == 'Pune')]
```

### **6.8 Using isin()**

Useful when checking multiple possible values.

```
df[df['City'].isin(['Pune', 'Mumbai'])]
```

### **6.9 Using between()**

```
df[df['Age'].between(20, 25)]
```

Includes both endpoints by default.

### **6.10 Check non-null values**

```
df[df['Salary'].notnull()]
```

### **Important operators**

\| Operator | Meaning |\
\|---|---|\
\| `&` | AND |\
\| `|` | OR |\
\| `~` | NOT |\
\| `==` | Equal |\
\| `!=` | Not equal |\
\| `>` | Greater than |\
\| `<` | Less than |\
\| `.isin()` | Match multiple values |\
\| `.between()` | Within a range |

**Common mistake:** Always put each condition inside parentheses when using `&` and `|`.

## **7. Sorting Data**

### **7.1 Sort ascending**

```
df.sort_values('Salary')
```

Smallest to largest.

### **7.2 Sort descending**

```
df.sort_values('Salary', ascending=False)
```

Largest to smallest.

### **7.3 Sort using multiple columns**

```
df.sort_values(    ['City', 'Salary'],    ascending=[True, False])
```

First sorts by City ascending, then Salary descending.

### **7.4 Get top 5 records**

```
df.sort_values(    'Salary',    ascending=False).head(5)
```

### **7.5 Get the highest value**

```
df['Salary'].max()
```

### **7.6 Get the row with the highest value**

```
df.loc[df['Salary'].idxmax()]
```

Similarly:

```
df.loc[df['Salary'].idxmin()]
```

## **8. Feature Engineering – Creating New Columns**

This is very important in business analytics questions.

### **8.1 Create a column using arithmetic**

Suppose the dataset has Quantity and Unit Price.

Formula:

\\[ Revenue = Quantity \times UnitPrice \\]

```
df['Revenue'] = df['Quantity'] * df['Unit_Price']
```

### **8.2 Calculate discounted sales**

Formula:

\\[ NetSales = Revenue \times (1 - Discount) \\]

If discount is stored as a decimal:

```
df['Net_Sales'] = (    df['Quantity'] *    df['Unit_Price'] *    (1 - df['Discount']))
```

If discount is stored as a percentage such as 10 instead of 0.10:

```
df['Net_Sales'] = (    df['Quantity'] *    df['Unit_Price'] *    (1 - df['Discount'] / 100))
```

**Important:** Always check how the discount column is stored.

### **8.3 Create columns using np.where()**

Syntax:

```
np.where(condition, value_if_true, value_if_false)
```

Example:

```
df['Delivery_Status'] = np.where(    df['Delivery_Days'] <= 3,    'Fast',    'Delayed')
```

### **8.4 Create multiple categories using np.select()**

Suppose we want to classify credit scores:

- Below 600 → High Risk
- 600 to below 750 → Medium Risk
- 750 and above → Low Risk

```
conditions = [    df['Credit_Score'] < 600,    df['Credit_Score'] < 750]choices = [    'High Risk',    'Medium Risk']df['Risk_Category'] = np.select(    conditions,    choices,    default='Low Risk')
```

### **8.5 Create a column using apply()**

```
df['Bonus'] = df['Salary'].apply(    lambda x: x * 0.10)
```

For simple calculations, direct vectorised operations are usually easier and faster.

## **9. GroupBy and Aggregation**

High priority

This is among the most important Pandas concepts for your assessment.

Suppose:

```
df = pd.DataFrame({    'Region': ['East', 'West', 'East', 'West', 'East'],    'Sales': [100, 200, 150, 300, 250],    'Quantity': [2, 3, 4, 5, 6]})
```

### **9.1 Basic GroupBy**

```
result = df.groupby('Region')['Sales'].sum()print(result)
```

Output:

```
Region
East    500
West    500
```

### **9.2 Multiple aggregations**

```
result = df.groupby('Region')['Sales'].agg(    ['sum', 'mean', 'max', 'min', 'count'])print(result)
```

### **9.3 Named aggregation**

This is particularly useful in assessments because you can give meaningful output column names.

```
result = df.groupby('Region').agg(    Total_Sales=('Sales', 'sum'),    Average_Sales=('Sales', 'mean'),    Maximum_Sales=('Sales', 'max'),    Minimum_Sales=('Sales', 'min'),    Total_Records=('Sales', 'count')).reset_index()print(result)
```

### **9.4 GroupBy using multiple columns**

```
result = df.groupby(    ['Region', 'Product_Category'])['Sales'].sum()
```

### **9.5 Sort grouped results**

```
result = df.groupby('Region').agg(    Total_Sales=('Sales', 'sum')).reset_index()result = result.sort_values(    'Total_Sales',    ascending=False)
```

### **Important aggregation functions**

| Function  | Meaning                   |
| --------- | ------------------------- |
| `sum`     | Total                     |
| `mean`    | Average                   |
| `median`  | Middle value              |
| `min`     | Minimum                   |
| `max`     | Maximum                   |
| `count`   | Number of non-null values |
| `size`    | Number of rows            |
| `nunique` | Number of unique values   |
| `std`     | Standard deviation        |
| `var`     | Variance                  |

### **Difference between count and size**

```
df.groupby('Region')['Sales'].count()
```

Counts non-null Sales values.

```
df.groupby('Region').size()
```

Counts all rows in each group.

### **9.6 Find the group with the highest sales**

```
result = df.groupby('Region')['Sales'].sum()print(result.idxmax())print(result.max())
```

- `idxmax()` returns the group label with the maximum result.
- `max()` returns the maximum result itself.

## **10. Duplicate Records**

### **10.1 Find duplicate records**

```
df.duplicated()
```

### **10.2 Count duplicates**

```
df.duplicated().sum()
```

### **10.3 Find duplicates based on one column**

```
df.duplicated(subset=['Customer_ID'])
```

### **10.4 Find duplicates based on multiple columns**

```
df.duplicated(    subset=['Customer_ID', 'Transaction_Date'])
```

### **10.5 Display duplicate records**

```
duplicates = df[    df.duplicated(        subset=['Customer_ID', 'Transaction_Date'],        keep=False    )]print(duplicates)
```

`keep=False` marks every occurrence in a duplicated group.

### **10.6 Remove duplicates**

```
df = df.drop_duplicates()
```

Based on selected columns:

```
df = df.drop_duplicates(    subset=['Customer_ID', 'Transaction_Date'],    keep='first')
```

| Parameter      | Meaning                            |
| -------------- | ---------------------------------- |
| `keep='first'` | Keep first occurrence              |
| `keep='last'`  | Keep last occurrence               |
| `keep=False`   | Remove every duplicated occurrence |

## **11. Date and Time Operations**

Very useful in banking, e-commerce and hospital analytics.

### **11.1 Convert column into datetime**

```
df['Date'] = pd.to_datetime(df['Date'])
```

### **11.2 Extract year**

```
df['Year'] = df['Date'].dt.year
```

### **11.3 Extract month**

```
df['Month'] = df['Date'].dt.month
```

### **11.4 Extract month name**

```
df['Month_Name'] = df['Date'].dt.month_name()
```

### **11.5 Extract quarter**

```
df['Quarter'] = df['Date'].dt.quarter
```

### **11.6 Extract day**

```
df['Day'] = df['Date'].dt.day
```

### **11.7 Create Year-Month**

```
df['Year_Month'] = df['Date'].dt.to_period('M').astype(str)
```

Example output:

```
2026-01
2026-02
2026-03
```

### **11.8 Filter records based on date**

```
df[df['Date'] > '2025-01-01']
```

### **11.9 Calculate date difference**

```
df['Stay_Days'] = (    df['Discharge_Date'] -    df['Admission_Date']).dt.days
```

### **11.10 Monthly aggregation**

```
df['Admission_Date'] = pd.to_datetime(    df['Admission_Date'])df['Month'] = df['Admission_Date'].dt.to_period('M')result = df.groupby('Month').size()print(result)
```

## **12. Percentage Calculations in Pandas**

Frequently used in fraud analysis, readmission analysis and return analysis.

### **12.1 Calculate percentage**

Formula:

\\[ Percentage = \frac{Part}{Total} \times 100 \\]

Example: 20 returned orders out of 100.

\\[ \frac{20}{100}\times100 = 20\\% \\]

### **12.2 Calculate return percentage**

```
df['Returned_Flag'] = np.where(    df['Returned'] == 'Yes',    1,    0)return_percentage = (    df.groupby('Product_Category')['Returned_Flag'].mean() * 100)print(return_percentage)
```

Why does this work?

- Yes becomes 1.
- No becomes 0.
- Mean calculates the proportion of 1s.
- Multiply by 100 to get percentage.

### **12.3 Fraud percentage by risk category**

```
df['Fraud_Flag'] = np.where(    df['Fraud'] == 'Yes',    1,    0)result = df.groupby('Risk_Category').agg(    Total_Transactions=('Fraud_Flag', 'count'),    Fraud_Percentage=('Fraud_Flag', 'mean')).reset_index()result['Fraud_Percentage'] = (    result['Fraud_Percentage'] * 100)
```

### **12.4 Readmission percentage by department**

```
df['Readmission_Flag'] = np.where(    df['Readmission'] == 'Yes',    1,    0)result = df.groupby('Department').agg(    Total_Patients=('Patient_ID', 'count'),    Readmission_Percentage=('Readmission_Flag', 'mean')).reset_index()result['Readmission_Percentage'] *= 100
```

## **13. Splitting a DataFrame**

### **13.1 Split rows into two parts**

```
first_half = df.iloc[:len(df)//2]second_half = df.iloc[len(df)//2:]
```

### **13.2 Split by condition**

```
high_sales = df[df['Sales'] > 1000]low_sales = df[df['Sales'] <= 1000]
```

### **13.3 Split columns**

```
df1 = df[['Name', 'Age']]df2 = df[['Salary', 'Department']]
```

### **13.4 Split by categories**

```
east_data = df[df['Region'] == 'East']west_data = df[df['Region'] == 'West']
```

### **13.5 Split using groupby**

```
groups = df.groupby('Region')east = groups.get_group('East')
```

### **13.6 Train-test split**

Used when dividing data for machine learning.

```
from sklearn.model_selection import train_test_splittrain, test = train_test_split(    df,    test_size=0.20,    random_state=42)
```

This divides the dataset into 80% training and 20% testing data.

## **14. Concatenation**

Concatenation combines DataFrames along rows or columns.

### **14.1 Row-wise concatenation**

```
df1 = pd.DataFrame({    'Name': ['Amit', 'Riya'],    'Age': [22, 24]})df2 = pd.DataFrame({    'Name': ['Raj', 'Neha'],    'Age': [21, 25]})result = pd.concat(    [df1, df2],    axis=0,    ignore_index=True)print(result)
```

Output:

```
   Name  Age
0  Amit   22
1  Riya   24
2   Raj   21
3  Neha   25
```

### **14.2 Column-wise concatenation**

```
result = pd.concat(    [df1, df2],    axis=1)
```

### **14.3 Concatenate with common columns only**

```
result = pd.concat(    [df1, df2],    join='inner',    ignore_index=True)
```

### **Important parameters**

| Parameter           | Meaning                    |
| ------------------- | -------------------------- |
| `axis=0`            | Stack rows                 |
| `axis=1`            | Place columns side by side |
| `ignore_index=True` | Create a fresh index       |
| `join='outer'`      | Keep all columns           |
| `join='inner'`      | Keep common columns        |

## **15. Merge DataFrames**

Merge combines datasets using common keys.

Consider:

```
customers = pd.DataFrame({    'Customer_ID': [1, 2, 3],    'Name': ['Amit', 'Riya', 'Raj']})orders = pd.DataFrame({    'Customer_ID': [1, 2, 4],    'Amount': [1000, 2000, 3000]})
```

### **15.1 Inner join**

Only matching records.

```
result = pd.merge(    customers,    orders,    on='Customer_ID',    how='inner')
```

### **15.2 Left join**

All records from the left DataFrame.

```
result = pd.merge(    customers,    orders,    on='Customer_ID',    how='left')
```

### **15.3 Right join**

All records from the right DataFrame.

```
result = pd.merge(    customers,    orders,    on='Customer_ID',    how='right')
```

### **15.4 Outer join**

All records from both DataFrames.

```
result = pd.merge(    customers,    orders,    on='Customer_ID',    how='outer')
```

### **15.5 Merge using different column names**

```
result = pd.merge(    df1,    df2,    left_on='Customer_ID',    right_on='ID',    how='inner')
```

### **Merge types – remember this**

| Type  | Result                         |
| ----- | ------------------------------ |
| Inner | Only matching rows             |
| Left  | All left rows + matching right |
| Right | All right rows + matching left |
| Outer | All rows from both             |

### **Difference: concat vs merge vs join**

| Operation     | Main purpose                     |
| ------------- | -------------------------------- |
| `pd.concat()` | Combine along rows or columns    |
| `pd.merge()`  | Combine using common key columns |
| `df.join()`   | Commonly combine using index     |

Example of join:

```
result = df1.join(df2, how='left')
```

## **16. Renaming Columns and Modifying DataFrames**

### **16.1 Rename one column**

```
df = df.rename(    columns={'Old_Name': 'New_Name'})
```

### **16.2 Rename multiple columns**

```
df = df.rename(    columns={        'Cust_ID': 'Customer_ID',        'Amt': 'Amount'    })
```

### **16.3 Rename all columns**

```
df.columns = [    'ID',    'Name',    'Age',    'Salary']
```

The number of new names must match the number of columns.

### **16.4 Convert column names to lowercase**

```
df.columns = df.columns.str.lower()
```

### **16.5 Convert column names to uppercase**

```
df.columns = df.columns.str.upper()
```

### **16.6 Remove spaces from column names**

```
df.columns = df.columns.str.strip()
```

Replace spaces with underscores:

```
df.columns = df.columns.str.replace(' ', '_')
```

### **16.7 Drop a column**

```
df = df.drop(columns=['Age'])
```

Drop multiple columns:

```
df = df.drop(    columns=['Age', 'Salary'])
```

### **16.8 Drop rows**

```
df = df.drop(index=[0, 1])
```

### **16.9 Rearrange columns**

```
df = df[    ['Customer_ID', 'Name', 'Salary', 'Age']]
```

### **16.10 Change data type**

```
df['Age'] = df['Age'].astype(int)df['Salary'] = df['Salary'].astype(float)df['Name'] = df['Name'].astype(str)
```

## **17. Other Important Pandas Operations**

### **17.1 Replace values**

```
df['Status'] = df['Status'].replace({    'Y': 'Yes',    'N': 'No'})
```

### **17.2 Apply a function**

```
df['Bonus'] = df['Salary'].apply(    lambda x: x * 0.10)
```

### **17.3 String operations**

```
df['Name'] = df['Name'].str.upper()df['Name'] = df['Name'].str.lower()df['Name'] = df['Name'].str.strip()df['Name'] = df['Name'].str.title()
```

### **17.4 Reset index**

```
df = df.reset_index(drop=True)
```

### **17.5 Set a column as index**

```
df = df.set_index('Customer_ID')
```

### **17.6 Crosstab**

Used to calculate frequency between two categorical columns.

```
result = pd.crosstab(    df['Region'],    df['Payment_Mode'])
```

### **17.7 Pivot table**

```
result = df.pivot_table(    index='Region',    values='Sales',    aggfunc='sum')
```

### **17.8 Correlation**

```
df[['Age', 'Salary', 'Sales']].corr()
```

### **17.9 Find the row with highest value**

```
df.loc[df['Sales'].idxmax()]
```

# **18. Previous Mock Paper Question Patterns and Answers**

These are based on the three mock assessments we prepared earlier.

## **Paper 1 – E-commerce Sales and Customer Analytics**

### **Question 1: Calculate net sales**

**Question:** Create a new column `Net_Sales` using Quantity, Unit Price and Discount Percentage.

Formula:

\\[ NetSales = Quantity \times UnitPrice \times (1-Discount) \\]

Assuming discount is stored as a decimal:

```
df['Net_Sales'] = (    df['Quantity'] *    df['Unit_Price'] *    (1 - df['Discount_Pct']))print(df[['Quantity', 'Unit_Price', 'Discount_Pct', 'Net_Sales']].head())
```

### **Question 2: Filter premium customers**

**Question:** Display Premium customers with quantity greater than or equal to 5 and discount greater than 10%. Sort by quantity in descending order and display the top 5.

```
result = df[    (df['Customer_Segment'] == 'Premium') &    (df['Quantity'] >= 5) &    (df['Discount_Pct'] > 0.10)]result = result.sort_values(    'Quantity',    ascending=False)print(result.head(5))
```

### **Question 3: Group sales by region**

**Question:** Calculate order count, total quantity and average unit price for each region.

```
result = df.groupby('Region').agg(    Order_Count=('Order_ID', 'count'),    Total_Quantity=('Quantity', 'sum'),    Average_Unit_Price=('Unit_Price', 'mean')).reset_index()print(result)
```

### **Question 4: Calculate delivery status**

**Question:** Create a new column where delivery within 3 days is Fast and above 3 days is Delayed.

```
df['Delivery_Status'] = np.where(    df['Delivery_Days'] <= 3,    'Fast',    'Delayed')
```

### **Question 5: Product category performance**

**Question:** Calculate total orders, total quantity, net sales, average rating and return percentage for each product category. Sort by net sales.

```
df['Net_Sales'] = (    df['Quantity'] *    df['Unit_Price'] *    (1 - df['Discount_Pct']))df['Return_Flag'] = np.where(    df['Returned'] == 'Yes',    1,    0)result = df.groupby('Product_Category').agg(    Total_Orders=('Order_ID', 'count'),    Total_Quantity=('Quantity', 'sum'),    Total_Net_Sales=('Net_Sales', 'sum'),    Average_Rating=('Customer_Rating', 'mean'),    Return_Percentage=('Return_Flag', 'mean')).reset_index()result['Return_Percentage'] *= 100result = result.sort_values(    'Total_Net_Sales',    ascending=False)print(result)
```

Find the category with the highest returns:

```
highest_return = result.loc[    result['Return_Percentage'].idxmax()]print(highest_return)
```

## **Paper 2 – Banking Transactions and Customer Risk Analytics**

### **Question 1: Filter debit transactions**

**Question:** Display transactions where transaction type is Debit, amount is greater than 10,000 and payment channel is UPI or Net Banking.

```
result = df[    (df['Transaction_Type'] == 'Debit') &    (df['Amount'] > 10000) &    (df['Payment_Channel'].isin(['UPI', 'Net Banking']))]print(result)
```

### **Question 2: Find duplicate transactions**

**Question:** Identify duplicate records based on Customer ID and Transaction Date. Display duplicates and remove them, keeping the first occurrence.

```
duplicates = df[    df.duplicated(        subset=['Customer_ID', 'Transaction_Date'],        keep=False    )]print("Duplicate Records:")print(duplicates)print("Duplicate Count:")print(df.duplicated(    subset=['Customer_ID', 'Transaction_Date']).sum())df = df.drop_duplicates(    subset=['Customer_ID', 'Transaction_Date'],    keep='first')
```

### **Question 3: Group transactions by account type**

**Question:** Calculate transaction count, total amount, average amount and maximum amount for each account type. Sort by total amount.

```
result = df.groupby('Account_Type').agg(    Transaction_Count=('Transaction_ID', 'count'),    Total_Amount=('Amount', 'sum'),    Average_Amount=('Amount', 'mean'),    Maximum_Amount=('Amount', 'max')).reset_index()result = result.sort_values(    'Total_Amount',    ascending=False)print(result)
```

### **Question 4: Create risk categories**

**Question:** Fill missing credit scores using median and classify customers into High, Medium and Low risk.

```
df['Credit_Score'] = df['Credit_Score'].fillna(    df['Credit_Score'].median())conditions = [    df['Credit_Score'] < 600,    df['Credit_Score'] < 750]choices = ['High', 'Medium']df['Risk_Category'] = np.select(    conditions,    choices,    default='Low')print(df[['Credit_Score', 'Risk_Category']].head())
```

### **Question 5: Calculate fraud percentage by risk category**

```
df['Fraud_Flag'] = np.where(    df['Fraud'] == 'Yes',    1,    0)result = df.groupby('Risk_Category').agg(    Unique_Customers=('Customer_ID', 'nunique'),    Average_Credit_Score=('Credit_Score', 'mean'),    Total_Amount=('Amount', 'sum'),    Fraud_Percentage=('Fraud_Flag', 'mean')).reset_index()result['Fraud_Percentage'] *= 100result = result.sort_values(    'Fraud_Percentage',    ascending=False)print(result)
```

**Important:** If your actual dataset uses `Fraud_Flag` as the original Yes/No column, create the numeric indicator under another name such as `Fraud_Indicator` to avoid overwriting it.

## **Paper 3 – Healthcare Operations and Hospital Analytics**

### **Question 1: Convert admission date and calculate monthly admissions**

**Question:** Convert admission date into datetime and calculate the number of admissions per month.

```
df['Admission_Date'] = pd.to_datetime(    df['Admission_Date'])df['Admission_Month'] = (    df['Admission_Date'].dt.to_period('M').astype(str))result = df.groupby('Admission_Month').size()print(result)
```

### **Question 2: Filter Cardiology patients**

**Question:** Display patients in Cardiology who are above 50 years old, have stayed more than 5 days and were not readmitted. Sort by treatment cost descending.

```
result = df[    (df['Department'] == 'Cardiology') &    (df['Age'] > 50) &    (df['Stay_Days'] > 5) &    (df['Readmission'] == 'No')]result = result.sort_values(    'Treatment_Cost',    ascending=False)print(result)
```

### **Question 3: Group by department**

**Question:** Calculate total patients, average age, total treatment cost, average stay and readmission percentage for each department.

```
df['Readmission_Flag'] = np.where(    df['Readmission'] == 'Yes',    1,    0)result = df.groupby('Department').agg(    Total_Patients=('Patient_ID', 'count'),    Average_Age=('Age', 'mean'),    Total_Treatment_Cost=('Treatment_Cost', 'sum'),    Average_Stay=('Stay_Days', 'mean'),    Readmission_Percentage=('Readmission_Flag', 'mean')).reset_index()result['Readmission_Percentage'] *= 100print(result)
```

### **Question 4: Create patient categories**

**Question:** Categorise patients as Senior (60 and above), Adult (18–59) and Minor (below 18).

```
conditions = [    df['Age'] >= 60,    df['Age'] >= 18]choices = ['Senior', 'Adult']df['Patient_Category'] = np.select(    conditions,    choices,    default='Minor')print(df[['Age', 'Patient_Category']].head())
```

### **Question 5: Find the department with highest readmission**

```
result = df.groupby('Department').agg(    Readmission_Percentage=('Readmission_Flag', 'mean')).reset_index()result['Readmission_Percentage'] *= 100highest = result.loc[    result['Readmission_Percentage'].idxmax()]print(highest)
```

# **19. Pandas Charting Patterns**

These patterns connect Pandas with Matplotlib.

### **19.1 Bar chart using GroupBy**

```
import matplotlib.pyplot as pltresult = df.groupby('Category')['Sales'].sum()result.plot(kind='bar')plt.title('Sales by Category')plt.xlabel('Category')plt.ylabel('Total Sales')plt.show()
```

### **19.2 Bar chart using a summary DataFrame**

```
result = df.groupby('Department')['Treatment_Cost'].sum().reset_index()plt.bar(    result['Department'],    result['Treatment_Cost'])plt.title('Treatment Cost by Department')plt.xlabel('Department')plt.ylabel('Total Cost')plt.xticks(rotation=45)plt.tight_layout()plt.show()
```

### **19.3 Pie chart for payment distribution**

```
counts = df['Payment_Channel'].value_counts()plt.pie(    counts,    labels=counts.index,    autopct='%1.1f%%')plt.title('Payment Channel Distribution')plt.show()
```

### **19.4 Histogram for age distribution**

```
plt.hist(    df['Age'],    bins=10)plt.title('Age Distribution')plt.xlabel('Age')plt.ylabel('Frequency')plt.show()
```

# **20. Important Pandas Formulas**

| Calculation            | Formula                                           |
| ---------------------- | ------------------------------------------------- |
| Revenue                | `Quantity * Unit_Price`                           |
| Net Sales              | `Revenue * (1 - Discount)`                        |
| Profit                 | `Revenue - Cost`                                  |
| Discount Amount        | `Price * Discount`                                |
| Return Percentage      | `(Returned Count / Total Orders) * 100`           |
| Fraud Percentage       | `(Fraud Count / Total Transactions) * 100`        |
| Readmission Percentage | `(Readmitted Patients / Total Patients) * 100`    |
| Average Sales          | `df.groupby('Category')['Sales'].mean()`          |
| Total Sales            | `df.groupby('Category')['Sales'].sum()`           |
| Unique Customers       | `df.groupby('Category')['Customer_ID'].nunique()` |

# **21. Quick Pandas Syntax Cheat Sheet**

| Task                     | Syntax                                            |
| ------------------------ | ------------------------------------------------- |
| Read Excel               | `pd.read_excel('data.xlsx')`                      |
| Read CSV                 | `pd.read_csv('data.csv')`                         |
| First 5 rows             | `df.head()`                                       |
| Dataset shape            | `df.shape`                                        |
| Column names             | `df.columns`                                      |
| Missing values           | `df.isnull().sum()`                               |
| Fill missing with median | `df['A'].fillna(df['A'].median())`                |
| Remove null rows         | `df.dropna()`                                     |
| Remove duplicates        | `df.drop_duplicates()`                            |
| Filter rows              | `df[df['A'] > 10]`                                |
| Multiple filters         | `df[(df['A'] > 10) & (df['B'] == 'Yes')]`         |
| Match multiple values    | `df[df['A'].isin(['X','Y'])]`                     |
| Sort descending          | `df.sort_values('A', ascending=False)`            |
| Create new column        | `df['New'] = df['A'] * df['B']`                   |
| Conditional column       | `np.where(condition, 'Yes', 'No')`                |
| Multiple categories      | `np.select(conditions, choices, default='Other')` |
| GroupBy sum              | `df.groupby('A')['B'].sum()`                      |
| GroupBy aggregation      | `df.groupby('A').agg(...)`                        |
| Count unique values      | `df['A'].nunique()`                               |
| Find duplicates          | `df.duplicated().sum()`                           |
| Remove duplicates by key | `df.drop_duplicates(subset=['A'])`                |
| Convert date             | `pd.to_datetime(df['Date'])`                      |
| Extract year             | `df['Date'].dt.year`                              |
| Extract month            | `df['Date'].dt.month`                             |
| Concatenate              | `pd.concat([df1, df2])`                           |
| Merge                    | `pd.merge(df1, df2, on='ID', how='left')`         |
| Rename column            | `df.rename(columns={'A':'B'})`                    |
| Drop column              | `df.drop(columns=['A'])`                          |
| Reset index              | `df.reset_index(drop=True)`                       |
| Highest value row        | `df.loc[df['A'].idxmax()]`                        |
| Save Excel               | `df.to_excel('output.xlsx', index=False)`         |

# **22. Common Pandas Mistakes**

\| Mistake | Correct approach |\
\|---|---|\
\| `df['A', 'B']` | `df[['A', 'B']]` |\
\| Using `and` in a DataFrame filter | Use `&` |\
\| Using `or` in a DataFrame filter | Use `|` |\
\| Forgetting parentheses in multiple filters | `(condition1) & (condition2)` |\
\| Using `.mean()` for categories | Use `.mode()` for filling categorical nulls |\
\| Using `.count()` to count every row | Use `.size()` when nulls should also count |\
\| Accessing `.dt.year` before date conversion | Use `pd.to_datetime()` first |\
\| Forgetting to reset GroupBy index | Use `.reset_index()` if a normal column is required |\
\| Using `on='ID'` when keys have different names | Use `left_on` and `right_on` |\
\| Using `axis=1` for row-wise concatenation | Use `axis=0` |

# **23. Final Pandas Practice Questions**

Try these without referring to the answers.

1. Read an Excel file and display the first 10 records.
2. Display the shape, columns, data types and missing values.
3. Fill missing numerical values using median.
4. Fill missing categorical values using mode.
5. Find and remove duplicate records using Customer ID and Date.
6. Filter Premium customers with sales greater than 5,000.
7. Filter transactions where type is Debit and amount is above 10,000.
8. Sort sales in descending order and display the top 5.
9. Create a new Revenue column using Quantity × Price.
10. Create a category column using `np.where()`.
11. Create three risk categories using `np.select()`.
12. Group sales by Region and calculate sum, mean and count.
13. Find the region with the highest total sales.
14. Convert a date column into datetime and extract month and year.
15. Calculate return percentage for each product category.
16. Split a DataFrame into two equal parts.
17. Concatenate two DataFrames row-wise.
18. Merge customer and order DataFrames using Customer ID.
19. Rename multiple columns and drop unwanted columns.
20. Create a pivot table showing total sales by region.

# **24. Final Revision Priority**

## **Pandas – What to practise first**

Recommended priority for your assessment

## **01**

**Filtering and multiple conditions**

AND, OR, isin(), between()

## **02**

**Missing values and duplicates**

fillna(), dropna(), duplicated()

## **03**

**GroupBy and aggregation**

sum, mean, count, nunique, reset_index

## **04**

**Feature engineering**

Calculated columns, np.where(), np.select()

## **05**

**Sorting and top records**

sort_values(), head(), idxmax()

## **06**

**Date operations**

to_datetime(), dt.year, dt.month

## **07**

**Merge and concatenation**

concat(), merge(), join()

## **08**

**Rename and modify DataFrames**

rename(), drop(), astype(), reset_index()

**One important exam tip:** Most Pandas business questions can be solved using this sequence:

```
# 1. Read datadf = pd.read_excel('data.xlsx')# 2. Inspect dataprint(df.head())print(df.isnull().sum())# 3. Clean datadf = df.drop_duplicates()# 4. Handle missing valuesdf['Sales'] = df['Sales'].fillna(df['Sales'].median())# 5. Filter recordsdf = df[df['Sales'] > 0]# 6. Create calculated columnsdf['Revenue'] = df['Quantity'] * df['Price']# 7. Group and aggregateresult = df.groupby('Category').agg(    Total_Revenue=('Revenue', 'sum'),    Average_Revenue=('Revenue', 'mean')).reset_index()# 8. Sort resultsresult = result.sort_values(    'Total_Revenue',    ascending=False)# 9. Display resultprint(result)
```

**Remember:** You don't need to memorise every single Pandas function. Get comfortable with filtering, `groupby()`, `agg()`, `fillna()`, `sort_values()` and `merge()`. These are the building blocks for most of your assessment's data-analysis questions.
