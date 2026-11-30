# Healthcare Data Warehouse & BI System

An end-to-end Data Warehousing and Business Intelligence (DWBI) solution for hospital management and clinical/pharmacy analytics.

Built to consolidate fragmented hospital operational records across departments into a centralized staging layer, a snowflake enterprise warehouse, departmental star-schema data marts, an SSAS multidimensional OLAP cube, and interactive Power BI dashboards.

## Dashboard Overview

### 1. Hospital Executive Summary
High-level KPIs and operational overview tracking **637 total patients**, **999 total treatments**, **355.20 days average treatment duration**, **$1.95M total medication cost**, and **2K total medication quantity**, alongside treatment response split (`Y` vs. `N`), workload by clinical role (`DOCTOR` vs. `NURSE`), and medication quantity/count share across pharmaceutical companies.

![Hospital Executive Summary](docs/executive-summary.png)

### 2. Trend Analysis
Time-series and supplier comparison visuals tracking year-over-year treatment volume and duration trends (`2017` to `2018`), with medication filtering (`Med_Name`) and comparison of total medication cost and unit price across pharmaceutical manufacturers.

![Trend Analysis](docs/trend-analysis.png)

### 3. Interactive Analysis
Self-service exploration view with slicers for `Gender`, `Role_Name`, `Room_Type`, `Start_Year`, `City_Name`, and `CompanyName`, paired with a monthly treatment breakdown and a matrix table comparing total treatments and average treatment duration across clinical roles and room types.

![Interactive Analysis](docs/interactive-analysis.png)

## Tech Stack

| Layer | Technologies / Tools |
| :--- | :--- |
| Database & Storage | Microsoft SQL Server, SSMS |
| ETL & Warehousing | T-SQL, SSIS, Snowflake Schema, Star-Schema Data Marts |
| OLAP & Modeling | SSAS (Multidimensional OLAP), Visual Studio |
| BI & Visualization | Microsoft Power BI |

## Project Structure

```text
2026-DS-70_Assignment/
├── Data Sources/               # Raw operational files (.xlsx, .csv, .txt)
├── Queries/                    # T-SQL scripts for warehouse, marts, and ETL
├── HospitalOLAP.cube           # SSAS Multidimensional OLAP cube
├── Hospital Analysis.pbix      # Power BI interactive report
├── docs/                       # Dashboard screenshots for documentation
├── .gitignore                  # Ignored backups and local/build artifacts
├── README.md                   # Project documentation
└── 2026-DS-70_Final_Report.pdf # Full academic report and recommendations