# 📚 Library Management System

SQL-backed library app built with **Python, MySQL and Streamlit** for books, members and issue/return tracking, with reports and a dashboard.

## Features
- **Books:** add, update quantity, delete (blocked if issue history exists)
- **Members:** add, activate/deactivate, delete (blocked if history exists)
- **Issue / Return:** transactional, checks stock, active membership and duplicate issues
- **Reports:** availability, who borrowed what, overdue books with fines, top 5 borrowed, late returners
- **Dashboard:** key metrics, top books, category chart

## Stack
| Layer | Technology |
|---|---|
| Database | MySQL 8.0.16+ (constraints, indexes, stored procedures) |
| Backend | Python 3.9+, `mysql-connector-python`, `pandas` |
| UI | Streamlit (5 pages) |

## Database
`books (1) ──< book_issues >── (1) members`, with `CHECK` constraints on copy counts, `UNIQUE` member email and `ENUM` status.

## Structure
```
library-management-system/
├── app.py            Streamlit UI
├── db.py             connection, CRUD, issue/return, reports
├── sql/              01_schema · 02_sample_data · 03_crud_operations · 04_reports
├── images/           screenshots
└── requirements.txt
```

## Run
```bash
pip install -r requirements.txt
# in MySQL, run the four scripts in sql/ in order
export DB_PASSWORD="your_password"      # Windows: set DB_PASSWORD=your_password
streamlit run app.py
```

## Screenshots
![Dashboard](images/dashborad.png)
![Issue / Return](images/issue%20return.png)
![Reports](images/reports.png)

## Tools
Python · MySQL · Streamlit · pandas · mysql-connector-python
