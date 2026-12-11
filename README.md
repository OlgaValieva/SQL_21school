# SQL Piscine — PostgreSQL Exercises

A collection of SQL exercises and team assignments from School 21, organized by topic. The exercises use relational datasets to practice querying, schema design and database behavior.

## Selected examples

Five starting points for reviewing the SQL code:

| Example | What it demonstrates |
| --- | --- |
| [Orders across related tables](02/src/ex06/day02_ex06.sql) | Joining people, orders, menus and pizzerias, with filtering and sorting. |
| [Materialized view](04/src/ex06/ay04_ex06.sql) | Defining a stored query result from several related tables. |
| [Functional index](05/src/ex02/day05_ex02.sql) | Indexing `UPPER(name)` and inspecting a query with `EXPLAIN ANALYZE`. Sequential scans are explicitly disabled in this exercise. |
| [Deadlock scenario](08/src/ex07/day08_ex07.sql) | A two-session transaction sequence that updates the same rows in opposite order. Follow the session labels; it is not a single-session script. |
| [Insert audit trigger](09/src/ex00/day09_ex00.sql) | A PL/pgSQL trigger function that records inserted rows in an audit table. |

These are educational examples. Read the corresponding module instructions and initialize its dataset before running them.

## Curriculum

| Module | Topic |
| --- | --- |
| [00](00) | Relational data model and basic SQL |
| [01](01) | Set operations and basic joins |
| [02](02) | Advanced joins and common table expressions |
| [03](03) | Data manipulation (INSERT, UPDATE, DELETE) |
| [04](04) | Views and materialized snapshots |
| [05](05) | Indexes and query performance |
| [06](06) | Extending a relational data model |
| [07](07) | Aggregation and analytical queries |
| [08](08) | Transactions and isolation levels |
| [09](09) | Database functions and procedural logic |
| [Team 00](Team_00-0) | Traveling Salesman Problem in SQL — assignment only; no solution included |
| [Team 01](Team_01-0) | Data warehouse and ETL exercises |

## Repository organization

Each module contains its assignment README. Exercise scripts are generally located under src/exNN; initial schemas and datasets are provided in materials where available.

## Running an example

Use a disposable local PostgreSQL database with the psql client. From the repository root:

```bash
createdb sql_piscine_demo
psql -v ON_ERROR_STOP=1 -d sql_piscine_demo -f 00/materials/model.sql
psql -v ON_ERROR_STOP=1 -d sql_piscine_demo -f 00/src/ex00/day00_ex00.sql
```

Read the relevant module instructions before running other scripts. Some exercises modify the schema or data, depend on earlier exercises, or require multiple database sessions. Reset or recreate the disposable database when necessary. Never execute these scripts against a production database.

## Status

Historical educational work, including team assignments. The module list describes curriculum coverage; it does not certify that every exercise is complete or that every script passes on a current PostgreSQL release. Original assignment documentation is retained.

`Team_00-0` contains the assignment description; its `src` directory has no solution scripts. Automated tests and CI are not included.
