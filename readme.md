# SQL & Python Data Pipeline: Automated Cleaning & CRUD Operations

**Role:** Business Analyst  
**Tech Stack:** Python (Pandas, NumPy), SQL (SQLite3), Data Visualization (Matplotlib, Seaborn)

## Business Context
Business Analysts often face a bottleneck when relying on Data Engineering teams to execute simple database updates or clean missing values. This project demonstrates full-stack analytical capability by bridging SQL database management with Python-based data cleaning.

## Project Scope
1. **Database Initialization:** Generates a mock HR dataset and dynamically writes it to a SQL database.
2. **SQL CRUD Operations:** Executes `UPDATE`, `INSERT`, and `DELETE` queries directly via Python to simulate employee onboarding, offboarding, and salary adjustments.
3. **Data Quality & Imputation:** Pulls the modified SQL table back into a Pandas DataFrame, detects `NaN` values (missing data from new SQL inserts), and uses algorithmic imputation (`NumPy`) to fill missing demographic data based on strictly defined business constraints (Age 25-48).
4. **Reporting:** Exports clean data to Excel for non-technical stakeholder review.

## Why This Matters
By automating the Extraction, Transformation, and Loading (ETL) process, we eliminate manual Excel cleanup, ensure data integrity across both local files and relational databases, and save hours of manual reporting time.
