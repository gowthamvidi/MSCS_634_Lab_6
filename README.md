# Lab 6: Association Rule Mining with Apriori and FP-Growth

## Student Information

- **Student Name:** Shiva Gowtham Kumar Vidiyala
- **Course:** MSCS 634 - Data Mining
- **Lab:** Lab 6 - Association Rule Mining with Apriori and FP-Growth

---

## Purpose of the Lab

The purpose of this lab is to explore association rule mining techniques using the Apriori and FP-Growth algorithms. The objective is to identify frequent itemsets from transactional data, generate meaningful association rules, and compare the performance of both algorithms. Visualizations are also created to better understand customer purchasing patterns and relationships between products.

---

## Dataset

**Dataset Used:** Online Retail Dataset

The dataset contains transactional records of an online retail store, including invoice numbers, product descriptions, quantities, customer IDs, and country information.

---

## Work Performed

The following tasks were completed during this lab:

1. Loaded the Online Retail dataset.
2. Performed data cleaning by:
   - Removing missing values.
   - Removing cancelled transactions.
   - Removing transactions with non-positive quantities.
3. Explored the dataset using:
   - Dataset information.
   - Missing value analysis.
   - Bar plot of the top purchased products.
   - Heatmap showing product co-occurrence.
4. Generated frequent itemsets using the Apriori algorithm.
5. Generated frequent itemsets using the FP-Growth algorithm.
6. Generated association rules using support, confidence, and lift.
7. Compared the performance and output of Apriori and FP-Growth.
8. Visualized the discovered patterns using Seaborn.

---

## Key Insights

- FP-Growth generated frequent itemsets faster than Apriori for the Online Retail dataset.
- Both algorithms produced similar frequent itemsets and association rules when using the same support threshold.
- Products frequently purchased together were identified using support, confidence, and lift metrics.
- The generated association rules can be used for product recommendations, cross-selling, and market basket analysis.

---

## Challenges Faced

- The dataset contained missing values and cancelled transactions that required preprocessing.
- Reading the Excel dataset was slower, so it was converted to CSV for faster execution.
- The Apriori algorithm required more execution time due to the large number of unique products and candidate itemsets.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- mlxtend
- Jupyter Notebook

---

## Repository Contents

```
MSCS_634_Lab_6/
│
├── MSCS_634_Lab_6.ipynb
├── README.md
├── Online_Retail.csv
```

---

## Conclusion

This lab demonstrated the implementation of association rule mining using both Apriori and FP-Growth algorithms. After preprocessing the Online Retail dataset, frequent itemsets and association rules were generated successfully. The comparison showed that FP-Growth is generally more efficient for large transactional datasets, while both algorithms produced meaningful insights that can support business decision-making and recommendation systems.
