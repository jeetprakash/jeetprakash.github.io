---
title: "Processing 100 Million Rows Without Taking Down Your Database"
slug: processing-large-db-tables-safely
date: "2026-11-29"
tags:
  - database
  - backend
  - performance
preface: "A naive SELECT * on a 100-million-row table will lock your database, exhaust memory, and spike disk I/O — taking down your production system in the process."
---

Imagine you are handed this task: *"We need to run a data migration / audit / analytics job that touches every row in our `users` table — all 100 million of them."*

Your first instinct might be to write a quick `SELECT * FROM users` and loop over the results. That instinct is wrong, and in a live production environment, it can be catastrophic.

A full table scan at that scale will saturate shared I/O bandwidth, evict your entire working set from the buffer pool (replacing hot, frequently-accessed pages with cold bulk data), and peg CPU from the sheer volume of row transfers — causing query timeouts for real users within seconds. The danger is not primarily about locking; it is about resource starvation.

The correct solution requires thinking on two fronts: **isolation** (where you read from) and **throttling** (how you read). Here are the four strategies that cover every situation.

---

![Strategy overview diagram](./strategy-overview.svg)

---

### Strategy 1: A Better Approach — Use a Replica (Physical Isolation)

The absolute safest way to protect production traffic is to avoid touching the production primary database altogether.

* **Read Replica:** If your database has an asynchronous read replica, run your process there. The primary database continues handling live writes and critical reads unaffected. Keep in mind that async replicas carry **replication lag** — your batch job may be reading data that is a few seconds (or more) behind the primary, so factor that in if strict consistency matters for your use case.
* **Database Backup / Snapshot:** Spin up a temporary database instance from your latest nightly backup, run your heavy batch process against that isolated instance, and then tear it down.

This is the gold standard because it offers a hard guarantee: **your batch job is physically incapable of affecting primary database performance**, no matter how aggressive or poorly-written it is.

---

### Strategy 2: If You Must Use Production — Chunking & Throttling

If you don't have a replica and must query the live primary, you must break the 100 million rows into small, digestible batches and introduce artificial pauses.

#### A. Keyset Pagination (Cursor-based)

Never use `LIMIT 1000 OFFSET 500000`. As `OFFSET` grows, the database still has to scan through all those previous half-million rows and discard them, causing severe disk I/O lag.

Instead, sort by an indexed sequential ID (like an auto-incrementing integer or a sequential UUID) and filter by it:

```sql
-- Step 1: Get the first batch
SELECT * FROM users WHERE id > 0 ORDER BY id ASC LIMIT 5000;

-- Step 2: Extract the last ID from that batch (e.g., 5023), then request the next
SELECT * FROM users WHERE id > 5023 ORDER BY id ASC LIMIT 5000;
```

Each query performs an O(log n) B-tree seek to find the starting point, then a sequential scan of exactly N rows. The seek cost stays constant regardless of how deep you are into the table — which is the key advantage over `OFFSET`-based pagination where the full skip must be re-scanned every time.

#### B. Fixed-Interval Partitioning (ID Range Splitting)

If your IDs are tightly sequential with few gaps, you can calculate the minimum and maximum IDs in the table and partition the workload cleanly without tracking the last cursor:

```sql
-- Worker 1
SELECT * FROM users WHERE id BETWEEN 1 AND 10000;
-- Worker 2
SELECT * FROM users WHERE id BETWEEN 10001 AND 20000;
```

This approach is especially useful if you want to parallelize processing across multiple workers or threads, since each partition is fully independent.

#### C. The "Cool-Down" Adaptive Throttle

Between each batch execution, explicitly tell your script to sleep (e.g., `time.sleep(0.1)`). This allows the database engine a fraction of a second to flush its queues and handle any incoming production queries that accumulated.

A batch job that runs in 2 hours instead of 90 minutes — but doesn't cause a single production incident — is infinitely more valuable.

---

### Strategy 3: Database-Level Isolation Guards

To ensure your processing script behaves like a second-class citizen to live users, fine-tune the connection properties.

* **Read Uncommitted (Dirty Reads):** In **SQL Server** and **MySQL**, setting your transaction isolation level to `READ UNCOMMITTED` (or the SQL Server-specific `NOLOCK`) prevents your reads from acquiring shared locks, allowing writers to proceed unblocked. However, this comes with caveats: `NOLOCK` in SQL Server is particularly dangerous — it can return **phantom or duplicate rows** during page splits as the scan progresses. In **PostgreSQL**, `READ UNCOMMITTED` is silently elevated to `READ COMMITTED` because Postgres's MVCC architecture makes dirty reads impossible by design. On Postgres, reads are already non-blocking by default; no special isolation level is needed.
* **Low-Priority Resource Queues:** Modern databases like PostgreSQL allow you to set strict resource configurations per session. You can limit the batch processing user's max memory or CPU worker usage so it never steals resources from the main application pool.
* **Low-Level Streaming Cursors:** Instead of loading an entire batch into application memory, use a server-side streaming cursor. This keeps memory footprint flat on both the application and the database server by holding a pointer and streaming records sequentially.

These guards are best used as a complement to Strategy 2, not as a standalone approach.

---

### Strategy 4: Export to Flat Files First

Instead of processing rows live inside the database, offload the workload entirely to a text file.

Databases are highly optimized for bulk raw exports. Running a native utility like PostgreSQL's `COPY` or MySQL's `SELECT INTO OUTFILE` still performs a full sequential scan internally, but it bypasses the per-row wire protocol overhead — binary format transfers are significantly faster than issuing equivalent SQL queries row-by-row. This streams the 100 million rows directly into a compressed CSV file on disk or an object storage bucket (like AWS S3).

There are two variants of the PostgreSQL `COPY` command worth knowing:

```sql
-- Server-side: writes a file on the database server (requires superuser)
COPY users TO '/tmp/users_export.csv' WITH (FORMAT csv, HEADER true);

-- Client-side: streams to your local machine via psql (no superuser needed)
-- Run this from the psql shell:
-- \copy users TO './users_export.csv' WITH (FORMAT csv, HEADER true)
```

Once the data is a flat file, you can process it line-by-line using a streaming script or a distributed framework (like Apache Spark) without making a single additional query to the live database.

This is the preferred approach for large one-off migrations or analytics pipelines where freshness is not a strict real-time requirement.

---

### Conclusion

The right strategy depends on your infrastructure and how quickly you need the job done:

| Situation | Recommended Strategy |
|---|---|
| Read replica is available | Strategy 1 — always |
| No replica, production only | Strategy 2 + 3 combined |
| One-off large export / migration | Strategy 4 |
| Parallel processing needed | Strategy 2B (ID range) + 3 |

The common thread across all four is the same: **never treat a 100-million-row table as a single unit of work**. Break it down, isolate your reads, and always give production traffic the right of way.
