# Naming Conventions

This document defines the naming rules for every object in this project.  
Consistent naming means anyone can open a file and instantly understand what it does.

---

## General Rules

- All names use **snake_case** — lowercase words separated by underscores
- No spaces, no camelCase, no PascalCase anywhere except stored procedure names
- Names should be descriptive — someone should understand what an object is without opening it
- Abbreviations only when the full word is excessive (e.g. `pct` for percentage, `qty` for quantity)

---

## Database

| Object | Convention | Example |
|--------|-----------|---------|
| Database | PascalCase, descriptive | `VideoGameWarehouse` |
| Schema | layer name, lowercase | `bronze`, `silver`, `gold` |

---

## Tables

Tables are prefixed with their layer so you always know where in the pipeline a table lives.

| Layer | Prefix | Example |
|-------|--------|---------|
| Bronze | `bronze_` | `bronze_games_2024`, `bronze_games_2020` |
| Silver | `silver_` | `silver_games` |
| Gold (dims) | `dim_` | `dim_game`, `dim_platform` |
| Gold (facts) | `fact_` | `fact_sales` |

---

## Columns

| Rule | Good | Bad |
|------|------|-----|
| snake_case | `total_sales` | `TotalSales`, `totalsales` |
| No prefixes | `title` | `tbl_title`, `game_title` |
| Descriptive | `release_year` | `yr`, `ry` |
| Booleans use `is_` | `is_active` | `active`, `flag` |
| Dates use `_date` or `_year` | `release_date` | `date`, `when` |
| Foreign keys match PK name | `game_id` references `game_id` | `fk_game` |

---

## Stored Procedures

Stored procedures use PascalCase with a `usp_` prefix, then Layer, then Action.

```
usp_Layer_Action

Examples:
  usp_Bronze_LoadGames
  usp_Silver_TransformGames
  usp_Gold_RefreshViews
```

---

## Views (Gold Layer)

Gold layer views use the dimensional modelling convention directly — no extra prefixes.

```
dim_objectname    -- dimension tables
fact_objectname   -- fact tables

Examples:
  dim_game
  dim_platform
  dim_publisher
  fact_sales
```

---

## SQL Files

Files are numbered so the run order is obvious without reading the README.

```
01_bronze_create_and_load.sql
02_silver_clean_and_transform.sql
03_gold_dim_game.sql
04_gold_dim_platform.sql
05_gold_fact_sales.sql
```

---

## Columns by Layer

### Bronze — keep source column names exactly as they came from the CSV
No renaming in Bronze. The point is to preserve the raw source.

```
Source CSV column    →    Bronze column
title                →    title
console              →    console
critic_score         →    critic_score
```

### Silver — standardise to snake_case, rename for clarity
```
Bronze column        →    Silver column
title                →    game_title
console              →    platform_name
critic_score         →    critic_score        (keep if already clean)
release_date         →    release_date        (fix type to DATE)
```

### Gold — business-friendly names, match dimensional model conventions
```
Silver column        →    Gold column
game_title           →    game_title
platform_name        →    platform_name
total_sales          →    total_sales_millions
critic_score         →    critic_score
```

---

## What NOT to do

- Do not use reserved SQL words as column names (`date`, `name`, `value`, `type`)
- Do not use ambiguous names (`data`, `info`, `record`, `entry`)
- Do not mix conventions in the same layer (some snake_case, some camelCase)
- Do not prefix columns with the table name (`games_title` in the `games` table)