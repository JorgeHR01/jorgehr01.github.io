---
layout: default
title: Safety Stock Calculation
---

# Safety Stock Calculation

*OM 620 · Assignments 1, 2 and 3*

How much inventory should we keep on hand to cover uncertain demand during replenishment? In Assignment 2, our normal model’s estimates at a 95% service target ranged from **32.94 to 353.14 units per SKU**. Two products with different ordering patterns could need very different buffers.

[Open the OM 620 assignments repository](https://github.com/JorgeHR01/OM-620-Assignments)

[Combined notebook for Assignments 1 and 2](https://github.com/JorgeHR01/OM-620-Assignments/blob/main/notebook/assignments_1_and_2.ipynb) · [Transactions](https://github.com/JorgeHR01/OM-620-Assignments/blob/main/data/transaction_data.csv) · [Field definitions](https://github.com/JorgeHR01/OM-620-Assignments/blob/main/data/meta_data.csv)

[Assignment 3 notebook](https://github.com/JorgeHR01/OM-620-Assignments/blob/main/notebook/assignment_3.ipynb) · [SQL queries](https://github.com/JorgeHR01/OM-620-Assignments/tree/main/queries) · [SQLite database](https://github.com/JorgeHR01/OM-620-Assignments/blob/main/data/inventory_management.db)

## From transactions to stocked products

### Step 1 · Check the inputs

**Assignment 1, Q1–2.** We matched the nine fields in 728,463 transactions to the data dictionary. Ten lead times were 100 times their usual values. We checked other orders for the same products before changing 1,400, 2,100 and 2,800 days to 14, 21 and 28. These values matter because longer lead times increase the safety stock calculation. We also corrected ten negative prices for the sales rankings.

### Step 2 · Identify usable orders

**Assignment 1, Q3–4.** We removed 4,109 rows without a stock keeping unit (SKU) because there was no way to assign those orders to a product. We kept the other 724,354 rows, marked missing categories as `Unknown` and used manufacturing site prefixes to identify countries. The file lacked a transaction ID, so we kept apparent repeats that could represent separate orders.

### Step 3 · Select the inventory we replenish

**Assignment 1, Q5.** We focused on finished goods made to stock. This left **267,212 transactions for 375 SKUs** across 18 known sites and 54 known divisions. We ranked orders using their original quantity signs. The largest order was 208 units worth $210,038.65.

## From stocked products to safety stock

### Step 4 · Measure variability for each SKU

**Assignment 2, Q1.** Following feedback on the first assignment, we treated negative order quantities as sign errors and used their absolute values. We kept zero quantities in our main analysis. Grouping the 267,212 transactions by SKU gave us 375 rows, one per product. We calculated the minimum, maximum, mean, median, variance and standard deviation of order quantities, plus the average lead time.

### Step 5 · Calculate three service targets

**Assignment 2, Q2.** We calculated safety stock for each SKU by multiplying the standard deviation of its order quantities by the square root of its average lead time and the z-score corresponding to each service level. We then compared these results with an empirical method based on historical order quantities. For example, at the 95% service level, we subtracted the average order quantity from the 95th percentile and multiplied the difference by the square root of the average lead time.

| Target | Normal model | Empirical |
| --- | ---: | ---: |
| 75% | 43.64 | 41.32 |
| 90% | 82.92 | 79.78 |
| 95% | 106.42 | 103.06 |

*Mean safety stock per SKU, in units.*

### Step 6 · Test whether one buffer would work

**Assignment 2, Q3 and extension.** At the 95% service level, the normal model produced an average safety stock estimate of 106.42 units per SKU, while the median was 46.91 units. If we had applied the average of 106.42 units to all 375 SKUs, 153 would have had less safety stock than their individual estimates and the remaining 222 would have had more. We also examined the effect of excluding the 1,445 zero-quantity orders, which lowered the average safety stock estimate to 105.58 units.

The smallest normal estimate was 32.94 units for `FE8A9BBE`. For `084B19C4`, the largest, the normal estimate was 353.14 units and the empirical estimate was 279.63. When we compared the orders for this SKU, the average quantity was 9.72 units for a 14-day lead time, 23.12 units for 21 days and 90.78 units for 28 days. Given that difference, I would calculate safety stock separately for each lead time. Since lead time was measured in days, we also wanted to see how using daily demand would affect our estimates.

## Using SQL and Python to calculate safety stock

### Step 7 · Check for repeated orders

**Assignment 3, Q1–2.** We used SQL to combine three years of orders from a separate database and calculate how many days each production order took. In Python, we found that one order for 101 units appeared nine times because its SKU matched nine records. After selecting finished goods made to stock, we counted each order ID once. This left **381,797 orders for 281 SKUs**. Counting the repeated rows would have overstated demand by about **78%**.

### Step 8 · Account for changes in daily demand and lead time

**Assignment 3, Q3.** For each SKU, we added up the units ordered each day and counted days without orders as zero demand. We used the variation in daily demand and production lead time to estimate safety stock at 80%, 90% and 95% service levels.

Why did we switch to daily demand? One product, `0F77CE34`, averaged 99 units per order but 555 units per day. At the 95% target, its safety stock estimate was **230.81 units** when we used demand per order and **2,121.05 units** when we used daily demand.

[How to reproduce the results](https://github.com/JorgeHR01/OM-620-Assignments#running-the-notebook) · [Back to my portfolio](/)