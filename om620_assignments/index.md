---
layout: default
---

# OM 620 | Tools and Technologies for Analytics

This repository contains my lecture notebooks, practice exercises, datasets, Python script and group assignments for OM 620 at California State University San Marcos, Fall 2026.

| Folder | What you can open here |
| --- | --- |
| [Notebooks](https://github.com/JorgeHR01/OM-620-Notebook/tree/main/Notebooks/) | The Python notebook based on the lecture slides |
| [Practice](https://github.com/JorgeHR01/OM-620-Notebook/tree/main/Practice/) | Additional data transformation practice |
| [Data](https://github.com/JorgeHR01/OM-620-Notebook/tree/main/Data/) | The lecture and practice data |
| [Script](https://github.com/JorgeHR01/OM-620-Notebook/tree/main/Script/) | The introductory Python script |
| [Assignments](https://github.com/JorgeHR01/OM-620-Notebook/tree/main/Assignments/) | Assignments 1 and 2 in one notebook, with their data |

## Assignment 1 — Cleaning and exploring the transactions

We started with 728,463 transaction records. We standardized the column names, corrected lead times and unit prices, and removed 4,109 rows with missing SKU numbers. For missing categories such as manufacturing site, we used `Unknown`. We also derived the country from each site's prefix.

Filtering the cleaned data to finished goods made to stock left **267,212 transactions for 375 SKUs**, across 18 known manufacturing sites and 54 known divisions. We ranked those transactions by quantity and sales value using the original quantity signs. The largest transaction was a 208-unit order worth $210,038.65.

## Assignment 2 — Estimating safety stock by SKU

Following the professor's feedback, we treated negative order quantities as sign errors for the safety-stock calculation. We kept zero quantities and repeated records. We summarized order quantities and average lead time for each SKU, then compared the normal-model estimate with an estimate based on observed order quantiles.

| Target service level | Mean safety stock per SKU, normal model (units) | Mean safety stock per SKU, empirical method (units) |
| --- | ---: | ---: |
| 75% | 43.64 | 41.32 |
| 90% | 82.92 | 79.78 |
| 95% | 106.42 | 103.06 |

At the 95% target, the normal-model estimate ranged from **32.94 units** for `FE8A9BBE` to **353.14 units** for `084B19C4`. Excluding zero-quantity orders lowered the average from 106.42 to 105.58 units and kept the same two SKUs at the extremes. The course formula uses the standard deviation of quantity per transaction and average lead time in days.