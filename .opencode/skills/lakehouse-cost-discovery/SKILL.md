---
name: lakehouse-cost-discovery
description: Analyze lakehouse table health and surface cost-optimization recommendations for Iceberg (Snowflake) and Delta (Databricks) tables
---

# Lakehouse Cost Discovery

## Requirements
**Agent:** any (read-only analysis)
**Tools used:** sql_execute, warehouse_list, schema_inspect

Analyze lakehouse table health using warehouse-native SQL to surface cost-optimization signals: small-file detection, snapshot/version bloat, partition skew, clustering overlap, write amplification, and compaction economics. Produces a dollar-denominated cost report with fix commands and payback estimates.

**Supported warehouses:** Snowflake (Iceberg tables), Databricks (Delta tables).
**Not supported:** BigQuery, Redshift, Trino, DuckDB, raw lakehouse (no equivalent table functions exist via SQL).

## Workflow

### Phase 0 — Detect warehouse type

Use `warehouse_list` to identify the active connection. Branch on warehouse type:

- **Snowflake** -> go to [Snowflake Path](#snowflake-path)
- **Databricks** -> go to [Databricks Path](#databricks-path)
- **Other** -> exit with: "This skill supports Snowflake (Iceberg) and Databricks (Delta) tables only. Your current connection is `<type>`, which does not expose file-level metadata via SQL."

### Phase 1 — Accept user-provided cost rates (optional)

If the user provides custom rates in their prompt (e.g., "Our Snowflake credits cost $1.80", "We're on Databricks Premium at $0.55/DBU"), use those for dollar estimates. Otherwise use defaults:

| Rate | Snowflake default | Databricks default |
|------|-------------------|--------------------|
| Storage | $0.023/GB-month (S3 Standard) | $0.023/GB-month (S3 Standard) |
| Compute | $3.00/credit (Enterprise on-demand) | $0.55/DBU (SQL Warehouse Premium) |
| Compaction throughput | ~100 MB/s (XS warehouse) | ~100 MB/s (Photon) |

State the assumed rates in the report footer so the user can verify.

---

## Snowflake Path

### Step 1 — Detect Iceberg table

```sql
SHOW TABLES LIKE '<table>' IN SCHEMA <database>.<schema>;
```

Check the `kind` or `table_type` column for `ICEBERG`. If the table is **not** Iceberg, exit with:
> "This table is not an Iceberg table. The lakehouse-cost-discovery skill analyzes Iceberg and Delta tables only. For standard Snowflake tables, use `/cost-report` instead."

### Step 2 — Gather file-level metadata

```sql
SELECT
  FILE_PATH,
  FILE_SIZE_IN_BYTES,
  RECORD_COUNT,
  COLUMN_SIZES,
  NULL_VALUE_COUNTS,
  VALUE_COUNTS,
  LOWER_BOUNDS,
  UPPER_BOUNDS,
  PARTITION
FROM TABLE(
  INFORMATION_SCHEMA.ICEBERG_TABLE_FILES('<db>.<schema>.<table>')
)
LIMIT 10000;
```

**Safety:** The `LIMIT 10000` prevents runaway result sets on large tables. If the query returns exactly 10,000 rows, note in the report: "Sampled first 10,000 files. Full analysis requires the metadata reader for tables with >10,000 data files."

From this result set, compute:

- **Total file count** and **total bytes**
- **File size distribution**: bucket files into `<1 MB`, `1-16 MB`, `16-128 MB`, `128 MB-1 GB`, `>1 GB`. Count and sum bytes per bucket.
- **Small-file count**: files below target size (read from table properties if set, default 512 MB)
- **Per-partition row count and byte size**: group by `PARTITION`. Compute skew metric = p95 / median ratio.
- **Per-column storage bytes**: aggregate `COLUMN_SIZES` across files. Identify top 3 columns by total bytes.
- **Per-column null fraction**: `SUM(NULL_VALUE_COUNTS[col]) / SUM(VALUE_COUNTS[col])`

### Step 3 — Gather snapshot history

```sql
SELECT
  SNAPSHOT_ID,
  PARENT_SNAPSHOT_ID,
  TIMESTAMP,
  OPERATION,
  SUMMARY
FROM TABLE(
  INFORMATION_SCHEMA.ICEBERG_TABLE_SNAPSHOTS('<db>.<schema>.<table>')
)
ORDER BY TIMESTAMP DESC;
```

Compute:
- **Retained snapshot count** and **age of oldest snapshot**
- **Snapshot accumulation rate** (snapshots per day)
- **Write pattern**: frequency of `append` vs `overwrite` vs `delete` operations

### Step 4 — Gather clustering quality

```sql
SELECT SYSTEM$CLUSTERING_INFORMATION('<db>.<schema>.<table>');
```

Parse the JSON result. Extract:
- `average_overlaps` (overlap ratio — target: < 2.0)
- `average_depth` (clustering depth)
- `cluster_by_keys`
- `total_constant_partition_count` / `total_partition_count` (% fully clustered)

If the table has no clustering key, skip this step and note: "No clustering key defined."

### Step 5 — Gather storage retention cost

```sql
SELECT
  TABLE_NAME,
  ACTIVE_BYTES,
  TIME_TRAVEL_BYTES,
  FAILSAFE_BYTES,
  RETAINED_FOR_CLONE_BYTES
FROM SNOWFLAKE.ACCOUNT_USAGE.TABLE_STORAGE_METRICS
WHERE TABLE_CATALOG = '<db>'
  AND TABLE_SCHEMA = '<schema>'
  AND TABLE_NAME = '<table>'
ORDER BY ID DESC
LIMIT 1;
```

`TIME_TRAVEL_BYTES + FAILSAFE_BYTES + RETAINED_FOR_CLONE_BYTES` is the storage overhead from retained snapshots. Convert to monthly dollar cost at the storage rate.

If this query returns a permission error, skip and note: "Storage metrics not accessible. Grant access to `SNOWFLAKE.ACCOUNT_USAGE.TABLE_STORAGE_METRICS` for retention cost analysis."

### Step 6 — Produce the Snowflake report

```
## Lakehouse Cost Analysis: <db>.<schema>.<table>

### Table Overview
- Format: Iceberg (Snowflake-managed)
- Rows: <N>  |  Files: <N>  |  Size: <N GB>
- Last write: <timestamp>  |  Clustering key: <cols>

### Small Files
- <N> files below <target> threshold (<X%> of total files)
- Median file size: <N MB> (target: <N MB>)
- File size distribution:
  | Bucket | Files | Bytes | % of Total |
  |--------|-------|-------|------------|
- Estimated impact: ~<N>x metadata overhead on every query
- **Fix:** `ALTER ICEBERG TABLE <table> ...`

### Snapshot Bloat
- <N> snapshots retained, oldest <N days> ago
- Accumulation rate: <N> snapshots/day
- Retained snapshot storage: <N GB> (~$<N>/month at $<rate>/GB)
- **Fix:** `ALTER ICEBERG TABLE <table> expire_snapshots ...`

### Partition Skew
- <N> partitions, skew ratio (p95/median): <N>x
- Top 3 partitions by size:
  | Partition | Files | Bytes | Rows |
  |-----------|-------|-------|------|
- Recommendation: <specific advice based on skew ratio>

### Clustering Quality
- Overlap ratio: <N> (target: < 2.0)
- Clustering depth: <N>
- Fully clustered partitions: <N>/<N> (<X%>)
- Estimated scan overhead: ~<N>x vs perfectly clustered
- **Fix:** `ALTER TABLE <table> RECLUSTER`

### Cold Columns
- Top 3 columns by storage:
  | Column | Size | % of Table | Null Fraction |
  |--------|------|------------|---------------|
- Recommendation: review if these columns are queried frequently

### Estimated Total Savings
| Category | Monthly Savings | One-Time Cost | Payback |
|----------|----------------|---------------|---------|
| Snapshot expiry | $<N>/mo | — | Immediate |
| Compaction | $<N>/mo | $<N> | <N> days |
| Reclustering | $<N>/mo | $<N> | <N> days |
| **Total** | **$<N>/mo** | **$<N>** | **<N> days** |

> Assumed rates: $<rate>/credit (compute), $<rate>/GB-month (storage). Override by telling me your rates.
> Analysis consumed approximately <N> seconds of warehouse compute.
```

If any section's query returned a permission error or was skipped, replace the section content with a note explaining why and what permission is needed.

---

## Databricks Path

### Step 1 — Detect Delta table and gather table-level metadata

```sql
DESCRIBE DETAIL <catalog>.<schema>.<table>;
```

Check `format` column. If not `delta`, exit with:
> "This table is not a Delta table (format: `<format>`). The lakehouse-cost-discovery skill analyzes Iceberg and Delta tables only."

Extract from the result:
- `numFiles`, `sizeInBytes` -> compute **average file size** = `sizeInBytes / numFiles`
- `partitionColumns`, `clusteringColumns`
- `lastModified`, `createdAt`
- `properties` map

If average file size < target (read `delta.targetFileSize` from properties, default 256 MB), flag small-file issue.

### Step 2 — Gather table properties

```sql
SHOW TBLPROPERTIES <catalog>.<schema>.<table>;
```

Extract key properties:
- `delta.targetFileSize` -> small-file threshold
- `delta.enableDeletionVectors` -> DV enabled?
- `delta.bloomFilterIndexes.*` -> existing bloom filters
- `delta.logRetentionDuration` -> log retention window
- `delta.deletedFileRetentionDuration` -> VACUUM retention window
- `delta.checkpoint.writeStatsAsStruct` -> stats materialized?
- `delta.dataSkippingNumIndexedCols` -> indexed column count

### Step 3 — Gather version history

```sql
DESCRIBE HISTORY <catalog>.<schema>.<table> LIMIT 200;
```

Compute:
- **Version count** and **age of oldest retained version**
- **Write cadence**: average time between commits
- **Last OPTIMIZE**: most recent `operation = 'OPTIMIZE'`, time since
- **Last VACUUM**: most recent `operation = 'VACUUM'`, time since
- **Write amplification per commit**: from `operationMetrics`, extract `numOutputBytes` / net new bytes per WRITE/MERGE
- **Small-file production rate**: from WRITE operations, `numAddedFiles` and `numOutputBytes` -> average output file size per write
- **OPTIMIZE effectiveness**: from OPTIMIZE operations, `numAddedFiles` (output) vs `numRemovedFiles` (input) -> compaction ratio

### Step 4 — Gather partition-level sizes (if partitioned)

Only if `partitionColumns` is non-empty. First attempt the `$files` system table:

```sql
SELECT
  <partition_col>,
  COUNT(*) AS file_count,
  SUM(size) AS total_bytes,
  SUM(num_records) AS total_rows
FROM <catalog>.<schema>.<table>$files
GROUP BY <partition_col>
ORDER BY total_bytes DESC
LIMIT 50;
```

If `$files` is not available, **and** `sizeInBytes` from Step 1 is below 10 GB, fall back to:

```sql
SELECT
  <partition_col>,
  COUNT(*) AS row_count
FROM <catalog>.<schema>.<table>
GROUP BY <partition_col>
ORDER BY row_count DESC
LIMIT 50;
```

**Safety:** Do NOT run the fallback scan query on tables above 10 GB. Instead note: "Partition-level detail skipped for tables above 10 GB without `$files` system table access."

### Step 5 — Gather query history (if accessible)

```sql
SELECT
  statement_type,
  total_duration_ms,
  read_bytes,
  read_rows,
  produced_rows
FROM system.query.history
WHERE statement_text ILIKE '%<table>%'
  AND start_time > DATEADD(DAY, -30, CURRENT_TIMESTAMP())
ORDER BY start_time DESC
LIMIT 500;
```

Compute:
- **Query frequency**: queries per day touching this table
- **Average scan size**: `AVG(read_bytes)`
- **Read cost proxy**: frequency x avg scan size x compute rate

If `system.query.history` is inaccessible, skip and note: "Query history not accessible with current permissions. Compaction cadence recommendation requires `system.query.history` access."

### Step 6 — Produce the Databricks report

```
## Lakehouse Cost Analysis: <catalog>.<schema>.<table>

### Table Overview
- Format: Delta (Databricks-managed)
- Files: <N>  |  Size: <N GB>  |  Avg file: <N MB>
- Last write: <timestamp>
- Partitioned by: <cols>  |  Clustered by: <cols>
- Deletion vectors: <enabled/disabled>

### Small Files
- Average file size: <N MB> (target: <N MB>)
- Estimated file count after OPTIMIZE: ~<N> (current: <N>)
- Small-file production rate: <N MB> avg per write operation
- **Fix:** `OPTIMIZE <table>`

### Version Bloat
- <N> versions retained, oldest <N days> ago
- Last OPTIMIZE: <N days> ago  |  Last VACUUM: <N days> ago
- Log retention: <N days>  |  VACUUM retention: <N hours>
- **Fix:** `VACUUM <table> RETAIN <N> HOURS`

### Write Amplification
- Average bytes written per MERGE: <N GB>
- Average net new bytes per MERGE: <N GB>
- Write amplification ratio: <N>x
- Recommendation: <specific advice>

### Partition Skew [if partitioned]
- <N> partitions, skew ratio: <N>x
- Top 3 partitions:
  | Partition | Files | Bytes | Rows |
  |-----------|-------|-------|------|
- Recommendation: <specific advice>

### Compaction Cadence [if query history available]
- Table queried ~<N> times/day (avg scan <N GB>)
- Estimated read overhead since last OPTIMIZE: ~$<N>/day
- Recommended OPTIMIZE cadence: every <N> days
- Payback per cycle: <N hours>

### Gaps — Signals NOT Available via Databricks SQL
The following signals require the metadata reader for full coverage:
- **Clustering overlap ratio**: requires per-file bounds from Delta log
- **Per-column storage bytes / cold columns**: not exposed via SQL
- **Per-file DV cardinality**: not exposed via SQL

### Estimated Total Savings
| Category | Monthly Savings | One-Time Cost | Payback |
|----------|----------------|---------------|---------|
| VACUUM + version expiry | $<N>/mo | — | Immediate |
| Compaction (OPTIMIZE) | $<N>/mo | $<N> | <N> days |
| **Total** | **$<N>/mo** | **$<N>** | **<N> days** |

> Assumed rates: $<rate>/DBU (compute), $<rate>/GB-month (storage). Override by telling me your rates.
```

If any section's query returned a permission error or was skipped, replace the section content with a note explaining why and what permission is needed.

---

## Error Handling

| Scenario | Behavior |
|----------|----------|
| Permission denied on `ICEBERG_TABLE_FILES` | Surface: "The current role does not have access to Iceberg table file metadata. Grant `USAGE` on the database and schema, or ask your Snowflake admin." Skip file-level sections. |
| Permission denied on `TABLE_STORAGE_METRICS` | Skip storage retention section. Note the limitation. |
| Permission denied on `system.query.history` | Skip compaction cadence section. Note the limitation. |
| Table is not Iceberg/Delta | Exit early with clear message and suggest alternatives. |
| `ICEBERG_TABLE_FILES` returns exactly 10,000 rows | Note: "Sampled first 10,000 files. Full analysis requires the metadata reader for tables with >10,000 data files." |
| `$files` system table unavailable on Databricks | Fall back to scan query if table < 10 GB, otherwise skip partition detail. |
| Table > 10 GB on Databricks without `$files` | Skip partition-level scan query. Note the limitation. |
| Any query fails unexpectedly | Log the error, skip that section, continue with remaining analysis. Never abort the entire report for a single failed query. |

---

## Usage

The user invokes this skill with a table name:
- `/lakehouse-cost-discovery mydb.myschema.mytable` -- Analyze a specific table
- `/lakehouse-cost-discovery catalog.schema.table` -- Databricks three-part name
- `/lakehouse-cost-discovery` -- If a table was recently discussed in conversation, analyze that table

Use the tools: `sql_execute` (run all analysis queries), `warehouse_list` (detect warehouse type), `schema_inspect` (resolve table identifiers).
