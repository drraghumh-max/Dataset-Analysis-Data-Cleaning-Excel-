# Dataset-Analysis-Data-Cleaning-Excel-
## 🎯 Key Tasks & Formulas Implemented

### 1. Basic Aggregations (`SUM`, `COUNT`, `AVERAGE`)
* **Total Revenue/Price:** Calculated the sum of all product prices in the dataset using `=SUM()`.
* **Product Inventory Count:** Determined the total number of listed products using `=COUNTA()` / `=COUNT()`.
* **Average Pricing:** Computed the mean price across all products using `=AVERAGE()`[cite: 1].

### 2. Range Identification (`MIN` & `MAX`)
* **Lowest Price Point:** Identified the minimum product price using `=MIN()`.
* **Highest Price Point:** Identified the maximum product price using `=MAX()`[cite: 1].

### 3. Conditional Categorization (`IF`)
* **Price Tiering:** Created a calculated column named **`Price Range`** to classify products based on pricing thresholds (`>= $500` labeled as `'High Price'`, and values below categorized accordingly) using the `=IF()` function[cite: 1].

### 4. Conditional Aggregations (`SUMIF` & `COUNTIF`)
* **Category Revenue:** Calculated the total price specifically for items within the **`Electronics`** category using `=SUMIF()`.
* **Budget Item Count:** Counted the total number of products priced under **`$100`** using `=COUNTIF()`[cite: 1].

### 5. Text Parsing & Data Extraction (`LEFT`, `RIGHT`, `MID`)
Extracted structured metadata from the alphanumeric **`Product ID`** column into three separate, clean columns[cite: 1]:
* **`Day`:** Extracted the first 2 characters using `=LEFT(text, 2)`.
* **`Country Code`:** Extracted the last 2 characters using `=RIGHT(text, 2)`.
* **`Month`:** Extracted characters 4 through 6 using `=MID(text, 4, 3)`[cite: 1].
🛠️ Tools Used
* **Microsoft Excel
