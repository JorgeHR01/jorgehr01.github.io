---
layout: default
title: Safety Stock Calculation
---

# Safety Stock Calculation

*OM 620 · Assignments 1 and 2*

How much inventory should we keep on hand to cover uncertain demand during replenishment? At a 95% service target, our normal model’s estimates ranged from **32.94 to 353.14 units per SKU**. Two products with different ordering patterns could need very different buffers.

[Open the OM 620 assignments repository](https://github.com/JorgeHR01/OM-620-Assignments)

[Combined notebook](https://github.com/JorgeHR01/OM-620-Assignments/blob/main/notebook/assignments_1_and_2.ipynb) · [Transactions](https://github.com/JorgeHR01/OM-620-Assignments/blob/main/data/transaction_data.csv) · [Field definitions](https://github.com/JorgeHR01/OM-620-Assignments/blob/main/data/meta_data.csv)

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

**Assignment 2, Q2.** We multiplied each product’s order quantity standard deviation by the square root of its average lead time and the z-score for each service target. We also checked the results against estimates based on observed order quantiles.

| Target | Normal model | Empirical |
| --- | ---: | ---: |
| 75% | 43.64 | 41.32 |
| 90% | 82.92 | 79.78 |
| 95% | 106.42 | 103.06 |

*Mean safety stock per SKU, in units.*

### Step 6 · Test whether one buffer would work

**Assignment 2, Q3 and extension.** The normal model’s 95% mean was 106.42 units, but its median was only 46.91. Applying the mean to every product would put 153 SKUs below their individual estimates. Excluding 1,445 zero-quantity orders lowered that mean to 105.58 units, a change of 0.84 units.

The smallest normal estimate was 32.94 units for `FE8A9BBE`. For `084B19C4`, the largest, the normal estimate was 353.14 units and the empirical estimate was 279.63. When we compared the orders for this SKU, the average quantity was 9.72 units for a 14-day lead time, 23.12 units for 21 days and 90.78 units for 28 days. Given that difference, I would calculate safety stock separately for each lead time. I would also test daily demand before using the course calculation for purchasing, since it combines per-order variability with lead time in days.

[How to reproduce the results](https://github.com/JorgeHR01/OM-620-Assignments/blob/main/README.md#running-the-notebook) · [Back to my portfolio](/)
