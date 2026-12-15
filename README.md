# Duplicate Record Removal Using Python and Pandas

## Project Overview
This project focuses on identifying and removing duplicate records from a real-world public dataset using Python and Pandas in Google Colab.

The main objective is to clean the dataset by detecting repeated records, removing duplicates, and comparing the dataset before and after cleaning.

## Tools and Technologies Used
- Google Colab
- Python
- Pandas Library
- CSV Dataset
- GitHub

## Dataset Details

**Dataset Name:** Seaborn Tips Dataset

**Dataset Link:** https://raw.githubusercontent.com/mwaskom/seaborn-data/master/tips.csv

**Dataset Format:** CSV

**Columns:**
1. total_bill – Total restaurant bill
2. tip – Tip amount
3. sex – Customer gender category
4. smoker – Smoker status
5. day – Day of restaurant visit
6. time – Lunch or dinner
7. size – Number of people

## Steps Performed

1. Selected a public restaurant tips dataset.
2. Imported the Pandas library.
3. Loaded the CSV dataset into Google Colab.
4. Displayed the first five records.
5. Identified duplicate records using all columns.
6. Counted duplicate records before removal.
7. Displayed two examples of duplicate records.
8. Removed duplicates using `drop_duplicates(keep="first")`.
9. Checked duplicate records after removal.
10. Compared the original and cleaned datasets.
11. Saved both datasets as CSV files.

## Duplicate Removal Method

```python
# Find duplicate records
duplicate_count = df_before.duplicated().sum()

# Remove duplicate records
df_cleaned = df_before.drop_duplicates(keep="first")

# Check duplicates after removal
print(df_cleaned.duplicated().sum())
```

All columns were used to identify duplicate records. The first occurrence was retained, and repeated occurrences were removed.

## Before and After Comparison

| Details | Before Cleaning | After Cleaning |
|---|---|---|
| Dataset Rows | 244 | Check notebook output |
| Columns | 7 | 7 |
| Duplicate Records | Check notebook output | 0 |

**Note:** The exact duplicate count and cleaned row count are calculated by the notebook.

## Files Included

- `Duplicate_Record_Removal.ipynb` – Python notebook containing the complete implementation.
- `original_dataset.csv` – Original dataset before cleaning.
- `cleaned_dataset.csv` – Dataset after duplicate removal.
- `before_after_notes.txt` – Before-and-after cleaning details.
- `README.md` – Project documentation.

## Outcome

- Successfully identified duplicate records.
- Removed repeated records from the dataset.
- Verified that no duplicate records remained.
- Created original and cleaned CSV files.
- Documented the data-cleaning process.

## Conclusion

This project demonstrates how Python and Pandas can be used to identify and remove duplicate records from a public dataset. The cleaned dataset is more consistent and ready for further data analysis.

## Author
Student Project – Data Cleaning and Preprocessing
