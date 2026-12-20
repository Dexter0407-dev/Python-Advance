Absolutely bro. We'll create this as a **GitHub-ready Markdown revision notebook**, one topic at a time. I'll keep it focused on:

1. Important formulas and calculations.
2. Syntax with simple explanations.
3. Common code patterns.
4. Previous mock-paper question patterns.
5. Complete answers with expected outputs.
6. Common mistakes and last-minute revision points.

Below is **Module 1 – NumPy**, formatted so you can directly copy it into a GitHub `.md` file.

Module 1 of 5 · NumPy

# **Advanced Python – NumPy Complete Revision**

## **1. Import NumPy**

```
import numpy as np
```

NumPy is used for numerical calculations, arrays, mathematical operations and data analysis.

## **2. Creating NumPy Arrays**

### **2.1 Create a 1D array**

```
arr = np.array([10, 20, 30, 40, 50])print(arr)
```

Output:

```
[10 20 30 40 50]
```

### **2.2 Create a 2D array**

```
arr = np.array([    [10, 20, 30],    [40, 50, 60],    [70, 80, 90]])print(arr)
```

Output:

```
[[10 20 30]
 [40 50 60]
 [70 80 90]]
```

### **2.3 Other array creation methods**

| Method                | Purpose                 | Example                          |
| --------------------- | ----------------------- | -------------------------------- |
| `np.array()`          | Create array            | `np.array([1,2,3])`              |
| `np.arange()`         | Generate sequence       | `np.arange(1,11)`                |
| `np.zeros()`          | Array filled with 0     | `np.zeros((3,3))`                |
| `np.ones()`           | Array filled with 1     | `np.ones((2,3))`                 |
| `np.full()`           | Fill with a fixed value | `np.full((2,2), 5)`              |
| `np.eye()`            | Identity matrix         | `np.eye(3)`                      |
| `np.random.randint()` | Random integers         | `np.random.randint(1,100,(3,3))` |

Example:

```
arr = np.arange(1, 11)print(arr)
```

Output:

```
[1 2 3 4 5 6 7 8 9 10]
```

**Important:** The ending value in `np.arange(start, stop)` is excluded.

## **3. Array Properties**

These are frequently used in assessment questions.

```
arr = np.array([    [10, 20, 30],    [40, 50, 60]])print(arr.shape)print(arr.ndim)print(arr.size)print(arr.dtype)
```

Output:

```
(2, 3)
2
6
int64
```

| Property | Meaning                    |
| -------- | -------------------------- |
| `.shape` | Number of rows and columns |
| `.ndim`  | Number of dimensions       |
| `.size`  | Total number of elements   |
| `.dtype` | Data type of elements      |

### **Important formula**

For a 2D array:

\\[ \text{Total elements} = \text{Rows} \times \text{Columns} \\]

Example: Shape `(4, 5)` means 4 rows, 5 columns and 20 elements.

## **4. Reshape and Flatten**

### **Reshape**

Changes the structure of an array without changing its total number of elements.

```
arr = np.arange(1, 13)new_arr = arr.reshape(3, 4)print(new_arr)
```

Output:

```
[[ 1  2  3  4]
 [ 5  6  7  8]
 [ 9 10 11 12]]
```

**Important rule:** The total number of elements must remain the same.

For example:

- 12 elements → `reshape(3,4)` valid.
- 12 elements → `reshape(2,5)` invalid.

### **Flatten**

Converts a multidimensional array into a 1D array.

```
arr = np.array([[1, 2], [3, 4]])flat = arr.flatten()print(flat)
```

Output:

```
[1 2 3 4]
```

## **5. NumPy Indexing and Slicing**

This is one of the most important assessment topics.

Consider:

```
arr = np.array([    [10, 20, 30, 40],    [50, 60, 70, 80],    [90, 100, 110, 120],    [130, 140, 150, 160]])
```

### **5.1 Access individual elements**

```
print(arr[0, 0])print(arr[1, 2])print(arr[3, 3])
```

Output:

```
10
70
160
```

Syntax:

```
arr[row_index, column_index]
```

Remember: Indexing starts from 0.

### **5.2 Select rows**

```
arr[0]       # First rowarr[1]       # Second rowarr[-1]      # Last rowarr[:2]      # First two rowsarr[-2:]     # Last two rows
```

### **5.3 Select columns**

```
arr[:, 0]      # First columnarr[:, 1]      # Second columnarr[:, -1]     # Last columnarr[:, :2]     # First two columnsarr[:, -2:]    # Last two columns
```

### **5.4 Select specific rows and columns**

```
arr[:2, :2]
```

Meaning:

- First two rows.
- First two columns.

Output:

```
[[10 20]
 [50 60]]
```

Another example:

```
arr[:2, -2:]
```

Meaning:

- First two rows.
- Last two columns.

Output:

```
[[30 40]
 [70 80]]
```

### **5.5 Reverse rows**

```
arr[::-1]
```

### **Slicing syntax to remember**

```
arr[start:stop:step]arr[row_start:row_stop, column_start:column_stop]
```

| Question asks              | Syntax        |
| -------------------------- | ------------- |
| First 2 rows               | `arr[:2]`     |
| Last 2 rows                | `arr[-2:]`    |
| First 2 columns            | `arr[:, :2]`  |
| Last 3 columns             | `arr[:, -3:]` |
| First 3 rows and 2 columns | `arr[:3, :2]` |
| Second row                 | `arr[1]`      |
| Third column               | `arr[:, 2]`   |
| Reverse rows               | `arr[::-1]`   |

## **6. NumPy Mathematical Operations**

NumPy performs element-wise calculations.

```
a = np.array([10, 20, 30])b = np.array([2, 4, 6])print(a + b)print(a - b)print(a * b)print(a / b)
```

Output:

```
[12 24 36]
[ 8 16 24]
[ 20  80 180]
[5. 5. 5.]
```

### **Important operations**

| Operation      | Syntax       |
| -------------- | ------------ |
| Addition       | `a + b`      |
| Subtraction    | `a - b`      |
| Multiplication | `a * b`      |
| Division       | `a / b`      |
| Power          | `a ** 2`     |
| Square root    | `np.sqrt(a)` |
| Absolute value | `np.abs(a)`  |

### **Percentage increase**

Increase every value by 5%:

```
new_arr = arr * 1.05
```

Increase by 10%:

```
new_arr = arr * 1.10
```

### **Percentage decrease**

Decrease every value by 10%:

```
new_arr = arr * 0.90
```

### **Percentage formula**

\\[ \text{New Value} = \text{Original Value} \times (1 \pm \text{Percentage}) \\]

Example: 10% increase on 500:

\\[ 500 \times 1.10 = 550 \\]

## **7. NumPy Statistical Functions and Formulas**

This is a very important section for analytical questions.

Consider:

```
arr = np.array([10, 20, 30, 40, 50])
```

### **7.1 Mean**

Mean is the average of all values.

Formula:

\\[ \text{Mean} = \frac{\sum x}{n} \\]

```
np.mean(arr)
```

Output:

```
30.0
```

### **7.2 Median**

Middle value after sorting the data.

```
np.median(arr)
```

Output:

```
30.0
```

### **7.3 Standard Deviation**

Measures how spread out values are from the mean.

Formula:

\\[ \sigma = \sqrt{\frac{\sum(x-\mu)^2}{N}} \\]

```
np.std(arr)
```

### **7.4 Variance**

Measures the average squared deviation from the mean.

Formula:

\\[ \sigma^2 = \frac{\sum(x-\mu)^2}{N} \\]

```
np.var(arr)
```

Remember:

\\[ \text{Variance} = (\text{Standard Deviation})^2 \\]

### **7.5 Minimum and Maximum**

```
np.min(arr)np.max(arr)
```

### **7.6 Sum**

```
np.sum(arr)
```

### **7.7 Percentile**

Percentile tells us the value below which a specified percentage of observations fall.

```
np.percentile(arr, 75)
```

Common examples:

```
np.percentile(arr, 25)    # Q1np.percentile(arr, 50)    # Mediannp.percentile(arr, 75)    # Q3np.percentile(arr, 90)    # 90th percentile
```

### **7.8 Argmax and Argmin**

Return the index position of the maximum or minimum value.

```
np.argmax(arr)np.argmin(arr)
```

Example:

```
arr = np.array([10, 50, 20, 80, 30])print(np.argmax(arr))print(np.argmin(arr))
```

Output:

```
3
0
```

### **Complete statistical syntax**

```
np.sum(arr)np.mean(arr)np.median(arr)np.std(arr)np.var(arr)np.min(arr)np.max(arr)np.percentile(arr, 75)np.argmax(arr)np.argmin(arr)
```

## **8. Axis in NumPy**

This is one of the most important concepts for 2D array questions.

Consider:

```
arr = np.array([    [10, 20, 30],    [40, 50, 60],    [70, 80, 90]])
```

Remember this

- `axis=0` → Column-wise operation.
- `axis=1` → Row-wise operation.

### **8.1 Sum using axis**

```
print(np.sum(arr, axis=0))print(np.sum(arr, axis=1))
```

Output:

```
[120 150 180]
[ 60 150 240]
```

Explanation:

Column sums:

- 10 + 40 + 70 = 120
- 20 + 50 + 80 = 150
- 30 + 60 + 90 = 180

Row sums:

- 10 + 20 + 30 = 60
- 40 + 50 + 60 = 150
- 70 + 80 + 90 = 240

### **8.2 Mean using axis**

```
np.mean(arr, axis=0)    # Column averagesnp.mean(arr, axis=1)    # Row averages
```

### **Axis revision table**

| Operation | Column-wise            | Row-wise               |
| --------- | ---------------------- | ---------------------- |
| Sum       | `np.sum(arr, axis=0)`  | `np.sum(arr, axis=1)`  |
| Mean      | `np.mean(arr, axis=0)` | `np.mean(arr, axis=1)` |
| Maximum   | `np.max(arr, axis=0)`  | `np.max(arr, axis=1)`  |
| Minimum   | `np.min(arr, axis=0)`  | `np.min(arr, axis=1)`  |

## **9. Boolean Filtering**

Used to select values based on conditions.

```
arr = np.array([10, 25, 40, 55, 70, 90])
```

### **9.1 Values greater than 50**

```
result = arr[arr > 50]print(result)
```

Output:

```
[55 70 90]
```

### **9.2 Values less than 50**

```
arr[arr < 50]
```

### **9.3 Values equal to 50**

```
arr[arr == 50]
```

### **9.4 Multiple conditions**

```
arr[(arr > 20) & (arr < 80)]
```

Output:

```
[25 40 55 70]
```

Use:

- `&` → AND
- `|` → OR
- `~` → NOT

Always use parentheses around each condition.

### **9.5 Count values satisfying a condition**

```
count = np.sum(arr > 50)print(count)
```

Output:

```
3
```

### **9.6 Find values using np.where()**

```
result = np.where(arr > 50, "High", "Low")print(result)
```

Output:

```
['Low' 'Low' 'Low' 'High' 'High' 'High']
```

Syntax:

```
np.where(condition, value_if_true, value_if_false)
```

## **10. Broadcasting**

Broadcasting allows NumPy to perform calculations between arrays of compatible shapes without manually repeating values.

### **Example 1: Add a 1D array to every row**

```
arr = np.array([    [10, 20, 30],    [40, 50, 60],    [70, 80, 90]])fees = np.array([5, 10, 15])result = arr + feesprint(result)
```

Output:

```
[[15 30 45]
 [45 60 75]
 [75 90 105]]
```

### **Example 2: Subtract column averages**

This is a common assessment question.

```
arr = np.array([    [10, 20, 30],    [40, 50, 60],    [70, 80, 90]])column_avg = np.mean(arr, axis=0)result = arr - column_avgprint(result)
```

Output:

```
[[-30. -30. -30.]
 [  0.   0.   0.]
 [ 30.  30.  30.]]
```

### **Example 3: Add 5% to all values**

```
result = arr * 1.05
```

### **Broadcasting formula**

\\[ \text{Adjusted Array} = \text{Original Array} \pm \text{Adjustment} \\]

Remember: the dimensions must be compatible for broadcasting.

## **11. Finding Maximum Values and Their Positions**

### **Maximum value**

```
np.max(arr)
```

### **Index of maximum value**

```
np.argmax(arr)
```

### **Maximum value in each row**

```
np.max(arr, axis=1)
```

### **Maximum value in each column**

```
np.max(arr, axis=0)
```

### **Row and column position of the maximum in a 2D array**

```
index = np.argmax(arr)position = np.unravel_index(index, arr.shape)print(position)
```

This returns the row and column index of the maximum element.

# **12. Previous Mock Paper Question Patterns and Answers**

These are based on the three practice papers we prepared earlier: E-commerce, Banking and Hospital Analytics.

## **Pattern 1: Create and slice a NumPy array**

**Question:** Create a 4×5 array using values 1 to 20. Display the first two rows, last three columns and row-wise sum.

**Answer:**

```
import numpy as nparr = np.arange(1, 21).reshape(4, 5)print("Original Array:")print(arr)print("First Two Rows:")print(arr[:2, :])print("Last Three Columns:")print(arr[:, -3:])print("Row-wise Sum:")print(np.sum(arr, axis=1))
```

Output:

```
Original Array:
[[ 1  2  3  4  5]
 [ 6  7  8  9 10]
 [11 12 13 14 15]
 [16 17 18 19 20]]

First Two Rows:
[[ 1  2  3  4  5]
 [ 6  7  8  9 10]]

Last Three Columns:
[[ 3  4  5]
 [ 8  9 10]
 [13 14 15]
 [18 19 20]]

Row-wise Sum:
[15 40 65 90]
```

## **Pattern 2: Calculate mean, median, standard deviation, variance and percentile**

**Question:** Given an array of transaction amounts, calculate mean, median, standard deviation, variance and 90th percentile.

**Answer:**

```
import numpy as npamounts = np.array([1000, 2000, 3000, 4000, 5000])print("Mean:", np.mean(amounts))print("Median:", np.median(amounts))print("Standard Deviation:", np.std(amounts))print("Variance:", np.var(amounts))print("90th Percentile:", np.percentile(amounts, 90))
```

Remember the corresponding functions:

| Asked in question | Function                 |
| ----------------- | ------------------------ |
| Average           | `np.mean()`              |
| Middle value      | `np.median()`            |
| Spread            | `np.std()`               |
| Squared spread    | `np.var()`               |
| 90% percentile    | `np.percentile(arr, 90)` |

## **Pattern 3: Find values above the 75th percentile**

**Question:** Find delivery days greater than the 75th percentile.

**Answer:**

```
delivery_days = np.array([2, 4, 5, 7, 8, 10, 12, 15])p75 = np.percentile(delivery_days, 75)result = delivery_days[delivery_days > p75]print("75th Percentile:", p75)print("Values Above 75th Percentile:", result)
```

Steps:

1. Calculate the 75th percentile.
2. Apply a condition to the original array.
3. Display values greater than the percentile.

## **Pattern 4: Broadcasting – Add transaction fees**

**Question:** Add transaction fees `[50, 100, 150]` to every row of a 3×3 transaction array.

**Answer:**

```
import numpy as nptransactions = np.array([    [1000, 2000, 3000],    [4000, 5000, 6000],    [7000, 8000, 9000]])fees = np.array([50, 100, 150])updated = transactions + feesprint(updated)
```

Output:

```
[[1050 2100 3150]
 [4050 5100 6150]
 [7050 8100 9150]]
```

## **Pattern 5: Subtract column averages**

**Question:** Given a 3×3 marks array, calculate column averages and subtract them from the original array.

**Answer:**

```
marks = np.array([    [70, 80, 90],    [60, 75, 85],    [90, 95, 100]])column_avg = np.mean(marks, axis=0)adjusted_marks = marks - column_avgprint("Column Averages:")print(column_avg)print("Adjusted Marks:")print(adjusted_marks)
```

## **Pattern 6: Increase sales by 10% and filter values above 200**

**Question:** Increase all sales values by 10%. Then display values greater than 200.

**Answer:**

```
sales = np.array([100, 150, 200, 250, 300])updated_sales = sales * 1.10result = updated_sales[updated_sales > 200]print("Updated Sales:", updated_sales)print("Sales Above 200:", result)
```

## **Pattern 7: Find the department with the highest average performance**

**Question:** Given a 2D performance matrix, calculate average performance for each department (row) and find the department with the highest average.

**Answer:**

```
performance = np.array([    [80, 85, 90],    [70, 75, 80],    [90, 95, 100],    [60, 65, 70]])department_avg = np.mean(performance, axis=1)best_department = np.argmax(department_avg)print("Department Averages:", department_avg)print("Best Department Index:", best_department)print("Highest Average:", np.max(department_avg))
```

Remember: `axis=1` calculates the average across each row.

## **Pattern 8: Find minimum, maximum and overall standard deviation**

**Question:** Calculate the minimum, maximum, mean and standard deviation of a hospital performance matrix.

**Answer:**

```
hospital = np.array([    [80, 85, 90, 95],    [70, 75, 80, 85],    [90, 92, 95, 98],    [60, 65, 70, 75]])print("Minimum:", np.min(hospital))print("Maximum:", np.max(hospital))print("Mean:", np.mean(hospital))print("Standard Deviation:", np.std(hospital))
```

## **Pattern 9: Boolean filtering and counting**

**Question:** Find the number of employees whose average marks are greater than 80.

**Answer:**

```
marks = np.array([    [80, 85, 90],    [60, 70, 75],    [90, 95, 100],    [75, 80, 85]])average_marks = np.mean(marks, axis=1)result = average_marks[average_marks > 80]count = np.sum(average_marks > 80)print("Employees:", result)print("Count:", count)
```

# **13. Important NumPy Formulas – Quick Reference**

| Calculation         | Formula / Syntax         |
| ------------------- | ------------------------ |
| Mean                | `np.mean(arr)`           |
| Median              | `np.median(arr)`         |
| Variance            | `np.var(arr)`            |
| Standard deviation  | `np.std(arr)`            |
| Sum                 | `np.sum(arr)`            |
| Minimum             | `np.min(arr)`            |
| Maximum             | `np.max(arr)`            |
| 25th percentile     | `np.percentile(arr, 25)` |
| 75th percentile     | `np.percentile(arr, 75)` |
| 90th percentile     | `np.percentile(arr, 90)` |
| Maximum index       | `np.argmax(arr)`         |
| Minimum index       | `np.argmin(arr)`         |
| Percentage increase | `arr * 1.05` for 5%      |
| Percentage decrease | `arr * 0.90` for 10%     |
| Count condition     | `np.sum(arr > value)`    |
| Row-wise sum        | `np.sum(arr, axis=1)`    |
| Column-wise sum     | `np.sum(arr, axis=0)`    |

# **14. Common NumPy Mistakes**

| Incorrect                              | Correct                         |
| -------------------------------------- | ------------------------------- |
| `arr[0, 1, 2]` for a 2D array          | `arr[0, 1]`                     |
| `arr[0:2, 0:2]` to select last columns | `arr[:, -2:]`                   |
| `np.mean(arr, axis=2)` for a 2D array  | Use `axis=0` or `axis=1`        |
| `arr > 50 and arr < 100`               | `(arr > 50) & (arr < 100)`      |
| `arr * 5%`                             | `arr * 1.05` for 5% increase    |
| Reshape 12 elements to `(3,5)`         | Use a shape whose product is 12 |

# **15. NumPy Final Practice Questions**

Try these without looking at the answers first.

1. Create an array from 1 to 30 and reshape it into 5×6.
2. Display the first three rows.
3. Display the last two columns.
4. Calculate the mean of each row.
5. Calculate the sum of each column.
6. Find the median, variance and standard deviation.
7. Find the 75th percentile.
8. Display values greater than 100.
9. Increase all values by 5%.
10. Find the index of the maximum value.
11. Count the values greater than 50.
12. Add `[10, 20, 30, 40, 50, 60]` to every row using broadcasting.

**Revision priority**

If you have limited time, practise these five NumPy concepts first:

1. **Slicing and indexing**
2. **Mean, median, standard deviation, variance and percentile**
3. **Axis 0 vs Axis 1**
4. **Boolean filtering and np.where**
5. **Broadcasting and argmax/argmin**

**Next:** Once you've revised this module, we can move to Pandas in the same GitHub Markdown format, including every major syntax pattern, formulas, previous paper question patterns and complete solutions.
