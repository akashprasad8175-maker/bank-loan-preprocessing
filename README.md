<div align="center">

# 🏦 Bank Loan Portfolio Data Pre-processing

**🧹 Clean → ⚙️ Enrich → 🗄️ Store → 📊 Report**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-3.5.1-E25A1C?logo=apachespark&logoColor=white)
![Hive](https://img.shields.io/badge/Hive-Tables-FDEE21?logo=apachehive&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

</div>

✨ Cleaning, enriching and reporting on bank loan data with PySpark and Hive.

👨‍💻 **Author:** Akash Prasad

---

## 🎯 Objective
Check each data file for invalid records, add derived fields and aggregations, and generate portfolio and delinquency reports.

## 📁 Data

| File | Content | Result |
|---|---|---|
| `loandetails.tsv` | 621,526 loan rows, 101 columns | 620,809 clean loans |
| `actionrecords.tsv` | Collection actions | 5,674,099 records after line repair |
| `pendingstatus.tsv` | 27,394,991 monthly status rows | 619,895 customers |

The data was provided by the course and is not included in this repository.

## 🔄 Approach
1. 📥 Load the files into PySpark DataFrames.
2. 🔧 Rejoin action records that were split across lines.
3. 🧹 Remove duplicates, fix data types and handle invalid values.
4. 🧮 Add derived fields and customer-level aggregations.
5. 🗄️ Save the results as Hive tables (local metastore).
6. 📊 Generate CSV reports with Spark SQL.

## 💡 Key findings

| Product | Customers overdue |
|---|---|
| 🔴 IMP | 25.12% |
| 🟠 HOU | 20.50% |
| 🟡 LND | 19.09% |

- 🏠 Housing loans (HOU) are about 86% of the sanctioned amount.
- ⏰ "Overdue" means the latest recorded months pending is above 0.
- 📅 The latest status month varies by customer (March 2012 to September 2016).

## 🗂️ Project structure

```
docs/             problem statement and project note
notebooks/        loan_preprocessing.ipynb
output/reports/   CSV reports
```

## 🚀 How to run
✅ **Requirements:** Python 3.11, Java 17 and, on Windows, `winutils.exe` and `hadoop.dll`.

```bash
pip install pyspark==3.5.1 "pandas<3" ipykernel
```

1. Place the three TSV files in `data/raw/`.
2. Check the Java and Hadoop paths in the first notebook cell.
3. Run all cells in `notebooks/loan_preprocessing.ipynb`.

---

<div align="center">

⭐ If you found this project useful, give it a star!

</div>
