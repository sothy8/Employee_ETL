# TP-6: Employee Data Pipeline

## 🎉 Status: FULLY OPERATIONAL

✅ **DAG Pipeline**: Running successfully  
✅ **Data Loaded**: 2,764 employee records in MySQL  
✅ **Streamlit Dashboard**: Connected and visualizing data  
✅ **All Deprecation Warnings**: Fixed  

---

## Project Structure

```
Employee_etl/
├── docker-compose.yml          ← orchestrates all services
├── requirements-airflow.txt    ← (auto-installed by compose)
│
├── data/
│   └── employees.csv           ← source dataset (4,653 rows)
│
├── sql/
│   └── init.sql                ← creates employee_db + employees table
│
├── dags/
│   └── employee_etl_dag.py     ← Airflow DAG: extract → transform → validate → load
│
└── streamlit_app/
    ├── Dockerfile
    ├── requirements.txt        ← uses SQLAlchemy + PyMySQL
    └── app.py                  ← Streamlit dashboard with filters & charts
```

---

## Quick Start

```bash
# 1. Navigate to project folder
cd Employee_etl

# 2. Start all services (first run: ~3-5 min to pull images)
docker compose up --build -d

# 3. Wait ~60 seconds for initialization, then access:
#    → Airflow UI:  http://localhost:8080   (admin / admin)
#    → Streamlit:   http://localhost:8501
#    → MySQL:       localhost:3307 (port mapping from container 3306)
```

---

## Access & Configuration

### Airflow Web UI
- **URL**: http://localhost:8080
- **Login**: `admin` / `admin`
- **Status**: All tasks green ✅

### Streamlit Dashboard
- **URL**: http://localhost:8501
- **Features**: Filters, search, charts, export to CSV
- **Data**: Live from MySQL (cached 30 seconds)

### MySQL Connection
- **Host**: `localhost`
- **Port**: `3307` (mapped from container 3306)
- **User**: `etl_user`
- **Password**: `etl_pass`
- **Database**: `employee_db`
- **Table**: `employees` (2,764 rows)

### MySQL Workbench (Recommended Settings)
Use a **new connection profile** in MySQL Workbench with these exact values:

- **Connection Method**: Standard TCP/IP
- **Hostname**: `127.0.0.1`
- **Port**: `3307`
- **Username**: `etl_user`
- **Password**: `etl_pass`
- **Default Schema**: `employee_db`

Notes:
- Do not use Airflow credentials for MySQL. Airflow login (`admin/admin`) is only for the Airflow web UI.
- If an old auto-saved Workbench profile fails, create a fresh one instead of reusing it.

Quick validation query in Workbench:

```sql
USE employee_db;
SELECT COUNT(*) AS total_rows FROM employees;
SELECT * FROM employees LIMIT 10;
```

---

## Data Schema

The `employees` table contains 16 columns:

| Column | Type | Notes |
|--------|------|-------|
| `id` | INT AUTO_INCREMENT PRIMARY KEY | Auto-generated |
| `education` | VARCHAR(50) | Education level |
| `joining_year` | INT | Year joined company |
| `city` | VARCHAR(100) | Employee city |
| `payment_tier` | INT | Salary tier (1-3) |
| `age` | INT | Employee age |
| `gender` | VARCHAR(10) | M/F |
| `ever_benched` | VARCHAR(5) | Y/N |
| `experience_in_current_domain` | INT | Years in domain |
| `leave_or_not` | INT | 0=Stay, 1=Leave |
| `salary` | DECIMAL(12,2) | Base salary |
| `bonus_percentage` | DECIMAL(5,4) | Bonus as decimal (0.05 = 5%) |
| `final_salary` | DECIMAL(12,2) | Calculated salary |
| `years_at_company` | INT | **[ADDED]** Years employed |
| `seniority` | VARCHAR(10) | **[ADDED]** Level (Junior/Senior) |
| `created_at` | TIMESTAMP | Record creation timestamp |

---

## ETL Pipeline Details

### Task Execution Flow
```
extract → transform → validate → load
   ↓          ↓           ↓        ↓
 4,653 → 2,764 rows  checks    MySQL
  rows     clean      pass    insert
```

| Task | Function | Input | Output |
|------|----------|-------|--------|
| **extract** | Read CSV file | `/data/employees.csv` (4,653 rows) | Raw data via XCom |
| **transform** | Clean & enrich data | Raw CSV rows | 2,764 valid rows with derived columns |
| **validate** | Quality checks | Transformed data | Passes all validations ✅ |
| **load** | Insert into MySQL | Validated rows | 2,764 records in DB |

### Transform Logic
- Deduplicates rows by email
- Calculates `final_salary = salary + (salary × bonus_percentage / 100)`
- Derives `years_at_company = joining_year - YEAR(now())`
- Derives `seniority = "Senior"` if experience ≥ 5 years, else `"Junior"`
- Removes rows with NULL values in critical fields

### Validation Rules
- No NULL values in: education, city, age, salary, bonus_percentage
- salary > 0
- final_salary ≥ salary
- payment_tier ∈ {1, 2, 3}

---

## Recent Fixes Applied

### ✅ Schema Corrections
- **Added** `years_at_company` (INT) column
- **Added** `seniority` (VARCHAR(10)) column
- **Fixed** `bonus_percentage` precision from DECIMAL(5,2) to DECIMAL(5,4)

### ✅ Connection Fixes
- Updated Streamlit DB config from Docker hostname (`mysql`) to localhost port (`localhost:3307`)
- Uses SQLAlchemy + PyMySQL for pandas compatibility

### ✅ Deprecation Fixes
- Replaced `mysql.connector` with SQLAlchemy engine
- Replaced all `use_container_width=True` with `width="stretch"` in Plotly charts
- All warnings eliminated ✅

---

## Stopping & Resetting

```bash
# Stop containers (keeps data)
docker compose down

# Full reset (removes all data volumes)
docker compose down -v

# View logs
docker compose logs -f airflow-scheduler   # DAG execution logs
docker compose logs -f streamlit           # Dashboard logs
```

---

## Configuration Changes

To customize credentials, edit `docker-compose.yml` and update all three locations:

| File | Location |
|------|----------|
| `docker-compose.yml` | `MYSQL_USER`, `MYSQL_PASSWORD` env vars |
| `dags/employee_etl_dag.py` | `DB_CONFIG` dict (lines 28-33) |
| `streamlit_app/app.py` | `DB_CONFIG` dict (lines 23-28) |

**Important**: All three must match exactly.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Port 8080/8501 already in use | Stop other projects or change ports in compose |
| MySQL connection refused | Ensure MySQL container is healthy: `docker compose ps` |
| MySQL Workbench says "Access denied" | Use MySQL user `etl_user` with port `3307`; do not use user `airflow` |
| MySQL Workbench error `mgt.clearMarks is not a function` | This is a Workbench client UI bug. Restart Workbench, create a new connection profile, and update Workbench to latest version |
| DAG not showing tasks | Reload Airflow UI (F5) or wait 30 seconds |
| Streamlit shows "No data found" | Trigger DAG in Airflow UI first |
| Deprecation warnings | Already fixed in current version ✅ |

### macOS: Reset MySQL Workbench Local State (for `mgt.clearMarks`)

If the error persists after restart and creating a new connection, reset Workbench local cache:

```bash
# 1) Quit MySQL Workbench first
osascript -e 'quit app "MySQLWorkbench"'

# 2) Backup Workbench data folder
mv "$HOME/Library/Application Support/MySQL/Workbench" \
  "$HOME/Library/Application Support/MySQL/Workbench.backup.$(date +%Y%m%d_%H%M%S)"

# 3) Reopen Workbench (it will recreate fresh state files)
open -a MySQLWorkbench
```

Then recreate the connection with:
- Host: `127.0.0.1`
- Port: `3307`
- User: `etl_user`
- Password: `etl_pass`
- Default schema: `employee_db`

---

## Dependencies

### Airflow (in container)
- Apache Airflow 2.9.1
- Python 3.12.3
- mysql-connector-python 8.3.0
- pandas 2.2.1

### Streamlit (in container)
- Streamlit 1.32.0
- pandas 2.2.1
- SQLAlchemy 2.0.23
- PyMySQL 1.1.0
- Plotly 5.20.0

### Supporting Services
- PostgreSQL 15 (Airflow metadata)
- MySQL 8.0 (Business data)

---

## Next Steps

1. ✅ **Verify DAG ran**: Check http://localhost:8080 → `employee_etl_pipeline` → all green
2. ✅ **View data**: Open http://localhost:8501 to interact with dashboard
3. ✅ **Export results**: Use "Download Filtered CSV" button in dashboard
4. 📊 **Extend pipeline**: Add more transforms or output destinations as needed

---

## Notes

- Each service logs to `/logs/` for debugging
- MySQL port mapped to `3307` to avoid conflicts with local MySQL installations
- Streamlit caches data for 30 seconds (configurable in `app.py` line 33)
- DAG scheduled to run daily at midnight UTC (configurable in `employee_etl_dag.py` line 233)

# Employee_ETL
