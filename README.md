# Data Science Bootcamp Exercises (2021)

My first Python exercises from a data science and machine learning bootcamp in 2021. The files are kept as they were written, as a record of where I started. Some comments are in Turkish, and some code may need small changes to run with current library versions.

Later and improved versions of two of these topics have their own repositories:
[RFM customer segmentation](https://github.com/zeynepbudak/rfm) and
[CLTV prediction](https://github.com/zeynepbudak/cltv_prediction).

| File | What it covers |
|---|---|
| `list_comprehension.py` | Renaming and selecting columns with list comprehensions (seaborn `car_crashes` data) |
| `argparse_sum.py` | A tiny command-line program that adds two numbers (`python argparse_sum.py --sayi1 3 --sayi2 5`) |
| `eda_pandas.py` | First exploratory analysis with pandas: merging tables, unique values, group sums |
| `grab_col_names_and_summary.py` | Helper functions that find categorical and numeric columns and summarise them |
| `level_based_persona.py` | Rule-based customer personas (country, device, gender, age group), price segments A–D, and the segment of a new customer |
| `customer_segmentation_rfm.py` | RFM segmentation on the Online Retail II dataset |
| `cltv_calculation.py` | Customer lifetime value calculated from purchase history (Online Retail II) |

**Tech stack:** Python, pandas, seaborn, scikit-learn
