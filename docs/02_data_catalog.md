# Data Catalog

This document describes every table and column in the warehouse.  
One source of truth for what every field means, where it came from, and how it was transformed.

---

## How to read this document

Each table section contains:
- **Purpose** — what this table represents and why it exists
- **One row = ?** — what a single row in this table means
- **Source** — where the data came from
- **Columns** — every field with its type, whether it can be null, and what it means

---

## Layer 1 — Bronze

Bronze tables store raw data exactly as it came from the CSV files.  
No cleaning. No transformations. If the source has a NULL, Bronze has a NULL.  
If the source has "action" in lowercase and "Action" in titlecase in different rows — both are kept as-is.

The purpose of Bronze is to always have a safe copy of the original data to refer back to.

---

### `bronze_games_2024`

**Purpose:** Raw video game sales data scraped from vgchartz.com as of 2024.  
**One row = ?** One game on one specific platform (e.g. GTA V on PS3 is one row, GTA V on PS4 is another row).  
**Source:** `vg_sales_2024.csv` from Kaggle (asaniczka)  
**Loaded by:** `usp_Bronze_LoadGames`

| Column | Data type | Nullable | Description |
|--------|-----------|----------|-------------|
| `bronze_id` | INT IDENTITY | No | Surrogate primary key added on load — not in source CSV |
| `img` | NVARCHAR(500) | Yes | URL path to box art image on vgchartz.com — not used in analysis |
| `title` | NVARCHAR(300) | Yes | Game title as it appears on vgchartz |
| `console` | NVARCHAR(50) | Yes | Platform abbreviation (e.g. PS3, XOne, PC) |
| `genre` | NVARCHAR(100) | Yes | Game genre as categorised by vgchartz |
| `publisher` | NVARCHAR(200) | Yes | Company that published the game |
| `developer` | NVARCHAR(200) | Yes | Studio that developed the game |
| `critic_score` | NVARCHAR(10) | Yes | Metacritic score out of 10 — stored as text in source, may contain 'N/A' |
| `total_sales` | NVARCHAR(20) | Yes | Global sales in millions — stored as text in source |
| `na_sales` | NVARCHAR(20) | Yes | North American sales in millions — stored as text in source |
| `jp_sales` | NVARCHAR(20) | Yes | Japanese sales in millions — stored as text in source |
| `pal_sales` | NVARCHAR(20) | Yes | European/PAL region sales in millions — stored as text in source |
| `other_sales` | NVARCHAR(20) | Yes | Rest of world sales in millions — stored as text in source |
| `release_date` | NVARCHAR(20) | Yes | Release date as text — format varies (YYYY/MM/DD, YYYY, NULL) |
| `last_update` | NVARCHAR(20) | Yes | Date record was last updated on vgchartz — often NULL |
| `load_date` | DATETIME2 | No | Timestamp of when this row was loaded into Bronze — added on load |

> **Note on sales columns:** All numeric fields from the CSV are loaded as NVARCHAR in Bronze
> because the source contains mixed values ('N/A', empty strings, and numbers).
> Type conversion happens in Silver, not here.

---

### `bronze_games_2020`

**Purpose:** Raw video game sales data scraped from vgchartz.com as of 2020.  
**One row = ?** One game on one specific platform — same grain as `bronze_games_2024`.  
**Source:** `vg_sales_2020.csv` from Kaggle (baynebrannen)  
**Loaded by:** `usp_Bronze_LoadGames`

| Column | Data type | Nullable | Description |
|--------|-----------|----------|-------------|
| `bronze_id` | INT IDENTITY | No | Surrogate primary key added on load |
| `img` | NVARCHAR(500) | Yes | URL path to box art — not used in analysis |
| `title` | NVARCHAR(300) | Yes | Game title |
| `console` | NVARCHAR(50) | Yes | Platform abbreviation |
| `genre` | NVARCHAR(100) | Yes | Game genre |
| `publisher` | NVARCHAR(200) | Yes | Publisher name |
| `developer` | NVARCHAR(200) | Yes | Developer studio name |
| `vg_score` | NVARCHAR(10) | Yes | VGChartz own score out of 10 — only in this dataset |
| `critic_score` | NVARCHAR(10) | Yes | Metacritic score out of 10 — stored as text |
| `user_score` | NVARCHAR(10) | Yes | Metacritic user score out of 10 — only in this dataset |
| `total_shipped` | NVARCHAR(20) | Yes | Total units shipped (differs from sold) — only in this dataset |
| `total_sales` | NVARCHAR(20) | Yes | Global sales in millions |
| `na_sales` | NVARCHAR(20) | Yes | North American sales in millions |
| `jp_sales` | NVARCHAR(20) | Yes | Japanese sales in millions |
| `pal_sales` | NVARCHAR(20) | Yes | European/PAL region sales in millions |
| `other_sales` | NVARCHAR(20) | Yes | Rest of world sales in millions |
| `release_date` | NVARCHAR(20) | Yes | Release date as text |
| `last_update` | NVARCHAR(20) | Yes | Date record was last updated on vgchartz |
| `load_date` | DATETIME2 | No | Timestamp of when this row was loaded into Bronze |

---

## Layer 2 — Silver

Silver combines and cleans the two Bronze tables into one unified table.  
Data types are fixed. NULLs are handled. Inconsistencies are standardised.  
The 2020 dataset enriches the 2024 dataset with `user_score`, `vg_score`, and `total_shipped`.

---

### `silver_games`

**Purpose:** Cleaned, standardised, and enriched game data ready for dimensional modelling.  
**One row = ?** One game on one specific platform — same grain as Bronze, but clean.  
**Source:** Built from `bronze_games_2024` LEFT JOINed with `bronze_games_2020` on title + console.  
**Built by:** `usp_Silver_TransformGames`

| Column | Data type | Nullable | Description | Transformation from Bronze |
|--------|-----------|----------|-------------|---------------------------|
| `silver_id` | INT IDENTITY | No | Surrogate primary key | Added in Silver |
| `game_title` | NVARCHAR(300) | No | Cleaned game title | TRIM() applied, NULLs excluded |
| `platform_name` | NVARCHAR(50) | No | Cleaned platform name | TRIM() + UPPER() applied |
| `genre` | NVARCHAR(100) | Yes | Standardised genre | TRIM() + UPPER() first letter |
| `publisher` | NVARCHAR(200) | Yes | Publisher name cleaned | TRIM() applied |
| `developer` | NVARCHAR(200) | Yes | Developer name cleaned | TRIM() applied |
| `critic_score` | DECIMAL(4,2) | Yes | Metacritic score 0–10 | Cast from NVARCHAR, 'N/A' → NULL |
| `user_score` | DECIMAL(4,2) | Yes | User score 0–10 | From 2020 dataset, 'N/A' → NULL |
| `vg_score` | DECIMAL(4,2) | Yes | VGChartz score 0–10 | From 2020 dataset, 'N/A' → NULL |
| `total_sales` | DECIMAL(10,2) | Yes | Global sales in millions | Cast from NVARCHAR, non-numeric → NULL |
| `na_sales` | DECIMAL(10,2) | Yes | North America sales in millions | Cast from NVARCHAR, non-numeric → NULL |
| `jp_sales` | DECIMAL(10,2) | Yes | Japan sales in millions | Cast from NVARCHAR, non-numeric → NULL |
| `pal_sales` | DECIMAL(10,2) | Yes | Europe/PAL sales in millions | Cast from NVARCHAR, non-numeric → NULL |
| `other_sales` | DECIMAL(10,2) | Yes | Rest of world sales in millions | Cast from NVARCHAR, non-numeric → NULL |
| `total_shipped` | DECIMAL(10,2) | Yes | Units shipped in millions | From 2020 dataset, non-numeric → NULL |
| `release_date` | DATE | Yes | Actual date of release | Parsed from string, invalid dates → NULL |
| `release_year` | INT | Yes | Year extracted from release_date | YEAR(release_date), NULL if date is NULL |
| `source_2024` | BIT | No | Was this row found in 2024 dataset? | 1 = yes, 0 = no |
| `source_2020` | BIT | No | Was this row found in 2020 dataset? | 1 = yes, 0 = no |
| `load_date` | DATETIME2 | No | When this row was loaded into Silver | SYSUTCDATETIME() on load |

---

## Layer 3 — Gold

Gold layer objects are **views**, not tables. They read from Silver and present
business-ready data in a star schema format. No data is physically stored here —
the views compute results at query time.

---

### `dim_game`

**Purpose:** One row per unique game title with its descriptive attributes.  
**One row = ?** One unique game title (not per platform — platform lives in dim_platform).  
**Source:** Built from `silver_games` — deduplicated on `game_title`.

| Column | Data type | Nullable | Description |
|--------|-----------|----------|-------------|
| `game_id` | INT | No | Surrogate key — ROW_NUMBER() over game_title |
| `game_title` | NVARCHAR(300) | No | Unique game title |
| `genre` | NVARCHAR(100) | Yes | Game genre |
| `publisher` | NVARCHAR(200) | Yes | Publisher |
| `developer` | NVARCHAR(200) | Yes | Developer studio |
| `release_year` | INT | Yes | Year of first release across any platform |

---

### `dim_platform`

**Purpose:** One row per unique platform/console.  
**One row = ?** One platform (e.g. PS4, Xbox One, PC).  
**Source:** Built from `silver_games` — deduplicated on `platform_name`.

| Column | Data type | Nullable | Description |
|--------|-----------|----------|-------------|
| `platform_id` | INT | No | Surrogate key — ROW_NUMBER() over platform_name |
| `platform_name` | NVARCHAR(50) | No | Platform abbreviation (e.g. PS4, XOne, PC) |
| `platform_type` | NVARCHAR(50) | Yes | Console family (PlayStation, Xbox, Nintendo, PC, Handheld) — derived |
| `platform_maker` | NVARCHAR(100) | Yes | Hardware manufacturer (Sony, Microsoft, Nintendo, PC) — derived |

---

### `fact_sales`

**Purpose:** All measurable facts about game sales and scores at the game + platform level.  
**One row = ?** One game on one specific platform — this is the most granular level of sales data.  
**Source:** Built from `silver_games` joined to `dim_game` and `dim_platform`.

| Column | Data type | Nullable | Description |
|--------|-----------|----------|-------------|
| `fact_id` | INT | No | Surrogate key |
| `game_id` | INT | No | Foreign key → dim_game |
| `platform_id` | INT | No | Foreign key → dim_platform |
| `release_year` | INT | Yes | Year of release for this platform version |
| `critic_score` | DECIMAL(4,2) | Yes | Metacritic critic score out of 10 |
| `user_score` | DECIMAL(4,2) | Yes | Metacritic user score out of 10 |
| `vg_score` | DECIMAL(4,2) | Yes | VGChartz score out of 10 |
| `total_sales` | DECIMAL(10,2) | Yes | Global sales in millions |
| `na_sales` | DECIMAL(10,2) | Yes | North America sales in millions |
| `jp_sales` | DECIMAL(10,2) | Yes | Japan sales in millions |
| `pal_sales` | DECIMAL(10,2) | Yes | Europe/PAL region sales in millions |
| `other_sales` | DECIMAL(10,2) | Yes | Rest of world sales in millions |
| `total_shipped` | DECIMAL(10,2) | Yes | Total units shipped in millions |

---

## Key Design Decisions

| Decision | Choice | Reason |
|----------|--------|--------|
| Bronze numeric columns stored as NVARCHAR | Yes | Source data contains mixed values — safer to cast in Silver |
| Grain of fact_sales | Game + Platform | Matches source data grain — one CSV row = one game on one platform |
| dim_game deduplication | Keep first occurrence by release_year | Avoids duplicates when same game appears on multiple platforms |
| NULL handling for scores | Keep as NULL | Do not default to 0 — 0 is a valid score, NULL means unknown |
| NULL handling for sales | Keep as NULL | Same reason — 0 sales is different from unknown sales |
| release_date → release_year | Extract year only | Most analysis is year-level — full date has too many NULLs to be useful |
| source_2024 / source_2020 flags | Added in Silver | Allows downstream analysis to filter by data source if needed |