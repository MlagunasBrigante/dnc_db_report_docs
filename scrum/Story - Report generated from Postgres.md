---
type: story
project: dnc-cron-scrub
epic: "[[Epic - PostgreSQL system of record]]"
sprint: S2
moscow: must
s2_order: 3
status: to-do
gaps: []
jira: ""
size: S
---
# Story: Report generated from Postgres
## User Story
**As** `<owner>` (pipeline owner), **I want** the Stage 5 Excel/CSV report built from Postgres instead of SQLite, **so that** the entire pipeline reads and writes one system of record and I can verify the Postgres schema is correct by comparing reports.

## Acceptance Criteria
- [ ] **Given** a run completes and writes to Postgres, **when** Stage 5 report generation executes, **then** it queries `leads_with_tags_YYYYMM` (and joins to other tables as needed) instead of reading from SQLite, and produces `leads_with_tags_YYYY-MM-DD.xlsx` and `.csv` (verified by inspecting run.py and confirming no `sqlite3` imports remain in the report stage)
- [ ] **Given** the 2026-11-21 run's SQLite files are loaded into `dnc_test` on the ITServer (D-36; order-2 copy code), **when** the report is regenerated from Postgres for that run_id, **then** the row count, column names, and a sample of 10 lead IDs match the original SQLite-era report (verified by diffing the two CSVs)
- [ ] **Given** the report query joins across partitions, **when** the query plan is examined (`EXPLAIN SELECT ...`), **then** Postgres prunes irrelevant partitions (only queries the YYYYMM partition for the requested run_id) — performance check (verified by inspecting EXPLAIN output showing "Partitions scanned: 1")
- [ ] **Given** the report includes metrics like "Total Leads Scrubbed" (which GAP-16 in S1 fixed to not be misleading), **when** the Postgres-generated report is reviewed, **then** the labels and counts match the corrected S1 definitions (verified by comparing to the S1-fixed SQLite report)
- [ ] **Given** Stage 5 runs, **when** Postgres is unreachable (simulated by stopping the Postgres container or breaking the DSN), **then** the error is caught and logged, and the run is marked failed (not silent) — verified by injecting a connection failure

## Notes
- **Query source:** The report queries `leads_with_tags_YYYYMM` as the primary table, joining to `scrub_results_translated` for interpreted codes and `raw_snapshot` for original lead data if needed
- **Backward compatibility:** The report file format (columns, labels, XLSX structure) should match the SQLite era, so downstream consumers (if any) don't break
- **Performance:** Partition pruning ensures the query only scans one month's data; verify with EXPLAIN
- **Verification dataset:** Use 2026-11-21 (the parallel run proven identical on both hosts, order 0) as the gold standard for comparison (D-36; was 2026-10-28)

- **2026-11-25 (D-38 (2)):** AC1 also covers the "Stage 5 reads from `leads_with_tags`" half split off order 2's AC4.
- **Pending decisions (proposed 2026-11-26, round 2; not decided, paused 2026-12-02):**
  - #open-question **R2-2 report source vs fallback.** AC5 ("Postgres unreachable → run failed") conflicts with D-36 (1) (copy failure alerted, run continues on SQLite; SQLite stays the fallback until cutover, order 13). Proposed **A:** Stage 5 reads Postgres; if Postgres is unreachable or the run's copy failed, it builds the report from SQLite, alerts, and marks the run degraded; AC5 reworded. B: Postgres only, run fails (no report on the 1st if Postgres is down).
  - #open-question **R2-3 AC3 wording.** Tables are `PARTITION BY LIST (snapshot_month)` (`Dev/schema/002_stage_tables.sql`), so the query must filter on `snapshot_month`, not only `run_id`; and EXPLAIN never prints "Partitions scanned: 1". Proposed: "the plan lists only the `_YYYYMM` partition".
  - #open-question **R2-4 AC2 without PII.** A CSV diff prints names and phones on the ITServer terminal. Proposed: compare row count, column names and a SHA-256 of the sorted lead IDs against `2026-11-21/processed/leads_with_tags_2026-11-21.csv`.
- **Code facts (2026-11-26):** Stage 5 `generate_report` reads `SELECT * FROM leads_with_tags` from the SQLite staging DB (`Dev/run.py:1302`) and the ODS for totals; called at `run.py:2339`. Branch this story off `main` after order 2 merges.

## Dependencies
- [[Story - All stages write to Postgres with lineage]] (leads_with_tags_YYYYMM must exist)
- S1 GAP-16 fix (misleading report labels corrected)
