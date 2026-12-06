---
title: "Data Warehouses: What They Are For and How They Differ from Databases"
date: 2026-12-06
draft: true
description: "What a data warehouse is and why it exists: OLTP versus OLAP workloads, row versus column storage, compression and separated storage and compute, star schemas and slowly changing dimensions, ETL versus ELT, data lakes and lakehouses, and when you actually need one."
summary: "Your shop database answers 'what is in order 4711?' in a millisecond and 'what did we sell per category per month for three years?' in several painful minutes. A data warehouse is built for the second question. Here is how it differs from a normal database, and when you need one."
tags: ["data warehouse", "databases", "sql", "analytics", "olap", "data engineering"]
---

Picture a small online shop running on PostgreSQL. The database does its job well: a customer places an order, a few rows are inserted, the transaction commits, and the page loads in a few milliseconds. Then someone from finance asks for revenue per product category per month over the last three years, compared with the year before. An engineer writes the query, runs it against production, and for the next four minutes checkout gets slow because the server is busy scanning every order the shop has ever taken.

Both questions are SQL, both run against the same data, yet they put almost opposite demands on a system. A **data warehouse** is a database built for the second kind of question. This post covers what that means in practice: how the two workloads differ, why a warehouse stores data differently, how its data is modelled, how data gets into it, and when you need one at all.

## Two kinds of workload: OLTP and OLAP

The industry names for the two kinds of question are **OLTP** (online transaction processing) and **OLAP** (online analytical processing).

| | OLTP (operational database) | OLAP (data warehouse) |
|---|---|---|
| Typical question | "Show order 4711", "decrement stock for item 10" | "Revenue per category per month since 2023" |
| Rows touched per query | A handful, found through an index | Millions or billions, scanned |
| Columns touched | Usually all columns of a few rows | A few columns of many rows |
| Writes | Many small inserts and updates, all day | Big batch loads, rarely updates |
| Concurrency | Thousands of short transactions | A few dozen long queries |
| What matters | Latency, correctness, no lost updates | Throughput, scan speed |
| Data | Current state | History, often years of it |
| Users | The application | Analysts, dashboards, data scientists |

An OLTP database such as PostgreSQL, MySQL or SQL Server is designed around the left column. It keeps data **normalised** so that every fact lives in exactly one place and an update can't leave two copies out of sync. It uses B-tree indexes to jump straight to the few rows a query needs. It uses locks or multi-version concurrency control so that two customers can't both buy the last kettlebell.

None of this helps the finance query. It touches every order, so no index can narrow it down. It needs four or five columns out of dozens. It joins half a dozen normalised tables to rebuild information that was split apart on purpose. And while it runs, it competes with checkout for the same CPU, memory and disk.

## What a data warehouse is

The idea is older than most of the technology now used for it. In 1988, Barry Devlin and Paul Murphy at IBM described a "business data warehouse": one place where data from many operational systems is collected and cleaned once, so that every report doesn't have to gather it again from scratch.[^1] Bill Inmon popularised the term in *Building the Data Warehouse* (1992) and described warehouse data as:[^2]

- **Subject-oriented**: organised around business subjects such as customers, products and sales, not around the applications that produced the data.
- **Integrated**: the CRM's `customer_no`, the shop's `user_id` and the billing system's `account` are reconciled into one customer, with one encoding for countries, currencies and dates.
- **Time-variant**: it keeps history. The shop database knows a customer's *current* address; the warehouse knows where they lived when each order was placed.
- **Non-volatile**: data is loaded and then read, not edited in place.

So a warehouse is not only a technology but also a role: the place where the company keeps its integrated, historical record for analysis. In practice, though, the word also names a class of database engines built for that role: Snowflake, Google BigQuery, Amazon Redshift, Azure Synapse, ClickHouse, Teradata and others. The next sections are about what makes those engines different.

## Why the engine is different

### Rows versus columns

A traditional database stores a table **row by row**. All fields of order 4711 sit next to each other on the same disk page. That is ideal for OLTP: reading or writing one order is a single page access.

For analytics it is wasteful. Say `fact_sales` has 50 columns and the finance query needs three of them. With row storage, the engine reads every page of the table and throws away 47 of every 50 values it read. A **column store** keeps each column in its own contiguous chunk instead. The same query reads only the three columns it needs, roughly 6 % of the data, before any other optimisation.

The C-Store paper from 2005, by Stonebraker and colleagues, made the case that this layout is far faster for read-heavy analytical workloads,[^3] and almost every modern warehouse is columnar today. The trade-off goes the other way for OLTP: inserting one row into a column store means touching 50 separate column chunks, which is why warehouses prefer data in large batches.

### Compression

Values in one column look alike: the `country` column holds the same few dozen strings over and over, and `order_date` increases almost monotonically. Column stores take advantage of this with dictionary encoding, run-length encoding and delta encoding, and data commonly shrinks several times over. Less data on disk means less data to read, so compression makes queries faster, not just storage cheaper. Many engines can even run filters directly on the compressed values.

### Vectorised and parallel execution

Warehouse engines process a column in batches of thousands of values at a time, which suits modern CPUs and their SIMD instructions, instead of interpreting one row at a time. They also split a query across many cores and many machines (**massively parallel processing**, MPP): each node scans its share of the data, computes partial sums, and the results are merged.

Google's Dremel paper from 2010 described how to run interactive SQL over trillions of rows this way, by fanning a query out over a tree of thousands of servers.[^4] Dremel is the engine behind BigQuery.

### Storage separated from compute

Older warehouse appliances bundled disks and CPUs in one box: more data meant buying more boxes, even if you didn't need more CPU. The cloud warehouses of the 2010s split the two. Snowflake's architecture, described in its 2016 SIGMOD paper, stores all table data in object storage (Amazon S3) and starts independent compute clusters, "virtual warehouses", on demand.[^5] BigQuery goes further and hides the clusters entirely: you submit SQL and pay for the bytes scanned or for reserved capacity.[^6]

This changes the economics. Storage is cheap and grows without limit. Compute can be scaled up for the monthly close and down to zero at night. The finance team and the data science team can each get their own cluster on the same data, so a heavy machine-learning job doesn't slow down the morning dashboards.

### What warehouses give up

These choices have costs, and the costs are the reason you shouldn't run a shop on a warehouse:

- **Single-row operations are slow.** Looking up or updating one row means touching many column files, often in object storage. A query that returns one order can take hundreds of milliseconds instead of one.
- **Small, frequent writes hurt.** Thousands of single-row inserts per second, the bread and butter of OLTP, are an anti-pattern. Warehouses want batches or streams that they buffer into large files.
- **Constraints are often decorative.** Snowflake and BigQuery accept primary and foreign key declarations but don't enforce most of them. Duplicates are your problem.
- **Transactions are coarser.** You get atomic loads and statements, but not the fine-grained, highly concurrent row locking that an order system relies on.
- **Billing follows scans.** On a pay-per-byte system, a careless `SELECT *` over a large table costs real money.

## Modelling: from normalised tables to star schemas

The shop database is normalised. An order line lives in `order_items`, which points to `orders`, which points to `customers`. Products and their categories live in yet more tables. That design protects writes, and the transactional query stays simple because it only needs a few rows:

```sql
SELECT p.name, oi.quantity, p.price
FROM order_items oi
JOIN products p ON p.id = oi.product_id
WHERE oi.order_id = 100;
```

Warehouses are usually modelled differently, most often with Ralph Kimball's **dimensional model**.[^7] Data is split into two kinds of tables:

- **Fact tables** record measurable events: one row per sale, click or payment, holding numbers you add up (`quantity`, `revenue`) and keys pointing to the context.
- **Dimension tables** describe that context: who, what, when, where. They are wide, denormalised and full of attributes you filter and group by.

Laid out with the fact table in the middle and the dimensions around it, the diagram looks like a star, hence **star schema**:

```sql
CREATE TABLE dim_date (
  date_key  INTEGER PRIMARY KEY,   -- e.g. 20261103
  full_date DATE,
  year      INTEGER,
  month     INTEGER,
  weekday   TEXT
);

CREATE TABLE dim_product (
  product_key INTEGER PRIMARY KEY,
  product_id  INTEGER,             -- id in the shop database
  name        TEXT,
  category    TEXT
);

CREATE TABLE dim_customer (
  customer_key INTEGER PRIMARY KEY,
  customer_id  INTEGER,
  name         TEXT,
  city         TEXT,
  valid_from   DATE,
  valid_to     DATE,               -- '9999-12-31' for the current row
  is_current   BOOLEAN
);

CREATE TABLE fact_sales (
  date_key     INTEGER REFERENCES dim_date(date_key),
  product_key  INTEGER REFERENCES dim_product(product_key),
  customer_key INTEGER REFERENCES dim_customer(customer_key),
  order_id     INTEGER,
  quantity     INTEGER,
  revenue      NUMERIC
);
```

The finance question now becomes one predictable pattern: scan the fact table, join a few small dimensions, group and sum.

```sql
SELECT d.year, d.month, p.category, SUM(f.revenue) AS revenue
FROM fact_sales f
JOIN dim_date    d ON d.date_key    = f.date_key
JOIN dim_product p ON p.product_key = f.product_key
GROUP BY d.year, d.month, p.category
ORDER BY d.year, d.month, p.category;
```

Analysts and BI tools find this easy to work with, and engines optimise it well because the fact table is huge and the dimensions are small. Notice also what the model contains that the shop database doesn't: `revenue` is stored as it was at the time of sale, so a later price change doesn't rewrite history.

### Keeping history: slowly changing dimensions

Look at `dim_customer` again. It has `valid_from`, `valid_to` and a **surrogate key** `customer_key`, separate from the shop's `customer_id`. That is a **type 2 slowly changing dimension**. When customer Ada moves from Berlin to Munich, the shop database overwrites her city. The warehouse instead closes her old row and adds a new one:

| customer_key | customer_id | name | city | valid_from | valid_to | is_current |
|---|---|---|---|---|---|---|
| 1 | 1 | Ada | Berlin | 2025-01-01 | 2026-11-15 | false |
| 3 | 1 | Ada | Munich | 2026-11-15 | 9999-12-31 | true |

Sales before the move point to key 1, later sales to key 3. "Revenue per city" then attributes each sale to the city the customer lived in at the time, which is usually what the business means:

```sql
SELECT c.city, SUM(f.revenue) AS revenue
FROM fact_sales f
JOIN dim_customer c ON c.customer_key = f.customer_key
GROUP BY c.city
ORDER BY c.city;
```

The operational database can't answer this question at all, because it no longer knows Ada ever lived in Berlin. That is Inmon's "time-variant" in practice, and one of the main reasons to keep a warehouse even when the operational database could handle the query load.

## Getting data in: ETL and ELT

A warehouse doesn't produce data; it collects it. Data is copied from the shop database, the CRM, the payment provider, the ad platforms and whatever else the company runs. There are two classic orderings:

- **ETL (extract, transform, load)**: data is pulled from the sources, cleaned and reshaped on a separate server, and only the finished tables are loaded. This was the norm when warehouse compute was expensive and fixed.
- **ELT (extract, load, transform)**: raw data is loaded first, more or less as it came, and transformed *inside* the warehouse with SQL. With cheap, elastic warehouse compute this became the default. It also keeps the raw data around, so you can rebuild a table when the business logic changes. Tools like dbt organise those SQL transformations as version-controlled, tested models.

Extraction itself can be a nightly full dump, an incremental query on `updated_at`, or **change data capture** (CDC), which reads the database's transaction log (PostgreSQL's WAL, MySQL's binlog) and streams every insert, update and delete. CDC puts the least load on the source and gets data into the warehouse within seconds to minutes. Whichever way you choose, the copy is the point. Analysts query the warehouse, and the production database is left to serve customers.

## What a warehouse is good for

- **Reporting and dashboards**: revenue, churn, funnel conversion, refreshed daily or hourly, without touching production.
- **Combining sources**: joining shop orders with ad spend and support tickets is only possible once they sit in one place, with consistent keys.
- **History and trends**: years of data, including how things *were*, not just how they are now.
- **One version of the truth**: one agreed definition of "active customer" or "net revenue", instead of five spreadsheets that disagree.
- **Ad-hoc analysis and data science**: exploring billions of rows interactively, and building training sets for models.
- **Isolation**: heavy queries can't slow down the systems that earn the money.

And what it is not good for: being the backend of an application, serving single-row lookups at low latency, or handling high-frequency transactional writes. Some engines blur the line (PostgreSQL extensions add columnar storage, and "HTAP" systems such as SingleStore or TiDB try to serve both workloads), but the trade-offs above are physical, not a matter of marketing.

## Lakes and lakehouses

Around 2010, as data volumes grew and much of the data stopped being neatly tabular (logs, JSON events, images), companies began dumping everything as files into cheap storage: first HDFS, later S3 or Cloud Storage. This **data lake** was flexible and cheap but often degraded into a "data swamp": no schema, no transactions, no guarantee that a file being read wasn't half written.

The **lakehouse** tries to combine the two. Data stays in open columnar file formats such as Parquet in object storage, and a table format like Delta Lake, Apache Iceberg or Apache Hudi adds a transaction log on top, giving ACID updates, schema enforcement and time travel. The 2021 CIDR paper by Armbrust and colleagues argued that this would largely replace separate warehouses.[^8] In practice the lines have converged from both sides: Snowflake and BigQuery can query Iceberg tables in your bucket, and lakehouse engines like Databricks SQL now behave much like warehouses. The concepts in this post (columnar storage, dimensional models, ELT) apply to all of them.

## Do you need one?

Probably not on day one. A reasonable path:

1. **Small data, one source**: run reports against a **read replica** of the production database. The replica takes the analytical load, and PostgreSQL handles tens of millions of rows of reporting perfectly well with sensible indexes.
2. **Larger data or ad-hoc analysis on a laptop**: an embedded columnar engine such as **DuckDB** can scan Parquet files or a copy of the database far faster than a row store, with no server at all.
3. **Several sources, many users, a need for history**: this is where a real warehouse pays off. The triggers are usually organisational rather than technical: finance and marketing need to join data from different systems, report numbers disagree, or nobody can answer "what did this look like last year?".

The difference from a database, then, is less about SQL and more about the question being asked. A database stores the current state of the business so it can keep running. A warehouse stores its history so that people can understand it.

[^1]: [An architecture for a business and information system](https://doi.org/10.1147/sj.271.0060), B. A. Devlin and P. T. Murphy, IBM Systems Journal 27(1), 1988.
[^2]: [Data warehouse](https://en.wikipedia.org/wiki/Data_warehouse), Wikipedia (history and characteristics, with references to W. H. Inmon, *Building the Data Warehouse*, Wiley, 1992).
[^3]: [C-Store: A Column-oriented DBMS](https://www.vldb.org/archives/website/2005/program/paper/thu/p553-stonebraker.pdf), M. Stonebraker et al., VLDB 2005.
[^4]: [Dremel: Interactive Analysis of Web-Scale Datasets](https://doi.org/10.14778/1920841.1920886), S. Melnik et al., Proceedings of the VLDB Endowment 3(1), 2010.
[^5]: [The Snowflake Elastic Data Warehouse](https://doi.org/10.1145/2882903.2903741), B. Dageville et al., SIGMOD 2016.
[^6]: [BigQuery overview](https://cloud.google.com/bigquery/docs/introduction), Google Cloud documentation.
[^7]: [Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/), Kimball Group.
[^8]: [Lakehouse: A New Generation of Open Platforms that Unify Data Warehousing and Advanced Analytics](https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf), M. Armbrust, A. Ghodsi, R. Xin and M. Zaharia, CIDR 2021.
