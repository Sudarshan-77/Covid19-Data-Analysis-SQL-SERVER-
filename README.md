# covid-19 Data Analysis(SQL SERVER)

## 📌 Project Overview

Analyzed COVID-19 data for five countries (Nepal, India, USA, UK, Brazil) using **Microsoft SQL Server (T-SQL)** from a Jupyter Notebook. Practiced SQL from basic queries to grouped analysis through 20 questions: filtering, aggregation, `HAVING`, `CASE`, date functions, and calculated columns.

**Author:** Sudarshan

## 📁 Project Structure

```text
COVID19_DATA_ANALYSIS_USING_SQL_SERVER/
│
├── datasets/
│   └── Covid19_Data.csv
│
├── notebooks/
│   └── Covid_19_Data_Analysis_using_SQL.ipynb
│
└── README.md
```

## 🛠️ Technologies Used

- Microsoft SQL Server (T-SQL)
- Python
- Jupyter Notebook
- `ipython-sql` (`%sql` / `%%sql` magic)
- `pymssql` and SQLAlchemy

## 🎯 Project Objectives

- Create a SQL Server table and load COVID-19 data.
- Retrieve and filter records with `SELECT`, `WHERE`, `IN`, `BETWEEN`.
- Summarize data with `GROUP BY`, `HAVING`, and aggregate functions.
- Classify values with `CASE WHEN`.
- Use `DATENAME()` for monthly analysis.
- Calculate rates such as death rate with expressions.
- Rank countries with `TOP` and `ORDER BY`.

## 🗄️ Database and Table

- **Database:** `Data_Analysis`
- **Table:** `Covid19_Data` (40 rows, 5 countries, 8 monthly records each, Jan - Aug 2021)

```sql
CREATE TABLE Covid19_Data (
    RecordID INT PRIMARY KEY,
    Country VARCHAR(50),
    DateRecorded DATE,
    ConfirmedCases INT,
    NewCases INT,
    RecoveredCases INT,
    Deaths INT,
    NewDeaths INT,
    VaccinatedPeople INT,
    Population INT
);
```

| Column | Description |
|---|---|
| `RecordID` | Unique record ID (primary key) |
| `Country` | Nepal, India, USA, UK, Brazil |
| `DateRecorded` | Date of the record (monthly, 2021) |
| `ConfirmedCases` | Cumulative confirmed cases |
| `NewCases` | New cases reported |
| `RecoveredCases` | Cumulative recovered cases |
| `Deaths` | Cumulative deaths |
| `NewDeaths` | New deaths reported |
| `VaccinatedPeople` | Number of vaccinated people |
| `Population` | Country population |

## 🔍 Topics Covered (20 Questions)

| Phase | Questions | Topics |
|---|---|---|
| 1. Basic Queries | Q1 - Q8 | `SELECT`, column selection, `WHERE`, `IN`, `BETWEEN` |
| 2. Aggregation | Q9 - Q15 | `SUM`, `AVG`, `MAX`, `COUNT`, `GROUP BY`, `HAVING` |
| 3. Intermediate Analysis | Q16 - Q20 | `CASE WHEN`, `DATENAME`, death rate calculation, `TOP`, country summary |

## ▶️ How to Run

**1. Install the requirements**
```bash
pip install jupyter ipython-sql sqlalchemy pymssql
```

**2. Start SQL Server** and create a database named `Data_Analysis`.

**3. Open the notebook**
```bash
jupyter notebook
```

**4. Connect to your database** in the notebook:
```python
%load_ext sql
%sql mssql+pymssql://<username>:<password>@localhost:1433/Data_Analysis
```

**5. Run the cells from top to bottom.** The notebook creates the `Covid19_Data` table, inserts the data, and then runs the 20 queries.

> 🔒 **Security:** never commit your real username or password to GitHub. Replace the connection string with placeholders, or keep credentials in an environment variable or a local config file.

## ⚠️ Notes

- The data is a small practice dataset: one record per country per month, not daily data.
- Run the `INSERT` cell only once, or the rows will be duplicated. Drop and recreate the table to reset.
- `ConfirmedCases` and `Deaths` are cumulative, so summing them across months gives a combined figure for practice, not the real total.
- In SQL Server, dividing two integers returns an integer. Use `100.0 * Deaths / ConfirmedCases` to keep decimals in the death rate.

## 🚀 Future Improvements

- Load the full dataset from CSV using `BULK INSERT`.
- Add window functions (`LAG`, running totals) for month-over-month growth.
- Add `PIVOT` to compare countries by month.
- Build a dashboard in Power BI.
- Add charts of the SQL results using Matplotlib.
