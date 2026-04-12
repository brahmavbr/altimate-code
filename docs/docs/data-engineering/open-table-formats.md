# Open Table Formats — Local Knowledge Reference

Reference material for working with **Apache Iceberg**, **Delta Lake**,
and **Apache Hudi** inside altimate-code. This document is the
authoritative local context any LLM (Claude, Cursor, Gemini, …) should
load before writing or modifying lakehouse reader code, generating SQL
against lakehouse tables, or reasoning about lakehouse cost
optimization.

It is a *what* document, not a *why* document. Design rationale lives
in the proposal docs under `~/.claude/plans/`.

---

## 0. How to use this file

- **If you are generating code** that reads Iceberg / Delta / Hudi
  metadata: the field names, file layouts, and type-encoding rules
  below are canonical. Do not re-derive them from the user's prompt.
- **If you are generating SQL** that queries a lakehouse table: use
  §8 (partition-aware query rules) and §11 (common pitfalls) as the
  guardrails. Never guess a partition column — read the table's
  metadata.
- **If you are reasoning about cost** (small files, compaction,
  clustering, storage waste): §9 and §10 tell you exactly which
  fields in which files quantify which cost bucket.
- **If the user asks "can the reader tell me X"**: check §6 ("what we
  can compute from metadata alone") and §7 ("what we cannot"). If X
  is in §7, say so plainly; do not claim the reader can do it.

---

## 1. The single invariant

> **This reader reads metadata files only. It never reads data files.**

Every Iceberg / Delta / Hudi write commits a metadata file that
carries per-column, per-data-file statistics. Aggregating these
across all live data files gives exact table-level statistics
without reading any data. The three formats differ in file names
and byte layout but expose equivalent information.

Concretely, the reader touches:

| Format | Files the reader opens | Files the reader never opens |
|---|---|---|
| Iceberg | `metadata.json`, manifest list (`snap-*.avro`), manifest files (`*.avro`) | Parquet / ORC / Avro data files |
| Delta | `_delta_log/*.json`, `_delta_log/*.checkpoint.parquet`, `_delta_log/_last_checkpoint` | `part-*.parquet` data files |
| Hudi | `.hoodie/` timeline files, `.hoodie/metadata/` tables (`files`, `column_stats`, `bloom_filter_index`, `record_index`) | `.parquet` / `.log` data files |

This invariant is load-bearing for:
- Zero warehouse / compute cost at read time.
- Zero PII risk from the cell values (only min/max bounds are exposed,
  which are themselves subject to gating — see §11.6).
- Exactness: because writers populate these fields at commit time, the
  aggregated results are exact, not sampled.

If a function is about to read a data file to answer a metadata
question, it is wrong.

---

## 2. Apache Iceberg

### 2.1 File layout on disk

A single Iceberg table lives under one S3 / GCS / ADLS prefix and
has this structure:

```
s3://bucket/warehouse/db/table/
├── data/
│   ├── 00000-0-...parquet         # data files  (NOT READ)
│   └── ...
└── metadata/
    ├── v1.metadata.json           # table metadata, one per commit
    ├── v2.metadata.json
    ├── v3.metadata.json
    ├── snap-<id>-1-<uuid>.avro    # manifest list, one per snapshot
    ├── snap-<id>-1-<uuid>.avro
    ├── <uuid>-m0.avro             # manifest files
    └── <uuid>-m1.avro
```

The catalog (§5) tells us which `vN.metadata.json` is current. From
there, every other file is reachable by pointer chasing.

### 2.2 `metadata.json`

One JSON file per commit. Authoritative. Key fields:

| Field | Meaning |
|---|---|
| `format-version` | Iceberg spec version (1, 2, 3). Changes field shape for some features. |
| `location` | Table root path |
| `last-updated-ms` | Commit timestamp (freshness) |
| `last-column-id` | Highest column id assigned |
| `schema` / `schemas` | Current + history of table schemas (by `schema-id`) |
| `current-schema-id` | Which schema is live |
| `partition-spec` / `partition-specs` | Current + history of partition specs |
| `default-spec-id` | Which partition spec is live |
| `sort-orders` | Current + history of sort orders |
| `default-sort-order-id` | Which sort order is live |
| `properties` | User-set table properties (write.target-file-size-bytes, write.format.default, etc.) |
| `current-snapshot-id` | Points at the live snapshot |
| `snapshots` | Array of all retained snapshots |
| `snapshot-log` | Ordered commit history |
| `refs` | Branches and tags (Iceberg v2+) |

The key pointers from here are:
- `current-snapshot-id` → find that snapshot in `snapshots` → read its
  `manifest-list` to get the manifest list file.
- `current-schema-id` → find that schema → you now know every column's
  id, name, and type.
- `default-spec-id` → find that spec → you now know what partitions
  look like *for new writes*. Older data files may use historical
  specs (see §2.7).

### 2.3 Manifest list (`snap-*.avro`)

Avro file. One entry per manifest file. Key fields:

| Field | Meaning |
|---|---|
| `manifest_path` | Path to the manifest file |
| `manifest_length` | Size in bytes |
| `partition_spec_id` | Which partition spec the referenced data files use |
| `content` | 0 = data, 1 = deletes |
| `sequence_number` | Monotonic commit sequence |
| `min_sequence_number` | Oldest sequence number in manifest |
| `added_snapshot_id` | Snapshot that added this manifest |
| `added_data_files_count` / `existing_data_files_count` / `deleted_data_files_count` | File counts |
| `added_rows_count` / `existing_rows_count` / `deleted_rows_count` | Row counts |
| `partitions` | Partition summary: per partition field, an
  `{contains_null, contains_nan, lower_bound, upper_bound}` tuple |

`partitions` on the manifest list is valuable for fast partition
pruning at read time: you can skip an entire manifest if its
partition bounds don't match a predicate.

### 2.4 Manifest file (`*.avro`)

Avro file. One entry per data file (or delete file). This is where
the per-column statistics live.

Each entry contains a `data_file` struct with these fields. **These
are the field names the reader must grep for.**

| Field | Type | Meaning |
|---|---|---|
| `file_path` | string | S3/GCS/ADLS path |
| `file_format` | string | `PARQUET`, `ORC`, `AVRO` |
| `partition` | struct | Partition values (typed per the spec for this manifest) |
| `record_count` | long | Exact row count in this file |
| `file_size_in_bytes` | long | Exact size on disk |
| `column_sizes` | map<int,long> | Per-column compressed bytes, keyed by column id |
| `value_counts` | map<int,long> | Per-column total values (including nulls) |
| `null_value_counts` | map<int,long> | Per-column null count |
| `nan_value_counts` | map<int,long> | Per-column NaN count (floats only) |
| `lower_bounds` | map<int,binary> | Per-column min value, type-encoded (§2.5) |
| `upper_bounds` | map<int,binary> | Per-column max value, type-encoded (§2.5) |
| `key_metadata` | binary | Encryption metadata (ignore unless the table is encrypted) |
| `split_offsets` | list<long> | Row group offsets for parallel reads |
| `equality_ids` / `sort_order_id` | int / list<int> | Metadata for equality deletes and sort order |

**Everything needed for the profile and the cost lens is in these
fields.** The reducer iterates every live manifest, iterates every
`data_file` entry, and accumulates:

```
table_row_count         = Σ record_count
table_bytes             = Σ file_size_in_bytes
col[c].null_count       = Σ null_value_counts[c]
col[c].value_count      = Σ value_counts[c]
col[c].storage_bytes    = Σ column_sizes[c]
col[c].table_lower      = MIN(decoded_lower_bounds[c])
col[c].table_upper      = MAX(decoded_upper_bounds[c])
partition[p].row_count  = Σ record_count where partition=p
partition[p].byte_count = Σ file_size_in_bytes where partition=p
```

### 2.5 Bounds encoding — the part that bites

`lower_bounds` and `upper_bounds` are `binary` blobs. The decoding
rule depends on the column's Iceberg type. The spec calls this
"single-value serialization":

| Iceberg type | Encoded as |
|---|---|
| `boolean` | 1 byte: `0x00` / `0x01` |
| `int` | 4 bytes, little-endian, signed |
| `long` | 8 bytes, little-endian, signed |
| `float` | 4 bytes, little-endian, IEEE-754 |
| `double` | 8 bytes, little-endian, IEEE-754 |
| `date` | 4 bytes, little-endian, days since 1970-01-01 |
| `time` | 8 bytes, little-endian, microseconds since midnight |
| `timestamp` (no tz) | 8 bytes, little-endian, microseconds since epoch |
| `timestamptz` | 8 bytes, little-endian, microseconds since epoch UTC |
| `string` | UTF-8 bytes, **possibly truncated** to a prefix |
| `uuid` | 16 bytes, big-endian |
| `fixed(L)` | L bytes |
| `binary` | Raw bytes, **possibly truncated** |
| `decimal(p,s)` | Two's-complement unscaled value, minimum bytes, big-endian |
| `struct` / `list` / `map` | **No bounds.** Skip. |

Two critical gotchas:

1. **String and binary bounds may be truncated.** Writers are
   allowed to write a *prefix* of the true value as `lower_bound`
   and a *lexicographic successor* as `upper_bound`. A reader that
   treats the bound as the exact value will be wrong for long
   strings. For profiling purposes this is usually fine — we care
   about ordering and approximate range, not exact values — but the
   reader must never claim a string bound is an exact min/max.
2. **Nested columns have no top-level bounds.** Bounds are only
   stored for primitive leaf columns. If the user asks for the
   min/max of a `struct` column, the answer is "not applicable" —
   query the leaf columns inside instead.

### 2.6 Snapshot history and freshness

From `metadata.json`:
- `snapshots[*].timestamp-ms` → commit time of each retained snapshot.
- `snapshots[*].summary` → operation type (`append`, `overwrite`,
  `delete`, `replace`), added/removed row counts, partition summary.
- `snapshot-log` → ordered list of `(timestamp-ms, snapshot-id)`.

Freshness of a table = `max(snapshots[*].timestamp-ms)`. Commit
cadence = gaps in `snapshot-log`. Both come out of one JSON read.

The **reachable set of data files** at a given retention horizon is
computed by walking the manifest list of every snapshot within
horizon and taking the union. This is the exact quantity the
proposal's §7.3 "snapshot bloat" recommendation needs.

### 2.7 Partition spec evolution

Iceberg allows `ALTER TABLE … SET PARTITION SPEC …`. After that, old
data files are still partitioned by the old spec and new data files
use the new spec. The manifest list's `partition_spec_id` tells you
which spec any given manifest (and the files it references) uses.

Rules:
- Always decode `partition` tuples against **the spec referenced by
  that manifest**, not the current default spec.
- Partition skew analysis must project across specs — group by the
  partition values, not by spec-local field indexes.
- `default-spec-id` in `metadata.json` is only for *new* writes.

Missing this is the #1 silent correctness bug in Iceberg readers.

### 2.8 Common Iceberg table properties

Grep for these in `metadata.json.properties`:

| Property | Meaning |
|---|---|
| `write.target-file-size-bytes` | Target data file size; used as the small-file threshold |
| `write.format.default` | Data file format (parquet, orc, avro) |
| `write.parquet.row-group-size-bytes` | Parquet row group target |
| `write.distribution-mode` | `none` / `hash` / `range` — how writers cluster |
| `read.split.target-size` | Planning split size |
| `format-version` | Duplicates top-level; for clarity |
| `commit.retry.num-retries` | Commit concurrency hint |
| `history.expire.max-snapshot-age-ms` | Snapshot retention TTL |
| `history.expire.min-snapshots-to-keep` | Floor on retained snapshots |

### 2.9 Iceberg v3 additions (when present)

Iceberg v3 adds partition stats files, deletion vectors, and row
lineage beyond v2's positional deletes. When `format-version` is 3:
- `metadata.json` may reference a partition stats file with
  pre-aggregated per-partition counts.
- **Deletion vectors** are a packed bitmap-style position delete
  mechanism (more efficient than v2's positional or equality delete
  files). They appear as delete manifest entries with `content = 1`
  and carry `record_count` (the number of deleted positions). The
  reader must walk both data manifests (`content = 0`) and delete
  manifests (`content = 1`) to compute the true live row count:
  `live_rows = Σ data_record_count − Σ delete_record_count`. This
  is the same pattern as Delta's deletion vectors (§3.7) — forgetting
  to subtract deleted rows overcounts the table.
  Ref: [Iceberg spec — Deletion Vectors](https://iceberg.apache.org/spec/).
- Row lineage fields (`_row_id`, `_last_updated_sequence_number`)
  may exist at the schema level.

If v3 fields are present, prefer them — partition stats files
replace a full manifest walk for partition-level aggregation.

---

## 3. Delta Lake

### 3.1 File layout on disk

```
s3://bucket/warehouse/db/table/
├── _delta_log/
│   ├── 00000000000000000000.json
│   ├── 00000000000000000001.json
│   ├── ...
│   ├── 00000000000000000010.checkpoint.parquet
│   ├── 00000000000000000010.json
│   ├── _last_checkpoint
│   └── _commits/             # (optional, coordinated commits)
├── part-00000-<uuid>-c000.snappy.parquet    # data (NOT READ)
└── ...
```

Unlike Iceberg, Delta keeps no `metadata.json`; the transaction log
*is* the state.

### 3.2 Reading the log

Correct order:
1. Read `_last_checkpoint` → gives the version of the latest
   checkpoint (e.g., version 10 with checkpoint file
   `00000000000000000010.checkpoint.parquet`).
2. Read the checkpoint Parquet file to get the compacted state
   through that version.
3. Read every JSON commit file with version > checkpoint version,
   in order, and apply the actions.

The resulting in-memory state is a set of **live files**:
`(add - remove)` by `path`, plus the current schema, protocol,
metadata, and commit history.

### 3.3 Action types in a JSON commit file

Each line of a JSON commit is one action. Types that matter:

| Action | Meaning |
|---|---|
| `metaData` | Table schema, partition columns, configuration. One per commit that changes schema/config. |
| `protocol` | Reader/writer version requirements and table features. |
| `add` | Adds a live data file. Carries path, partition values, size, mod time, and (crucially) `stats`. |
| `remove` | Marks a file as removed. Has `deletionTimestamp`. |
| `cdc` | Change-data-capture file (CDF feature). |
| `txn` | Application transaction id (Structured Streaming idempotency). |
| `commitInfo` | Freshness / operation / user / client info. |
| `domainMetadata` | Extension data for features like row tracking, clustering, etc. |

The ones the reader cares about are `metaData`, `protocol`, `add`,
`remove`, `commitInfo`, and `domainMetadata`.

### 3.4 The `add` action and its `stats`

Canonical shape:

```json
{
  "add": {
    "path": "part-00000-<uuid>.parquet",
    "partitionValues": {"country": "US", "dt": "2026-04-10"},
    "size": 134217728,
    "modificationTime": 1744300800000,
    "dataChange": true,
    "stats": "{\"numRecords\":1048576,\"minValues\":{\"user_id\":1,\"ts\":\"2026-04-10T00:00:00.000Z\"},\"maxValues\":{\"user_id\":9999999,\"ts\":\"2026-04-10T23:59:59.999Z\"},\"nullCount\":{\"user_id\":0,\"ts\":42}}",
    "tags": {"INSERTION_TIME": "1744300800000000", "MAX_INSERTION_TIME": "1744300800000000"},
    "deletionVector": null,
    "baseRowId": null,
    "defaultRowCommitVersion": null
  }
}
```

`stats` is a JSON-string-inside-a-JSON-string (yes, really). Parse
it as JSON to get:

| Field | Type | Meaning |
|---|---|---|
| `numRecords` | long | Exact row count |
| `minValues` | object | Per-column min, keyed by column name |
| `maxValues` | object | Per-column max, keyed by column name |
| `nullCount` | object | Per-column null count |
| `tightBounds` | bool (optional) | Whether min/max are exact or loose |

If `stats` is missing or empty, the writer did not emit stats and
the reader must fall back to parquet footer reading for that file.
Modern Delta writers (OSS >= 2.0, Databricks >= 11.x) always emit
stats; legacy tables may not.

Reducer aggregation is the same as Iceberg:

```
col[c].null_count     = Σ nullCount[c]
col[c].table_lower    = MIN(minValues[c])
col[c].table_upper    = MAX(maxValues[c])
table_row_count       = Σ numRecords - Σ deletion_vector_cardinality  (§3.7)
table_bytes           = Σ size
```

### 3.5 Type encoding of `minValues` / `maxValues`

Delta bounds are **JSON values**, not binary blobs. The type is
encoded in the JSON itself:

| Delta type | JSON representation |
|---|---|
| `boolean` | `true` / `false` |
| `byte` / `short` / `int` / `long` | JSON number (long → may need BigInt in JS) |
| `float` / `double` | JSON number |
| `decimal(p,s)` | JSON string of the decimal, e.g. `"123.4500"` |
| `string` | JSON string, **possibly truncated**, no escaping of the truncation |
| `binary` | JSON string of base64 |
| `date` | JSON string, ISO 8601 date (`"2026-04-10"`) |
| `timestamp` | JSON string, ISO 8601 with millisecond precision (`"2026-04-10T12:34:56.789Z"`) |
| `timestamp_ntz` | JSON string, ISO 8601 without zone |
| `struct` | Nested JSON object with min/max for leaf fields only |
| `array` / `map` | Not represented |

Two gotchas:

1. **Strings are truncated** in the same sense as Iceberg — writers
   may write a prefix. Same guidance applies.
2. **Long values exceed JSON number safety.** When reading `long`
   min/max for id columns, use a BigInt-aware JSON parser or treat
   the field as a string. JavaScript `JSON.parse` silently loses
   precision above `2^53`.

### 3.6 Checkpoints

`_last_checkpoint` contains:

```json
{
  "version": 10,
  "size": 5,
  "parts": 1,
  "sizeInBytes": 23456,
  "numOfAddFiles": 3,
  "checksum": "..."
}
```

The checkpoint parquet file contains the flattened active state at
that version. Reading it once is much cheaper than replaying 10
JSON commit files. The reader replays only the JSON commits with
version > `_last_checkpoint.version`.

Multi-part checkpoints (`parts > 1`) exist for huge tables; read
all parts.

### 3.7 Deletion vectors — do not overcount

Recent Delta versions support deletion vectors: instead of
rewriting a file when rows are deleted, the writer creates a
side-file marking the deleted row positions. The original data
file remains live.

In the `add` action, this appears as:

```json
"deletionVector": {
  "storageType": "u",
  "pathOrInlineDv": "...",
  "offset": 1,
  "sizeInBytes": 34,
  "cardinality": 4096
}
```

**The table's live row count is `Σ numRecords − Σ deletionVector.cardinality`
across add actions that have a deletion vector**. Forgetting this
overcounts rows by up to ~40% on a heavily-deleted table and is
the single most common Delta reader bug.

Separately, `deletionVector.cardinality` powers the §7.8 DV
accumulation cost recommendation.

### 3.8 Protocol and table features

`protocol` action:

```json
{
  "protocol": {
    "minReaderVersion": 3,
    "minWriterVersion": 7,
    "readerFeatures": ["deletionVectors", "liquidClustering"],
    "writerFeatures": ["deletionVectors", "liquidClustering", "rowTracking"]
  }
}
```

Rules:
- If `minReaderVersion >= 3`, `readerFeatures` lists the features a
  reader must support. If the reader doesn't implement one, it
  must **refuse** the table, not silently skip.
- `liquidClustering` in features means the table is using liquid
  clustering (no `partitionColumns`). Look at
  `domainMetadata[domain=delta.liquid]` for clustering columns.
- `columnMapping` mode means physical parquet column names differ
  from logical schema names. `metaData.configuration` holds
  `delta.columnMapping.mode` (`name` or `id`) and the
  `metaData.schemaString` carries the physical names.

### 3.9 Liquid clustering (replaces partitioning)

When `liquidClustering` is enabled:
- `metaData.partitionColumns` is empty.
- Clustering columns live in `metaData.configuration` under
  `delta.clusteringColumns`, or in a `domainMetadata` entry.
- `OPTIMIZE` rewrites files to cluster on those columns.
- For the profile, treat clustering columns the same way you'd
  treat partition columns for overlap-ratio calculations (§9.5 of
  the proposal): per-file `minValues`/`maxValues` on a clustering
  column tell you how much overlap exists.

### 3.10 Common Delta table properties

From `metaData.configuration`:

| Property | Meaning |
|---|---|
| `delta.targetFileSize` | Target file size; small-file threshold |
| `delta.tuneFileSizesForRewrites` | Adaptive sizing |
| `delta.dataSkippingNumIndexedCols` | How many leading columns have stats |
| `delta.checkpointInterval` | How often to checkpoint |
| `delta.logRetentionDuration` | Log retention TTL |
| `delta.deletedFileRetentionDuration` | Tombstone retention for VACUUM |
| `delta.enableDeletionVectors` | Whether DVs are active |
| `delta.enableChangeDataFeed` | Whether CDF is active |
| `delta.columnMapping.mode` | `none` / `id` / `name` |
| `delta.bloomFilterIndexes.<col>.enabled` | Bloom index on that column |

---

## 4. Apache Hudi

Hudi is the most complex of the three. Ship it after Iceberg and
Delta.

### 4.1 Two table types

| Type | Write semantics | Read semantics |
|---|---|---|
| **Copy-on-Write (CoW)** | Each upsert rewrites whole base file | Read base file only |
| **Merge-on-Read (MoR)** | Upsert writes a delta log file | Read base + reconcile log on read |

The type is set in `.hoodie/hoodie.properties` under
`hoodie.table.type`. Profile semantics differ (see §4.6).

### 4.2 File layout on disk

```
s3://bucket/warehouse/db/table/
├── .hoodie/
│   ├── hoodie.properties
│   ├── <instant-time>.commit              # CoW
│   ├── <instant-time>.deltacommit         # MoR
│   ├── <instant-time>.clean
│   ├── <instant-time>.rollback
│   ├── <instant-time>.compaction
│   ├── <instant-time>.clustering
│   ├── <instant-time>.replacecommit
│   ├── archived/                          # older instants
│   └── metadata/                          # the metadata table
│       ├── files/
│       ├── column_stats/
│       ├── bloom_filter_index/
│       └── record_index/
├── country=US/
│   ├── <fileId>_<instant>_<suffix>.parquet    # base files (NOT READ)
│   └── .<fileId>_<instant>.log.<number>       # MoR log files (NOT READ)
└── country=IN/
    └── ...
```

### 4.3 The timeline

Every state change appears as a triple of files named
`<instant-time>.<action>[.<state>]`:

| Action | Meaning |
|---|---|
| `commit` | CoW write finished |
| `deltacommit` | MoR write finished (delta log appended) |
| `compaction` | MoR log files compacted into new base files |
| `clustering` / `replacecommit` | Files rewritten for layout |
| `clean` | Old files deleted |
| `rollback` | Previous instant rolled back |
| `restore` | Rolled back to an older instant |
| `savepoint` | Marked instant as protected from cleaning |

States: `requested` → `inflight` → `completed`. Only completed
instants produce the final file name without a state suffix. Read
only completed instants.

### 4.4 Metadata table — the fast path

Hudi's metadata table is itself a Hudi table, living under
`.hoodie/metadata/`. It is required-enabled for cheap profiling
(`hoodie.metadata.enable = true` in `hoodie.properties`).

Relevant partitions:

| Partition | Contents |
|---|---|
| `files` | Per-partition listing of live base files and log files with size and instant time |
| `column_stats` | Per-file per-column min/max/null count/total count |
| `bloom_filter_index` | Per-file bloom filters for bloom-indexed columns |
| `record_index` | Record-key → file-id mapping (when RLI enabled) |

The `column_stats` partition is the one that matters for the
profile. Each row looks approximately like:

| Field | Meaning |
|---|---|
| `file_name` | Data file this row describes |
| `column_name` | Column |
| `min_value` | Per-type encoded min |
| `max_value` | Per-type encoded max |
| `null_count` | Null rows in this file |
| `value_count` | Total rows in this file (including nulls) |
| `total_size` | Column byte size |
| `total_uncompressed_size` | Uncompressed column byte size |

Aggregation is the same reducer as Iceberg/Delta, grouped by
column across all files.

### 4.5 If metadata table is disabled

If `hoodie.metadata.enable = false`, the reader must fall back to
reading parquet footers for each base file. This is **slower but
still scan-free** — footers are cheap. v1 of the altimate reader
should require metadata-table-enabled and surface a clear error
if it is not; the footer path is an explicit optional extension.

### 4.6 CoW vs MoR row counting

**CoW**: `table_row_count = Σ file.value_count` across the latest
committed file groups. Each file group has exactly one base file
at any time.

**MoR**: `table_row_count = base_row_count + log_row_count −
tombstones`. The metadata table's `files` partition exposes log
file sizes and instant times, and the `column_stats` partition
can include stats for log files. For v1, treat log file stats as
an upper bound; true reconciliation requires replaying the log,
which is outside the metadata-only path. Flag MoR tables with
stale compaction (§4.7) prominently.

### 4.7 Write amplification signals

- **CoW** — look at `.commit` files and compute bytes rewritten /
  table bytes per commit. If 40% of the table rewrites per commit,
  the customer is paying 40% of full-table cost on every commit
  (proposal §7.9).
- **MoR** — look at the ratio of log file size to base file size
  per file group. When the ratio crosses ~1.0–1.5, read cost has
  roughly doubled and compaction is overdue.

Both signals come from the `files` metadata partition plus the
timeline. No data file reads.

### 4.8 Record-level index (when enabled)

If the record index partition is present in the metadata table, the
reader can cheaply answer "does this table have a primary key?"
and "which column is it?" by inspecting the index definition. This
feeds into the candidate-key detection in the profile without any
aggregation.

---

## 5. Catalogs — how to find a table

A catalog is the "where is `metadata.json` / `_delta_log` /
`.hoodie` for `db.schema.table`?" service. The reader must support
multiple catalog protocols.

| Catalog | Protocol | Iceberg | Delta | Hudi | Notes |
|---|---|---|---|---|---|
| **Filesystem** (`HadoopCatalog`, direct path) | Walk directories | Yes | Yes | Yes | Simplest. Point at a root path; tables are subdirs with `metadata/` or `_delta_log/` or `.hoodie/`. |
| **REST** (Iceberg REST spec) | HTTPS | Yes | No | No | Apache Polaris, Lakekeeper, Project Nessie, Unity Catalog OSS all implement this. The standard protocol going forward. |
| **AWS Glue** | AWS SDK | Yes | Yes (via symlink manifests) | Yes | Most common legacy in AWS shops. Requires `glue:GetTable`, `glue:GetDatabase`. Lake Formation grants may also be needed. |
| **Hive Metastore (HMS)** | Thrift | Yes | Yes (via symlink manifests) | Yes | Legacy but ubiquitous. |
| **Unity Catalog (OSS and managed)** | REST | Yes | Yes | Limited | Databricks-governed namespaces. OSS version speaks Iceberg REST. |
| **Polaris** | Iceberg REST | Yes | No | No | Snowflake's open-sourced catalog. |
| **Nessie** | REST | Yes | No | No | Git-like branching over Iceberg. |

Catalog resolution returns a table-root path. From there the reader
is catalog-agnostic — the same Iceberg / Delta / Hudi code runs
regardless of how the table was found.

### 5.1 Identifying the format from the path

Given only a path, detect format by probing:

```
<path>/metadata/vN.metadata.json   → Iceberg
<path>/_delta_log/                 → Delta
<path>/.hoodie/hoodie.properties   → Hudi
```

Probe in that order. Do not assume.

---

## 6. What the reader CAN compute from metadata alone

| Output | From |
|---|---|
| Exact row count | Iceberg `record_count` / Delta `numRecords` − DVs / Hudi `value_count` |
| Exact byte size | Iceberg `file_size_in_bytes` / Delta `size` / Hudi `total_size` |
| Exact per-column null fraction | Iceberg `null_value_counts` / Delta `nullCount` / Hudi `null_count` |
| Exact per-column min / max | Iceberg `lower_bounds` / `upper_bounds` / Delta `minValues` / `maxValues` / Hudi `min_value` / `max_value` |
| Partition layout and per-partition sizes | Manifest `partition` tuples / Delta `partitionValues` / Hudi metadata `files` |
| Freshness (last commit) | Iceberg snapshot ts / Delta `commitInfo.timestamp` / Hudi instant time |
| Commit history | Iceberg `snapshot-log` / Delta `_delta_log/` listing / Hudi timeline |
| Per-column storage bytes | Iceberg `column_sizes` / Delta (footer fallback) / Hudi `column_stats.total_size` |
| Schema and schema history | Iceberg `schemas` / Delta `metaData` history / Hudi `hoodie.properties` + latest commit |
| Partition spec evolution | Iceberg `partition-specs` / Delta `metaData.partitionColumns` / Hudi single spec |
| Clustering / sort order | Iceberg `sort-orders` + `default-spec-id` / Delta `clusteringColumns` / Hudi clustering plan |
| Declared table properties | All three surface these natively |
| File count + size distribution | Counted and histogrammed at read time |
| Overlap ratio on clustered columns | Derived from per-file bounds |
| Snapshot / version bloat | Derived from retained snapshots + reachable data file union |
| Deletion-vector accumulation (Delta) | `deletionVector.cardinality` per file |
| Write amplification (Hudi CoW, MoR log ratio) | Timeline + metadata `files` partition |

---

## 7. What the reader CANNOT compute from metadata alone

| Output | Why | How to get it |
|---|---|---|
| **Distinct count (NDV / HLL)** | Writers do not store per-file distinct counts | Warehouse aggregation (`APPROX_COUNT_DISTINCT`) |
| **Top-K values** | Not in the metadata | Warehouse aggregation (`APPROX_TOP_COUNT` / `GROUP BY` + `LIMIT`) |
| **Quantiles / percentiles** | Not in the metadata | Warehouse aggregation (`APPROX_QUANTILES`) |
| **Length statistics on strings** | Not in the metadata | Warehouse aggregation (`MIN/MAX/AVG(LENGTH(col))`) |
| **Format detection (regex `is_email`, `is_uuid`, …)** | Requires row-level inspection | Sampling (deferred) |
| **Functional dependency detection beyond declared constraints** | Requires row-level inspection | Warehouse aggregation |
| **Top-of-distribution examples ("show me a row")** | No row data is ever read | Sampling (deferred) |
| **Free-text column content summaries** | No row data is ever read | Sampling + LLM |

**If the user asks for any of the above, say so.** Do not claim the
reader can produce them. The escape hatches are warehouse-aggregation
queries (the other half of the profiling plan) and deferred sampling.

---

## 8. Canonical `ProfileSnapshot` shape

Single shape across all three formats. Extend as needed; never
narrow per-format.

```ts
interface ProfileSnapshot {
  table: {
    catalog: string
    namespace: string
    name: string
    format: 'iceberg' | 'delta' | 'hudi'
    format_version: string           // '2', '7', 'cow', 'mor', etc.
    physical_type: 'table' | 'view' | 'materialized_view' | 'external'
    location: string
    fingerprint: string              // snapshot id / version / instant
    last_commit_ts: string           // ISO 8601
    row_count: number                // exact when possible
    row_count_is_estimate: boolean
    bytes: number
    file_count: number
    partition_columns: string[]
    clustering_columns: string[]
    sort_order: Array<{column: string, direction: 'asc' | 'desc', nulls_first: boolean}>
    table_properties: Record<string, string>
    schema: Array<ColumnSchema>
  }
  columns: Record<string, ColumnStats>
  partitions: Array<PartitionStats>
  files: {
    count: number
    total_bytes: number
    size_histogram: Array<{bucket: string, count: number, bytes: number}>
    target_file_size_bytes: number | null
    small_file_count: number
    small_file_bytes: number
  }
  snapshots: {
    retained_count: number
    oldest_ts: string
    newest_ts: string
    reachable_bytes_at_default_horizon: number
    orphan_bytes_candidate: number
  }
  clustering: {
    column_set: string[] | null
    overlap_ratio: number | null
    clustering_depth: number | null
  }
  deletion_vectors: {
    total_dv_cardinality: number
    dv_fraction: number
  } | null
  write_amplification: {
    kind: 'cow' | 'mor' | null
    cow_rewrite_ratio: number | null
    mor_log_to_base_ratio: number | null
  }
  warnings: string[]                 // human-readable issues found during the walk
}

interface ColumnStats {
  column_id: number
  name: string
  type: string                       // canonical Iceberg-like type string
  nullable: boolean
  null_count: number
  value_count: number
  null_fraction: number
  storage_bytes: number | null
  lower_bound: unknown | null        // decoded per type (§2.5 / §3.5)
  upper_bound: unknown | null
  bound_is_truncated: boolean        // true for strings/binary
}

interface PartitionStats {
  spec_id: number
  values: Record<string, unknown>
  row_count: number
  byte_count: number
  file_count: number
}
```

Two rules the reducer must hold:

1. **If a field cannot be filled, set it to `null` and push a
   warning.** Never fabricate.
2. **`row_count_is_estimate` is only `false` when the underlying
   format guarantees exactness** (no deletion vectors subtracted,
   no MoR log reconciliation pending, no metadata table disabled
   on Hudi). Otherwise `true`.

---

## 9. Query-generation guardrails

When generating SQL against a lakehouse table, apply these rules.

### 9.1 Partition predicates are mandatory for large tables

Before emitting any `SELECT` against a lakehouse table:
1. Read the profile.
2. If `bytes > 10 GB` and `partition_columns` is non-empty, the
   generated query **must** include a predicate on at least one
   partition column.
3. If the table is configured with `require_partition_filter` (BQ
   semantics, surfaced in `table_properties`) or equivalent, the
   predicate requirement applies regardless of size.

### 9.2 Realistic time ranges

If a timestamp column is referenced and the user said "recent",
"last week", "yesterday", etc.:
- Read the column's `upper_bound` from the profile.
- Interpret the user's time phrase **relative to the column's
  max timestamp**, not relative to `CURRENT_TIMESTAMP`. A table
  that last saw data 6 months ago has no "last 7 days" rows
  against `NOW()`.
- If the column's max is more than 24 hours stale, surface a
  warning in the response.

### 9.3 Enum awareness

If a categorical column is referenced in a `WHERE` clause:
- If the reader has the column's `lower_bound` / `upper_bound` and
  the range is small, trust them.
- If the user says "status = 'completed'" and the profile's
  `upper_bound` is `'COMPLETE'`, use the literal from the profile,
  not the user's phrasing. Tell the user you corrected it.

### 9.4 Null handling

If a column has `null_fraction > 0.2`, wrap references in
`COALESCE(col, <default>)` when the default is obvious (0 for
numerics, empty string for text). Note the default in the response.

### 9.5 Never invent a column

The schema in the profile is authoritative. If the user references
a column that is not in `schema`, ask — do not guess a nearby
column name. Hallucination control on lakehouse schemas is the
single biggest value of having the profile in context.

---

## 10. Cost-lens outputs

The reader produces these directly from the metadata walk, at no
additional cost. Each maps to a dollar bucket from the proposal.

| Signal | Source fields | Fix | Proposal ref |
|---|---|---|---|
| Small-file count and byte tail | File size distribution | `OPTIMIZE` / `rewrite_data_files` / `run_clustering` | §7.2 |
| Snapshot bloat and orphan bytes | Reachable set union across retained snapshots | `expire_snapshots` + `VACUUM` | §7.3 |
| Partition skew | Per-partition row counts, skew metric | New partition spec or evolution | §7.4 |
| Clustering overlap ratio | Per-file bounds on clustered columns | `ZORDER BY` / re-cluster | §7.5 |
| Cold columns | `column_sizes` joined to query history | Split table / lifecycle policy | §7.6 |
| Missing / unused indexes | Present index descriptors in metadata | `CREATE BLOOM FILTER INDEX` / `ALTER TABLE` | §7.7 |
| DV accumulation (Delta) | `deletionVector.cardinality` / `numRecords` | `OPTIMIZE` with DV reconciliation | §7.8 |
| DV accumulation (Iceberg v3) | Delete manifest `record_count` / data manifest `record_count` | `rewrite_data_files` to compact and drop delete files | §7.8 |
| Hudi CoW write amplification | Per-commit rewrite fraction from timeline | Tune partition or switch to MoR | §7.9 |
| Hudi MoR log-to-base ratio | Metadata `files` partition | `run_compaction` | §7.9 |

---

## 11. Pitfalls — the things that bite

### 11.1 Iceberg partition spec evolution
Decoding `partition` tuples against the wrong spec silently
misreports partition layout. Always use the manifest's
`partition_spec_id`, not `default-spec-id`.

### 11.2 Iceberg bound truncation
String and binary bounds may be prefixes. Never claim a string
`upper_bound` is an exact max; use it for ordering only.

### 11.3 Delta stats as JSON-inside-JSON
`add.stats` is a JSON **string** inside the JSON commit. Parse
twice. Empty string means stats were not emitted; fall back or
skip the file.

### 11.4 Delta long precision loss
`minValues` / `maxValues` for `long` columns exceed JavaScript's
safe integer range. Use BigInt-aware parsing or treat as strings.

### 11.5 Delta deletion vectors
**Always subtract DV cardinality from row counts.** Forgetting
this overcounts by up to ~40%. This is the #1 Delta reader bug.

### 11.6 Bounds are themselves PII
The min/max of an `email` column is a real email address. Apply
the same PII gates to bounds as to top-K values. Never assume
"stats only" means "safe by default".

### 11.7 Hudi without metadata table
Without `hoodie.metadata.enable = true`, cheap profiling is
impossible. Do not silently fall back to parquet footer scans in
v1 — surface the error.

### 11.8 Hudi MoR reconciliation
MoR row counts are an upper bound until the log is reconciled.
Mark them estimated and surface a compaction recommendation.

### 11.9 Schema evolution
All three formats allow adding and dropping columns. The **current
schema** may not describe files written under an older schema.
Resolve column ids (Iceberg) or column mapping (Delta) before
joining stats across files — never join by name alone when
columnMapping is on.

### 11.10 Column mapping (Delta)
When `delta.columnMapping.mode` is `id` or `name`, the parquet
physical column names differ from the logical schema. Use the
mapping to translate field ids → physical names when reading
parquet footers as a fallback path.

### 11.11 Cross-catalog credential scopes
Reading a Glue-registered Iceberg table requires Lake Formation
grants on top of S3 IAM. A read that succeeds at S3 can still
fail at Glue. Fail loudly with the exact permission missing.

### 11.12 Small-files metric on partitioned streaming writers
Streaming writers (Kafka / Kinesis → Iceberg or Delta) often
produce one small file per micro-batch per partition. The
resulting small-file count can be in the hundreds of thousands.
Profile walkers must paginate manifests to avoid OOM.

### 11.13 S3 LIST consistency
Some catalogs are filesystem-based and require LIST to find the
current `metadata.json`. LIST on S3 is strongly consistent as of
2020, but on older S3-compatible stores (MinIO before 2020,
older Ceph RGW) it may lag. Trust the catalog pointer over
directory listing where possible.

---

## 12. Quick format comparison

| Dimension | Iceberg | Delta | Hudi |
|---|---|---|---|
| Metadata root | `metadata/metadata.json` | `_delta_log/` | `.hoodie/` |
| Per-file stats location | Manifest files (Avro) | `add.stats` JSON in commits | `.hoodie/metadata/column_stats` |
| Stats format | Binary, type-encoded | JSON, type-hinted | Typed values in a Hudi table |
| Exact row count | Yes | Yes (minus DVs) | Yes (CoW); upper bound (MoR without reconciliation) |
| Partition metadata | Manifest `partition` tuples | `add.partitionValues` | metadata `files` partition |
| Schema evolution | Via `schemas` array + column ids | Via `metaData.schemaString` + column mapping | Via commit metadata |
| Snapshot / version model | Snapshots with lineage | Monotonic versions | Instants on a timeline |
| Primary catalogs | Filesystem, REST, Glue, HMS, Unity, Polaris, Nessie | Filesystem, Unity, HMS | Filesystem, Glue, HMS |
| Deletion model (2026) | Positional / equality delete files, v3 DVs | Deletion vectors (default in recent versions) | Delete commit via timeline |
| Clustering model | Sort orders + v3 partition stats | Liquid clustering or Z-order | Clustering service |
| Streaming-first | No | Secondary | Yes |

---

## 13. Further reading

- **Proposal docs** (the "why" for altimate specifically):
  - `~/.claude/plans/open-table-stats-proposal.md` — the full
    feature proposal, including tiering, cost lens, and build
    order.
  - `~/.claude/plans/warehouse-profiling-context.md` — the broader
    profiling plan this doc's feature is carved from.
  - `~/.claude/plans/lakehouse-reader-language-decision.md` —
    reader-library language decision (DuckDB vs dual TS/Python).
  - `~/.claude/plans/data-platform-initiatives-landscape.md` —
    storage/compute/consumption layered view.

- **Upstream specifications** (the definitive "what" for the
  formats themselves):
  - Apache Iceberg spec: <https://iceberg.apache.org/spec/>
  - Delta Lake protocol: <https://github.com/delta-io/delta/blob/master/PROTOCOL.md>
  - Apache Hudi concepts: <https://hudi.apache.org/docs/concepts>

When in doubt about a field or a behavior, the upstream spec is
authoritative. This document is a digest for day-to-day reader
work, not a replacement for the spec.
