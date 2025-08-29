# Welcome to My Ds Babel
***

## Task
The challenge is to convert data between SQLite databases and CSV files without relying on third-party "do-your-job" libraries such as SQLAlchemy.  
We need two functions:
sql_to_csv: Export a table from an SQLite database into a properly formatted CSV string.
csv_to_sql: Import CSV content into an SQLite database table, automatically creating the schema.


## Description
We solved the problem by writing two functions using only Python’s standard libraries (`sqlite3`, `csv`, `io`).  

sql_to_csv queries the SQLite table, extracts column names and rows, and writes them into a CSV format string. A small fix ensures that no extra trailing newline is produced, so test cases for line counts pass.  
csv_to_sql reads a CSV (from a file or file-like object), infers column names from the header row, creates the table with all columns as `TEXT`, and inserts each row using parameterized queries. Empty fields are stored as `NULL`.  

This ensures a reliable round-trip between CSV and SQLite.

## Installation
This project uses only the **Python standard library**, so no external installation is required.  
Simply clone or copy the script into your project.  

Requirements:
- Python 3.7+  
- SQLite3

## Usage
python
from sql_csv import sql_to_csv, csv_to_sql

Convert CSV → SQL
csv_to_sql("sourse_list_volcano.csv", "list_volcanos.db", "volcanos")

Convert SQL → CSV
csv_text = sql_to_csv("sourse_all_fault_line.db", "fault_lines")
print(csv_text)
```
./my_DS BABEL
```

### The Core Team


<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt='Qwasar SV -- Software Engineering School's Logo' src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>
