# Sample Super Store SQL Project

## Overview

This project contains SQL queries written against a Sample Super Store database. The script is intended to practise querying and exploring sales-related data using MySQL.

The SQL file is:

- `ASS.SS_STORE.PROJECT.sql`

## Database

The script creates and selects a database named `SSSTORE`:

```sql
CREATE DATABASE SSSTORE;
USE SSSTORE;
```

It then queries the following tables:

- `SAMPLESUPERSTORE`
- `SAMPLESUPERSTORE1`

**Important:** The supplied SQL file does not create these tables or insert the Sample Super Store data. The two tables must already exist in the `SSSTORE` database before running the queries. The script also does not include the table definitions or source dataset.

## Topics Covered

The queries in the script demonstrate:

- Selecting all columns and specific columns with `SELECT`
- Retrieving unique values with `DISTINCT`
- Filtering rows with `WHERE`
- Combining conditions with `AND` and `OR`
- Filtering with `IN`, `NOT IN`, `BETWEEN`, and `NOT BETWEEN`
- Checking `NULL` and non-`NULL` values
- Pattern matching with `LIKE` and `NOT LIKE`
- Aggregate functions such as `SUM`, `COUNT`, and `MAX`
- Grouping and filtering grouped results with `GROUP BY` and `HAVING`
- Sorting results with `ORDER BY`
- Subqueries, including comparisons using `ALL` and `ANY`
- Table joins: `NATURAL JOIN`, `LEFT JOIN`, and `RIGHT JOIN`
- Combining query results with `UNION`
- Checking related rows with `EXISTS`
- Limiting and offsetting results with `LIMIT` and `OFFSET`

## Columns Referenced

The queries refer to fields including:

- `POSTALNUMBER`
- `SHIP`
- `SEGMENT`
- `COUNTRY`
- `CITY`
- `STATE`
- `REGION`
- `QUANTITY`
- `CATEGORY`
- `FIRSTCATEGORY`
- `SALES`
- `DISCOUNT`
- `PROFIT`

The exact column names and data types must match the tables in your database.

## Requirements

- MySQL
- MySQL Workbench or another MySQL client
- The `SAMPLESUPERSTORE` and `SAMPLESUPERSTORE1` tables loaded into the `SSSTORE` database

## How to Run

1. Open MySQL Workbench and connect to your MySQL server.
2. Create or select the `SSSTORE` database.
3. Import or create the `SAMPLESUPERSTORE` and `SAMPLESUPERSTORE1` tables, including their data.
4. Open `ASS.SS_STORE.PROJECT.sql` in the SQL editor.
5. Execute the statements. You can run the full script or select and run individual queries.

The script starts with `CREATE DATABASE SSSTORE;` and `USE SSSTORE;`, followed by a table listing and the practice queries.

## Repository Structure

```text
Sample-Super-store/
├── ASS.SS_STORE.PROJECT.sql
└── README.md
```

## Notes

- This repository contains the SQL query script; the source data and table-creation statements are not included in the supplied project file.
- Some queries use both `SAMPLESUPERSTORE` and `SAMPLESUPERSTORE1`, so both tables are needed for those statements.
- Query results depend on the data loaded into the tables.
- The script includes practice queries and does not contain a documented business analysis or saved result set.

## Author

Harshith
