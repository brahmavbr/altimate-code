---
name: lakehouse-cost-discovery
description: Analyze lakehouse table health and surface cost-optimization recommendations for Iceberg (Snowflake) and Delta (Databricks) tables
---

# Lakehouse Cost Discovery

## Requirements
**Agent:** any (read-only analysis)
**Tools used:** sql_execute, warehouse_list, schema_inspect

Analyze Iceberg (Snowflake) or Delta (Databricks) table health via warehouse-native SQL. Surfaces small-file bloat, snapshot/version bloat, partition skew, clustering overlap, write amplification, cold columns, DV/indexing config, and compaction economics — with dollar estimates, fix commands, and payback calculations.

Not supported: BigQuery, Redshift, Trino, DuckDB (no file-level metadata via SQL).

## Default Cost Rates

Use user-provided rates if given, otherwise:

| Rate | Snowflake | Databricks |
|------|-----------|------------|
| Storage | $0.023/GB-month | $0.023/GB-month |
| Compute | $3.00/credit | $0.55/DBU |
| Compaction throughput | ~100 MB/s | ~100 MB/s |

State assumed rates in the report footer.

## Workflow

Use `warehouse_list` to detect connection type, then follow the matching path. Exit early for unsupported warehouses.

---

## Snowflake Path (Iceberg)

Run these queries via `sql_execute`. Skip any step that returns a permission error — note the limitation in the report and continue.

**Step 1 — Confirm Iceberg:**
```sql
SHOW TABLES LIKE '<table>' IN SCHEMA <database>.<schema>;
```
If `table_type` is not `ICEBERG`, exit: "Not an Iceberg table. Use `/cost-report` for standard Snowflake tables."

**Step 2 — File-level metadata** (small files, partition skew, cold columns):
```sql
SELECT FILE_PATH, FILE_SIZE_IN_BYTES, RECORD_COUNT, COLUMN_SIZES,
       NULL_VALUE_COUNTS, VALUE_COUNTS, LOWER_BOUNDS, UPPER_BOUNDS, PARTITION
FROM TABLE(INFORMATION_SCHEMA.ICEBERG_TABLE_FILES('<db>.<schema>.<table>'))
LIMIT 10000;
```
Compute: file count, total bytes, size distribution (`<1MB / 1-16MB / 16-128MB / 128MB-1GB / >1GB`), small-file count (threshold from table properties or default 512MB), per-partition skew (p95/median), per-column bytes (top 3), per-column null fraction.

If result is exactly 10,000 rows, note: "Sampled 10,000 files. Full analysis needs the metadata reader."

**Step 3 — Snapshot history** (bloat, write amplification):
```sql
SELECT SNAPSHOT_ID, PARENT_SNAPSHOT_ID, TIMESTAMP, OPERATION, SUMMARY
FROM TABLE(INFORMATION_SCHEMA.ICEBERG_TABLE_SNAPSHOTS('<db>.<schema>.<table>'))
ORDER BY TIMESTAMP DESC;
```
Compute: snapshot count, age of oldest, accumulation rate, write pattern (append/overwrite/delete frequency), write amplification (files added vs removed from `SUMMARY`).

**Step 4 — Clustering quality** (skip if no clustering key):
```sql
SELECT SYSTEM$CLUSTERING_INFORMATION('<db>.<schema>.<table>');
```
Extract: `average_overlaps` (target < 2.0), `average_depth`, `cluster_by_keys`, `total_constant_partition_count / total_partition_count`.

**Step 5 — Storage retention cost:**
```sql
SELECT ACTIVE_BYTES, TIME_TRAVEL_BYTES, FAILSAFE_BYTES, RETAINED_FOR_CLONE_BYTES
FROM SNOWFLAKE.ACCOUNT_USAGE.TABLE_STORAGE_METRICS
WHERE TABLE_CATALOG = '<db>' AND TABLE_SCHEMA = '<schema>' AND TABLE_NAME = '<table>'
ORDER BY ID DESC LIMIT 1;
```
Retention overhead = `TIME_TRAVEL_BYTES + FAILSAFE_BYTES + RETAINED_FOR_CLONE_BYTES`. Convert to $/month.

**Step 6 — Query history** (compaction cadence):
```sql
SELECT query_id, bytes_scanned, total_elapsed_time, start_time
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE query_text ILIKE '%<table>%'
  AND start_time >= DATEADD(DAY, -30, CURRENT_TIMESTAMP())
  AND execution_status = 'SUCCESS'
ORDER BY start_time DESC LIMIT 500;
```
Compute: queries/day, avg scan size, read cost proxy (frequency x avg scan x compute rate).

### Snowflake Report Sections

Produce a report with these sections. Omit any section whose queries failed — replace with a permission note.

1. **Table Overview** — format, rows, files, size, last write, clustering key
2. **Small Files** — count below threshold, median size, size distribution table, metadata overhead estimate, fix command
3. **Snapshot Bloat** — count, oldest age, accumulation rate, retained storage in GB and $/month, fix command
4. **Partition Skew** — partition count, skew ratio, top 3 partitions table
5. **Clustering Quality** — overlap ratio, depth, % fully clustered, scan overhead estimate, fix command
6. **Write Amplification** — files added/removed per commit, amplification ratio
7. **Cold Columns** — top 3 columns by size with null fractions
8. **Compaction Cadence** — queries/day, avg scan, read overhead $/day, recommended cadence
9. **Estimated Total Savings** — table with category, monthly savings, one-time cost, payback

Footer: assumed rates, warehouse compute time consumed.

---

## Databricks Path (Delta)

Run these queries via `sql_execute`. Skip any step that returns a permission error — note the limitation in the report and continue.

**Step 1 — Confirm Delta + table metadata:**
```sql
DESCRIBE DETAIL <catalog>.<schema>.<table>;
```
If `format` is not `delta`, exit: "Not a Delta table."

Extract: `numFiles`, `sizeInBytes`, avg file size (`sizeInBytes/numFiles`), `partitionColumns`, `clusteringColumns`, `lastModified`, `properties`. Flag small files if avg < target (from `delta.targetFileSize` or default 256MB).

**Step 2 — Table properties** (DV, bloom filters, retention):
```sql
SHOW TBLPROPERTIES <catalog>.<schema>.<table>;
```
Extract: `delta.targetFileSize`, `delta.enableDeletionVectors`, `delta.bloomFilterIndexes.*`, `delta.logRetentionDuration`, `delta.deletedFileRetentionDuration`, `delta.checkpoint.writeStatsAsStruct`, `delta.dataSkippingNumIndexedCols`.

**Step 3 — Version history** (bloat, write amplification, compaction):
```sql
DESCRIBE HISTORY <catalog>.<schema>.<table> LIMIT 200;
```
Compute: version count, oldest age, write cadence, last OPTIMIZE/VACUUM timing, write amplification per WRITE/MERGE (from `operationMetrics`: `numOutputBytes` / net new bytes), small-file production rate (`numAddedFiles` + `numOutputBytes` per write), OPTIMIZE effectiveness (`numAddedFiles` vs `numRemovedFiles`).

**Step 4 — Partition sizes** (only if partitioned):

Try `$files` system table first:
```sql
SELECT <partition_col>, COUNT(*) AS file_count, SUM(size) AS total_bytes, SUM(num_records) AS total_rows
FROM <catalog>.<schema>.<table>$files
GROUP BY <partition_col> ORDER BY total_bytes DESC LIMIT 50;
```
If `$files` unavailable and table < 10GB, fall back to `SELECT <partition_col>, COUNT(*) ... GROUP BY` on the table itself. Skip entirely for tables > 10GB without `$files`.

**Step 5 — Query history** (compaction cadence):
```sql
SELECT statement_type, total_duration_ms, read_bytes, read_rows, produced_rows
FROM system.query.history
WHERE statement_text ILIKE '%<table>%'
  AND start_time > DATEADD(DAY, -30, CURRENT_TIMESTAMP())
ORDER BY start_time DESC LIMIT 500;
```
Compute: queries/day, avg scan size, read cost proxy.

### Databricks Report Sections

1. **Table Overview** — format, files, size, avg file size, last write, partition/cluster cols, DV status
2. **Small Files** — avg file size vs target, estimated post-OPTIMIZE file count, production rate, fix command
3. **Version Bloat** — version count, oldest age, last OPTIMIZE/VACUUM timing, retention windows, fix command
4. **Write Amplification** — bytes written vs net new per MERGE, amplification ratio
5. **Partition Skew** — partition count, skew ratio, top 3 partitions table (if partitioned)
6. **Compaction Cadence** — queries/day, avg scan, read overhead, recommended OPTIMIZE cadence (if query history available)
7. **Deletion Vectors & Indexing** — DV status with REORG recommendation, bloom filter config table, data skipping column count, stats materialization status
8. **Gaps** — explicitly list what needs the metadata reader: clustering overlap, per-column storage bytes, per-file DV cardinality
9. **Estimated Total Savings** — table with category, monthly savings, one-time cost, payback

Footer: assumed rates.

---

## Error Handling

- **Permission denied on any query**: skip that section, note the required permission, continue with remaining analysis. Never abort the full report for one failed query.
- **Not Iceberg/Delta**: exit early with clear message and suggest `/cost-report` alternative.
- **10,000-row limit hit** (Snowflake): note sampling limitation.
- **`$files` unavailable** (Databricks): fall back to scan if < 10GB, skip if > 10GB.

## Usage

- `/lakehouse-cost-discovery mydb.myschema.mytable` — analyze a specific table
- `/lakehouse-cost-discovery` — analyze the most recently discussed table
