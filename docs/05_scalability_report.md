# Phase 5 --- Scalability Report (Large Dataset Round)

**Project:** Netflix Streaming Database\
**DBMS:** PostgreSQL 18.6\
**Seed database:** `netflix_db`\
**Large database:** `netflix_large_db`\
**Benchmark:** Average execution time across 3 runs\
**Large workload:** Optimized queries in `sql/06_optimized_queries.sql`

------------------------------------------------------------------------

## 1. Executive Summary

The Phase 4 optimized workload was tested against the faculty-provided
large dataset, approximately 20× the seed data. The large database
contains **4,012,819 viewing-activity rows**, **2,657,600 invoices**,
**1,500,000 profiles**, and **500,000 accounts**.

**29 of the 30 optimized queries meet their Phase 5 latency targets.**
All real-time/member-facing queries, all interactive queries, and all
analytics queries pass. W05 also passes. **W04 is the only query that
misses its target:** its three-run average is **4,759.740 ms**, while
the target is under 2,000 ms.

The W04 plan indicates that repeated foreign-key validation for 424,960
inserted invoices is a major part of the write cost. A diagnostic
ordering rewrite was tested, but it improved execution time by only
about 0.5%; it was not adopted as a fix. Referential integrity was not
weakened to obtain an artificial pass. W04 therefore remains an
explicitly documented target miss.

A monthly RANGE-partitioned copy of `viewing_activity` was created. It
contains the same 4,012,819 rows as the original table. An
`EXPLAIN (ANALYZE)` query restricted to July 2026 scanned only the July
2026 partition, demonstrating partition pruning.

## 2. Large Dataset Setup and Validation

A separate database, `netflix_large_db`, was created so the seed
database remained unchanged. The schema was applied using
`sql/01_schema.sql`. The large-data loader,
`sql/02_load_data_large.sql`, was created from the existing loader by
changing only the CSV source folder from `seed_data/` to `large_data/`.
Then `sql/05_indexes.sql` was executed and `ANALYZE` was run.

The load completed successfully. The following row counts were verified:

  Table                  Rows loaded
  -------------------- -------------
  `plans`                          4
  `accounts`                 500,000
  `profiles`               1,500,000
  `genres`                        15
  `titles`                    60,000
  `title_genres`             119,166
  `episodes`                 400,000
  `viewing_activity`       4,012,819
  `ratings`                  674,605
  `my_list`                1,199,989
  `invoices`               2,657,600

Only the optimized workload, `sql/06_optimized_queries.sql`, was run on
the large database. The original, unoptimized 30-query workload was not
run on the large dataset, as required.

## 3. Performance Results --- All 30 Queries

All times are average execution times in milliseconds across three runs.
Growth is calculated as:

`Growth = Optimized on large ÷ Optimized on seed`

The target column uses the relevant Phase 5 query-group threshold.

  ----------------------------------------------------------------------------------
     Query      Optimized   Optimized    Growth    Target    Meets    If not, what
                  on seed    on large                (ms)   target?   changed?
                     (ms)        (ms)                                 
  ----------- ----------- ----------- --------- --------- ----------- --------------
      R01           0.195       0.096     0.49×         5    PASS     ---

      R02           0.117       0.132     1.13×         5    PASS     ---

      R03           1.017      16.525    16.25×       250    PASS     ---

      R04           0.693      10.533    15.20×       250    PASS     ---

      R05           0.369       4.661    12.63×       250    PASS     ---

      R06           0.288       0.205     0.71×         5    PASS     ---

      R07           0.037       0.040     1.08×         5    PASS     ---

      R08           3.319      62.057    18.70×     5,000    PASS     ---

      R09          26.017     350.059    13.46×     5,000    PASS     ---

      R10           0.138       0.046     0.33×         5    PASS     ---

      R11           5.805      43.189     7.44×       250    PASS     ---

      R12           2.236      18.975     8.49×     5,000    PASS     ---

      R13          18.630      10.454     0.56×       250    PASS     ---

      R14          39.780     351.673     8.84×     5,000    PASS     ---

      R15           8.080      60.717     7.51×     5,000    PASS     ---

      R16         241.419   2,907.137    12.04×     5,000    PASS     ---

      R17          10.994      83.927     7.63×     5,000    PASS     ---

      R18          33.706     964.059    28.60×     5,000    PASS     ---

      R19          36.677     334.933     9.13×     5,000    PASS     ---

      R20           4.945      54.794    11.08×     5,000    PASS     ---

      R21           0.668      15.164    22.70×       250    PASS     ---

      R22           0.134       1.481    11.05×       250    PASS     ---

      R23          18.901      19.341     1.02×       250    PASS     OFFSET
                                                                      retained; no
                                                                      keyset rewrite
                                                                      was made.

      R24           0.121       0.057     0.47×         5    PASS     ---

      R25           0.956       6.881     7.20×       250    PASS     ---

      W01           1.423       0.146     0.10×         5    PASS     ---

      W02           1.056       1.431     1.36×         5    PASS     ---

      W03           0.879       0.842     0.96×         5    PASS     ---

      W04         171.705   4,759.740    27.72×     2,000  **MISS**   Ordering by
                                                                      `account_id`
                                                                      was tested;
                                                                      only \~0.5%
                                                                      faster. No
                                                                      effective fix
                                                                      yet.

      W05          20.714     645.473    31.16×     2,000    PASS     ---
  ----------------------------------------------------------------------------------

### 3.1 Target summary by query group

  --------------------------------------------------------------------------
  Query group     Queries              Target        Passed      Result
  --------------- ------------- ------------- ------------- ----------------
  Real-time /     R01, R02,           \< 5 ms           9/9       PASS
  member-facing   R06, R07,                                 
                  R10, R24,                                 
                  W01, W02, W03                             

  Interactive     R03, R04,         \< 250 ms           9/9       PASS
  rows, search    R05, R11,                                 
  and ops         R13, R21,                                 
                  R22, R23, R25                             

  Reports and     R08, R09,       \< 5,000 ms         10/10       PASS
  analytics       R12, R14,                                 
                  R15, R16,                                 
                  R17, R18,                                 
                  R19, R20                                  

  Batch jobs      W04, W05        \< 2,000 ms           1/2     PARTIAL

  **Overall**     **All 30                ---     **29/30**   **29 PASS, 1
                  queries**                                      MISS**
  --------------------------------------------------------------------------

R16 is the slowest successful read query at 2,907.137 ms. It remains
below the 5,000 ms analytics threshold, but has less headroom than the
other read queries and should be monitored.

## 4. Growth Analysis

The `viewing_activity` table grew from 200,401 to 4,012,819 rows, a
factor of approximately **20.02×**. Query execution time did not grow
uniformly because queries use different access paths and process
different numbers of rows.

### 4.1 Stayed about the same or improved (growth below approximately 2×)

  -----------------------------------------------------------------------
  Queries                             Observed growth
  ----------------------------------- -----------------------------------
  R01, R02, R06, R07, R10, R13, R23,  0.10× to 1.36×
  R24, W01, W02, W03                  

  -----------------------------------------------------------------------

These queries stayed close to their seed timings or became faster in the
measured runs. Selective index lookups and operations that touch a small
number of matching rows do not necessarily become 20× slower when the
total table becomes 20× larger. Index access generally grows much more
slowly than a full-table scan. Some measurements below 1× can also be
caused by cache state and normal run-to-run variation; they do not mean
that a larger database is inherently faster.

**R23 pagination note:** R23 still uses `OFFSET`; it was not replaced
with keyset pagination. Its measured time is 19.341 ms on large data
versus 18.901 ms on seed data. OFFSET can become more expensive on
deeper pages because the database must walk past skipped rows. If keyset
pagination is introduced later, the cursor must be built from the actual
last row returned by the previous page, using every column in the
query's deterministic `ORDER BY` (including a unique tie-breaker if
required). The exact cursor predicate must match that ordering. No
keyset cursor value was invented or used in this experiment.

### 4.2 Grew substantially, but remained within target

  -----------------------------------------------------------------------
  Queries                             Observed growth
  ----------------------------------- -----------------------------------
  R03, R04, R05, R08, R09, R11, R12,  7.20× to 18.70×
  R14, R15, R16, R17, R19, R20, R22,  
  R25                                 

  -----------------------------------------------------------------------

These queries grew substantially as more rows qualified for retrieval,
filtering, joins, or aggregation. Their optimized access paths kept
their absolute execution times within their Phase 5 thresholds. R16
deserves attention because it takes 2,907.137 ms, using more than half
of the 5,000 ms analytics budget.

### 4.3 Grew more than 20×

  ----------------------------------------------------------------------------
       Query              Growth    Large-data        Target Interpretation
                                          time               
  ---------------- ------------- ------------- ------------- -----------------
        R18               28.60×    964.059 ms      5,000 ms More
                                                             scale-sensitive
                                                             work, but still
                                                             within analytics
                                                             target.

        R21               22.70×     15.164 ms        250 ms Growth ratio is
                                                             high, but
                                                             absolute latency
                                                             remains low.

        W04               27.72×  4,759.740 ms      2,000 ms Batch target
                                                             missed; see the
                                                             execution-plan
                                                             investigation
                                                             below.

        W05               31.16×    645.473 ms      2,000 ms Write workload
                                                             grew sharply but
                                                             remains within
                                                             target.
  ----------------------------------------------------------------------------

A growth ratio above 20× does not automatically mean a target failure.
R18, R21, and W05 pass their absolute thresholds. W04 is the only query
where the high growth ratio is accompanied by a target miss.

## 5. What Broke at Scale --- W04 Execution-Plan Investigation

### 5.1 Workload and symptom

W04 inserts a July 2026 invoice for each account whose status is
`ACTIVE`. It joins `accounts` to `plans` to retrieve the monthly plan
price. On the large dataset, **424,960 active accounts** qualify.

  Measurement                          Result
  ---------------------------- --------------
  W04 seed average                 171.705 ms
  W04 large average (3 runs)     4,759.740 ms
  Required batch target           \< 2,000 ms
  Target status                      **MISS**

### 5.2 Original plan diagnosis (before)

The saved W04 `EXPLAIN (ANALYZE, BUFFERS, WAL, SUMMARY)` output showed:

  -----------------------------------------------------------------------
  Plan component                      Observation
  ----------------------------------- -----------------------------------
  `accounts` access                   Sequential scan with
                                      `status = 'ACTIVE'` filter;
                                      approximately 424,960 rows qualify.

  `plans` access                      Small lookup against only four plan
                                      rows.

  Join                                Not the dominant cost.

  Foreign-key trigger                 `fk_invoices_account` invoked
                                      424,960 times; captured trigger
                                      times were approximately 1.6--2.2
                                      seconds.

  Total execution time in captured    Approximately 4.35--5.21 seconds.
  plans                               
  -----------------------------------------------------------------------

The important bottleneck is repeated foreign-key validation during a
very large insert. The account scan and join are not the main source of
delay. An index on `accounts.status` was not added blindly:
approximately 85% of accounts are active, so a sequential scan can be an
appropriate plan when most of the table must be read.

### 5.3 Diagnostic ordering rewrite (after experiment, not adopted)

A diagnostic version ordered source rows by `account_id` before
inserting:

``` sql
BEGIN;

EXPLAIN (ANALYZE, BUFFERS, WAL, SUMMARY)
INSERT INTO invoices
    (invoice_id, account_id, billing_period_start, amount_inr, status, paid_at)
SELECT
    90000000 + a.account_id,
    a.account_id,
    DATE '2026-07-01',
    p.monthly_price_inr,
    'PAID',
    TIMESTAMPTZ '2026-07-01 06:00:00+05:30'
FROM accounts a
JOIN plans p ON p.plan_id = a.plan_id
WHERE a.status = 'ACTIVE'
ORDER BY a.account_id;

ROLLBACK;
```

The diagnostic plan used an account primary-key index scan and a
nested-loop join with Memoize for plan lookups.

  Diagnostic plan component                        Measured result
  ------------------------------- --------------------------------
  Source-side subquery                                  384.570 ms
  Nested-loop portion                                   350.129 ms
  Memoize hits / misses                                424,956 / 4
  `fk_invoices_account` trigger     2,092.296 ms for 424,960 calls
  Total execution time                                4,734.277 ms

  Comparison                         Execution time
  -------------------------------- ----------------
  Original W04 benchmark average       4,759.740 ms
  Ordered diagnostic execution         4,734.277 ms
  Approximate improvement                      0.5%

The ordering experiment did not materially improve W04 and still missed
the 2,000 ms target. It is therefore **not presented as a successful
fix** and was not adopted in `sql/06_optimized_queries.sql`.

### 5.4 Decision and production mitigation

The original workload query and foreign-key constraints were retained.
Constraints or triggers were not disabled, and no artificial PASS was
recorded.

For production, the recommended next step is to run invoice generation
as an asynchronous, monitored billing job and process it in controlled
batches. This can reduce the duration and operational impact of one
large transaction, but it must be benchmarked to establish whether total
work meets the target. Monitor foreign-key trigger time, WAL volume,
lock duration, and transaction latency. Invoice partitioning by billing
period can be evaluated separately, after validating the foreign-key
design and PostgreSQL partitioned-table constraint requirements.

**Final W04 status: unresolved target miss, investigated and
transparently reported.** The original raw plan is retained in
`benchmarks/results/large/`. The ordering experiment's diagnostic
measurements are recorded above; it was not adopted because it did not
solve the bottleneck.

## 6. Storage Measurements

Database size was measured using PostgreSQL's `pg_database_size`.
Per-table values are rounded. Relation totals may differ slightly from
the sum of table and index figures because relation totals can include
TOAST storage and rounding.

### 6.1 Total database size

  Database                       Total database size
  ---------------------------- ---------------------
  Seed (`netflix_db`)                          87 MB
  Large (`netflix_large_db`)                1,560 MB
  Large ÷ seed                            **17.93×**

The database grew approximately 17.93× in total size, broadly consistent
with the approximately 20× increase in row count. Fixed-size reference
tables, database overhead, indexes, and page allocation mean that
storage growth need not exactly match row-count growth.

### 6.2 Table data versus index storage

  --------------------------------------------------------------------------------------
  Table                Seed table       Seed Seed total      Large      Large      Large
                             data    indexes            table data    indexes      total
  -------------------- ---------- ---------- ---------- ---------- ---------- ----------
  `viewing_activity`        13 MB      23 MB      35 MB     249 MB     454 MB     703 MB

  `invoices`             7,824 kB   8,120 kB      16 MB     152 MB     148 MB     300 MB

  `profiles`             4,864 kB   5,240 kB  10,136 kB      95 MB     102 MB     197 MB

  `accounts`             3,032 kB   4,616 kB   7,680 kB      54 MB      97 MB     151 MB

  `my_list`              2,600 kB   1,328 kB   3,960 kB      51 MB      26 MB      77 MB

  `ratings`              2,048 kB     760 kB   2,840 kB      38 MB      14 MB      53 MB

  `episodes`             1,360 kB   1,368 kB   2,760 kB      27 MB      26 MB      52 MB

  `titles`                 288 kB     360 kB     680 kB   5,888 kB   4,968 kB      11 MB

  `title_genres`           216 kB     304 kB     552 kB   4,224 kB   5,264 kB   9,520 kB

  `genres`                   8 kB      32 kB      40 kB       8 kB      32 kB      40 kB

  `plans`                    8 kB      32 kB      40 kB       8 kB      32 kB      40 kB
  --------------------------------------------------------------------------------------

`viewing_activity` is the largest relation. On the large database it
occupies approximately **703 MB**, comprising approximately **249 MB
table data** and **454 MB indexes**. Index storage is therefore a
substantial part of the footprint and must be considered alongside query
performance.

## 7. Architecture for 100× Growth

This section is a proposed architecture based on the measured workload
and storage. It is a design recommendation; the system has not been
load-tested at 100×.

### 7.1 Partitioning

**Table:** `viewing_activity`\
**Method:** Monthly `RANGE` partitioning\
**Partition key:** `started_at`

`viewing_activity` is the largest and most time-oriented fact table. The
large dataset contains 4,012,819 rows spanning January 2025 through July
2026 (547 calendar days). Monthly partitions support time-bounded
reports, retention, and archival. Queries with a `started_at` filter can
exclude partitions outside the requested time range.

The partitioned table created in `sql/08_partitioning.sql` uses the
following core DDL:

``` sql
CREATE TABLE viewing_activity_partitioned (
    view_id INTEGER NOT NULL,
    profile_id INTEGER NOT NULL,
    title_id INTEGER NOT NULL,
    episode_id INTEGER,
    started_at TIMESTAMPTZ NOT NULL,
    duration_watched_sec INTEGER NOT NULL,
    device_type VARCHAR(10) NOT NULL,
    completed BOOLEAN NOT NULL,

    CONSTRAINT viewing_activity_partitioned_pkey
        PRIMARY KEY (view_id, started_at),

    CONSTRAINT viewing_activity_partitioned_duration_check
        CHECK (duration_watched_sec > 0),

    CONSTRAINT viewing_activity_partitioned_device_check
        CHECK (device_type IN ('TV', 'MOBILE', 'TABLET', 'LAPTOP')),

    CONSTRAINT viewing_activity_partitioned_profile_fkey
        FOREIGN KEY (profile_id) REFERENCES profiles(profile_id),

    CONSTRAINT viewing_activity_partitioned_title_fkey
        FOREIGN KEY (title_id) REFERENCES titles(title_id),

    CONSTRAINT viewing_activity_partitioned_episode_title_fkey
        FOREIGN KEY (episode_id, title_id)
        REFERENCES episodes(episode_id, title_id)
) PARTITION BY RANGE (started_at);
```

Example monthly partition:

``` sql
CREATE TABLE viewing_activity_p2026_07
PARTITION OF viewing_activity_partitioned
FOR VALUES FROM ('2026-07-01 00:00:00+05:30')
             TO ('2026-08-01 00:00:00+05:30');
```

The full `sql/08_partitioning.sql` script creates monthly partitions for
the loaded date range, a DEFAULT partition, copies the original rows,
creates profile/time and title/time indexes, and runs `ANALYZE`.

**Partitioned primary-key rule:** PostgreSQL requires a partitioned
table's UNIQUE or PRIMARY KEY constraint to include every partition-key
column. Since the partition key is `started_at`, the experiment uses
`PRIMARY KEY (view_id, started_at)`, not `PRIMARY KEY (view_id)` alone.
This guarantees uniqueness of the pair, not global uniqueness of
`view_id` by itself.

#### Measured partition-pruning result

  Validation                      Row count
  ----------------------------- -----------
  Original `viewing_activity`     4,012,819
  Partitioned copy                4,012,819

The July 2026 test query returned a plan that scanned only the July 2026
child partition, which contained 121 rows:

``` text
Aggregate (actual time=0.074..0.075 rows=1)
  -> Seq Scan on viewing_activity_p2026_07
       (actual rows=121)
       Buffers: shared hit=1

Planning Time: 1.417 ms
Execution Time: 0.111 ms
```

The absence of scans on the other monthly partitions demonstrates
partition pruning.

#### Partitioned storage comparison

  Relation version                Data size   Index size   Total size
  ----------------------------- ----------- ------------ ------------
  Original `viewing_activity`        249 MB       454 MB       703 MB
  Partitioned copy                   249 MB       363 MB       612 MB

The partitioned copy measured approximately 13% smaller overall. **This
is not a controlled test of partitioning alone:** the original table has
additional covering/partial indexes, while the partitioned copy has two
workload-focused indexes. The index-definition difference contributes to
the storage difference; it would be incorrect to attribute the entire
reduction to partitioning.

### 7.2 Sharding

**Recommended initial shard key: `account_id`.**

An account owns multiple profiles, and many member-facing operations and
billing operations are scoped to one account or one of its profiles.
Account-based sharding is therefore the best starting compromise for
transactional access.

  -----------------------------------------------------------------------
  Shard key               What it keeps together  Main drawback
  ----------------------- ----------------------- -----------------------
  `account_id`            An account's profiles   A title's viewers are
                          and billing records;    spread across account
                          account-scoped activity shards, so title-wide
                          when routed by account  reports become
                                                  cross-shard.

  `profile_id`            One profile's Continue  Profiles belonging to
                          Watching and            the same account can be
                          profile-specific        split; account billing
                          activity                and multi-profile
                                                  operations become
                                                  cross-shard.

  `title_id`              All viewing activity    A profile's activity
                          for one title; useful   across many titles is
                          for title-wide          spread across shards;
                          aggregation             account and billing
                                                  operations become
                                                  cross-shard.
  -----------------------------------------------------------------------

Account sharding best supports the transactional/member-facing workload.
Continue Watching for one profile can be routed through its owning
account. Top 10 and Originals reports for one title may span many
account shards; handle these using distributed aggregation or
precomputed global summary tables rather than synchronously scanning
every shard for every request.

For efficient routing, the production data model should make the account
shard key available on the activity access path (for example, by
carrying `account_id` with `profile_id` and enforcing consistency).
Cross-shard reporting can aggregate per-shard counts asynchronously into
a reporting store or summary tables.

### 7.3 Read replicas and caching

Read replicas can serve read-heavy queries and reporting workloads. The
primary remains responsible for writes and reads requiring immediate
consistency.

  -----------------------------------------------------------------------
  Destination             Queries / data          Reason
  ----------------------- ----------------------- -----------------------
  Read replicas (when     R03, R04, R05, R08,     Read-heavy interactive
  replication lag is      R09, R12, R14, R15,     and analytical
  acceptable)             R16, R17, R18, R19,     workload; offloads
                          R20, R22, R23           reporting from the
                                                  primary.

  Replica only if stale   R13, R25                Can be routed to
  reads are acceptable                            replicas when the
                                                  result need not reflect
                                                  a just-completed write.

  Primary                 W01, W02, W03, W04, W05 These queries modify
                                                  data.

  Primary when immediate  R01, R02, R06, R07,     Member, authentication,
  consistency is required R10, R24                subscription, or
                                                  account-related reads
                                                  may require the latest
                                                  committed state;
                                                  confirm exact semantics
                                                  before routing.
  -----------------------------------------------------------------------

**Cache candidates:** stable catalogue metadata, genre/title details,
popular title lists, and precomputed home-page/report summaries. Use
explicit TTLs and invalidation. User-specific Continue Watching and
account state need short TTLs or event-driven invalidation after
activity, profile, subscription, or payment changes. Authorization and
payment decisions must not rely on potentially stale cached state.

### 7.4 Maintenance, archival, and summary tables

  -----------------------------------------------------------------------
  Area                                Proposed approach
  ----------------------------------- -----------------------------------
  Autovacuum                          Keep enabled. Tune per-table
                                      thresholds and scale factors for
                                      high-write tables such as
                                      `viewing_activity` and `invoices`,
                                      using observed dead tuples,
                                      update/delete rate, table size, and
                                      vacuum duration. Avoid arbitrary
                                      global settings.

  ANALYZE                             Run after bulk loads and keep
                                      planner statistics current on the
                                      partitioned parent and relevant
                                      partitions.

  VACUUM                              Monitor dead tuples, bloat, and
                                      transaction ID age. VACUUM makes
                                      dead-row space reusable but does
                                      not necessarily return disk space
                                      to the operating system.

  Archiving                           Detach or move old monthly
                                      viewing-activity partitions to
                                      cheaper storage after the retention
                                      period, subject to legal, product,
                                      and analytics requirements. Keep
                                      recent partitions on faster
                                      storage.

  Summary tables                      Maintain daily title views, daily
                                      genre views, completion rates,
                                      device breakdowns, and
                                      account-level usage summaries.
                                      Refresh incrementally or on a
                                      schedule.

  Partition lifecycle                 Create future monthly partitions in
                                      advance. Monitor the DEFAULT
                                      partition and alert if rows
                                      unexpectedly land there.
  -----------------------------------------------------------------------

## 8. Conclusion --- Is the Database Ready for Next Year?

The database successfully loaded and queried a dataset approximately 20×
larger than the seed data. All 9 real-time/member-facing queries, all 9
interactive queries, and all 10 analytics queries met their specified
targets. W05 also passed. The partitioning experiment preserved all
4,012,819 viewing-activity rows and demonstrated partition pruning for a
July 2026 query.

The database is in a good position for the tested 20× workload, but it
is **not yet accurate to claim that every workload target is met**. W04
remains above its 2,000 ms batch threshold. Its execution plan shows
significant foreign-key trigger cost, and the tested ordering rewrite
did not materially improve it. The next engineering task is to redesign
invoice generation as a controlled asynchronous/batched process and
benchmark it again without weakening referential integrity.

The main risks at 100× are write amplification and index storage on
viewing activity, long-running analytics, cross-shard title reports,
replica lag, and maintenance/retention overhead. Monthly RANGE
partitioning, account-based sharding, read replicas, carefully
invalidated caches, summary tables, and measured autovacuum/archival
policies provide a reasonable path forward. These design choices still
require load testing at the next scale.

**Final result: 29/30 query targets met. W04 was investigated, its
target miss is documented, and no ineffective rewrite is claimed as a
fix.**

## Appendix --- Supporting repository artifacts

  -----------------------------------------------------------------------
  Artifact                            Purpose
  ----------------------------------- -----------------------------------
  `sql/01_schema.sql`                 Schema applied to the large
                                      database.

  `sql/02_load_data_large.sql`        Large-data loader; source folder
                                      changed to `large_data/`.

  `sql/05_indexes.sql`                Indexes applied to the large
                                      database.

  `sql/06_optimized_queries.sql`      Optimized workload benchmarked on
                                      seed and large databases.

  `sql/08_partitioning.sql`           Monthly RANGE-partitioning
                                      experiment for `viewing_activity`.

  `benchmarks/results/optimized/`     Seed benchmark results.

  `benchmarks/results/large/`         Large benchmark summary and raw
                                      query plans, including W04's
                                      original plan.
  -----------------------------------------------------------------------

The reported benchmark averages are from three runs. Keep the raw plan
files in the repository so the timings and W04 diagnosis can be
reviewed.
