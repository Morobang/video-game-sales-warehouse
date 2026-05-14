# 🎮 Video Game Sales Warehouse

A end-to-end SQL Server data warehouse project built on real video game sales data from Kaggle.  
Covers data ingestion, cleaning, dimensional modelling, and exploratory analysis — all in pure SQL.

---

## 🏗️ Project Architecture

This project follows the **Medallion Architecture** with three layers:

```
┌─────────────────┐     ┌──────────────────────────────────────────────┐     ┌─────────────┐
│                 │     │              SQL Server                      │     │             │
│  DATA SOURCES   │     │  ┌──────────┐  ┌──────────┐  ┌───────────┐   │     │   CONSUME   │
│                 │     │  │          │  │          │  │           │   │     │             │
│  vg_sales_2024  │───▶│  │  BRONZE  │─▶│  SILVER  │─▶│   GOLD    │  │────▶│  SQL EDA    │
│  vg_sales_2020  │     │  │          │  │          │  │           │   │     │  Power BI   │
│                 │     │  └──────────┘  └──────────┘  └───────────┘   │     │             │
└─────────────────┘     └──────────────────────────────────────────────┘     └─────────────┘
```

| Layer | Purpose | Object type | Transformation |
|-------|---------|-------------|----------------|
| **Bronze** | Raw data loaded as-is from CSVs | Tables | None — data kept exactly as source |
| **Silver** | Cleaned, standardised, joined | Tables | Nulls handled, types fixed, sources merged |
| **Gold** | Business-ready star schema | Views | Dimensional model optimised for queries |

---

## 📖 Project Overview

### What this project covers

- **Data Architecture** — Medallion Architecture (Bronze / Silver / Gold) on SQL Server
- **ETL Pipelines** — Stored procedures to load and transform data through each layer
- **Data Modelling** — Star schema with fact and dimension tables
- **Data Quality** — Checks and validation at each layer transition
- **Analytics & EDA** — SQL-based analysis answering 10 real business questions

### What you will learn from this project

- How to design a data warehouse from scratch using SQL Server
- How to build ETL stored procedures that move data between layers
- How to model data into a star schema (facts vs dimensions)
- How to write analytical SQL using window functions, CTEs, and aggregations
- How to structure a professional data engineering repository

---

## 📂 Repository Structure

```
video-game-sales-warehouse/
│
├── datasets/                          # Source CSV files (not committed — download from Kaggle)
│   ├── vg_sales_2024.csv
│   └── vg_sales_2020.csv
│
├── docs/                              # Project documentation
│   ├── architecture.md                # Detailed architecture decisions
│   ├── naming_conventions.md          # Naming rules for tables, columns, procedures
│   └── data_catalog.md                # Field descriptions for every table
│
├── scripts/                           # All SQL scripts
│   ├── bronze/
│   │   └── 01_bronze_create_and_load.sql     # Create raw tables + load stored procedure
│   ├── silver/
│   │   └── 02_silver_clean_and_transform.sql # Cleaning + transformation stored procedure
│   └── gold/
│       ├── 03_gold_dim_game.sql              # Game dimension view
│       ├── 04_gold_dim_platform.sql          # Platform dimension view
│       └── 05_gold_fact_sales.sql            # Sales fact view + EDA queries
│
├── tests/
│   └── quality_checks.sql             # Data quality assertions at each layer
│
├── README.md
└── .gitignore
```

---

## 🗂️ Data Sources

Both datasets are scraped from [vgchartz.com](https://www.vgchartz.com) and available free on Kaggle.

| Dataset | Records | Key fields | Link |
|---------|---------|------------|------|
| Video Game Sales 2024 | 64,000+ | title, console, genre, publisher, developer, critic_score, regional sales | [Kaggle ↗](https://www.kaggle.com/datasets/asaniczka/video-game-sales-2024) |
| Video Game Sales 2020 | ~55,000 | everything above + vg_score, user_score, total_shipped | [Kaggle ↗](https://www.kaggle.com/datasets/baynebrannen/video-game-sales-2020) |

> **Note:** CSV files are not committed to this repo. Download them from the links above and place them in the `datasets/` folder before running the scripts.

---

## 🚀 How to Run This Project

### Prerequisites
- SQL Server (Express edition is free and works perfectly)
- SQL Server Management Studio (SSMS)
- Both CSV files downloaded into the `datasets/` folder

### Run order

Execute each script in SSMS in this exact order:

```sql
-- 1. Create the database and Bronze layer tables, then load raw data
-- Open and run: scripts/bronze/01_bronze_create_and_load.sql

-- 2. Clean and transform data into the Silver layer
-- Open and run: scripts/silver/02_silver_clean_and_transform.sql

-- 3. Create Gold layer dimension and fact views
-- Open and run: scripts/gold/03_gold_dim_game.sql
-- Open and run: scripts/gold/04_gold_dim_platform.sql
-- Open and run: scripts/gold/05_gold_fact_sales.sql

-- 4. Run quality checks to validate each layer
-- Open and run: tests/quality_checks.sql

-- 5. Run EDA queries (included at the bottom of 05_gold_fact_sales.sql)
```

---

## 📊 Project Phases

### Phase 1 — Build the Data Warehouse

**Phase 1a: Bronze layer**
Load both CSVs into SQL Server exactly as-is. No cleaning, no transformations. The goal is to preserve the raw source data so we always have a reference point.

**Phase 1b: Silver layer**
Clean and standardise the raw data:
- Handle NULL values in critical columns
- Fix data types (dates stored as strings, scores stored as text)
- Standardise genre and console names (inconsistent casing and abbreviations)
- Join the two source tables on title + console to enrich with user scores

**Phase 1c: Gold layer**
Model the clean data into a star schema:
- `dim_game` — one row per unique game title with genre, publisher, developer
- `dim_platform` — one row per unique console/platform
- `fact_sales` — one row per game per platform with all sales figures and scores

### Phase 2 — Exploratory Data Analysis

Answer 10 real business questions using SQL against the Gold layer:

1. Which platform generated the most total global sales?
2. Which genre has the highest average critic score?
3. How have global sales trended year over year?
4. Which publishers dominate each region (NA, JP, PAL)?
5. Do games with higher critic scores actually sell more?
6. Which games are outliers — low scores but huge sales?
7. What is the best-selling game per genre?
8. How does Japan's market differ from North America's?
9. Which developers produce the most consistent quality?
10. What does the sales distribution look like — a few blockbusters or a long tail?

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| SQL Server Express | Database engine (free) |
| SSMS | Query editor and database management |
| T-SQL | All ETL, modelling, and analysis logic |
| GitHub | Version control and portfolio showcase |

---

## 📋 Naming Conventions

See `docs/naming_conventions.md` for the full guide. Summary:

| Object | Convention | Example |
|--------|-----------|---------|
| Tables | `layer_description` | `bronze_games`, `silver_games` |
| Views | `dim_` or `fact_` | `dim_game`, `fact_sales` |
| Stored procedures | `usp_Layer_Action` | `usp_Bronze_LoadGames` |
| Columns | `snake_case` | `total_sales`, `release_year` |
| Primary keys | `pk_tablename` | `pk_silver_games` |

---

## 👤 Author

**Morobang Tshigidimisa**  
Data Engineer | Pretoria, South Africa  
[GitHub](https://github.com/Morobang) · [LinkedIn](https://linkedin.com/in/YOUR-PROFILE)

---

## 📄 License

This project is licensed under the MIT License.  
Dataset credit: [asaniczka](https://www.kaggle.com/datasets/asaniczka/video-game-sales-2024) and [baynebrannen](https://www.kaggle.com/datasets/baynebrannen/video-game-sales-2020) on Kaggle.