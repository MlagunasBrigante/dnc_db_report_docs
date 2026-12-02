---
type: log
project: dnc-cron-scrub
last_synced_dev_commit: 4979639c28117f9f2d5fed854de6048edc7040c9
tags: [project/dnc-cron-scrub, doc-sync]
---
# Doc-sync log

Written by the weekday 07:00 CST Hermes cron job "dnc-cron-scrub doc sync". Each run aligns the docs to `Dev` `main`: it auto-fixes factual drift and lists judgment calls under **Needs `<owner>`**. Newest entry on top. The job stops once the project is marked finished (project `README.md` status `✅ Done`/`🔴 Closed`, or the folder moved to `Projects/_Closed/`).

> [!info]- Job definition (schedule `0 7 * * 1-5`, skill `obsidian`, deliver `local`)
> Daily documentation-sync job for the dnc-cron-scrub project. Run autonomously (no questions). Keep output terse and factual.
>
> Locations (Docker sandbox):
> - Project folder: /workspace/vault/Projects/dnc-cron-scrub
> - Code repo (git, branch main): /workspace/vault/Projects/dnc-cron-scrub/Dev
> - Docs repo (git): /workspace/vault/Projects/dnc-cron-scrub/Docs
> - Log note: /workspace/vault/Projects/dnc-cron-scrub/Docs/Doc-sync log.md (frontmatter key last_synced_dev_commit)
> - Project manual: /workspace/vault/Projects/dnc-cron-scrub/CLAUDE.md (read it first and follow it)
>
> Hard rules:
> - Never read, print or edit Dev/.env. Never touch the project data folder. Never write secrets, lead data or PII anywhere.
> - Never git commit, push, checkout, stash, reset or branch in either repo. Edit working-tree files only.
> - Never change story or epic status, backlog checkboxes, scope, gap register, decisions or MoSCoW; those go to the report.
>
> Step 0, stop condition: if the project README status line says Done or Closed, or the project folder no longer exists (moved under Projects/_Closed), write nothing and reply only: dnc-cron-scrub is finished, remove the cron job named dnc-cron-scrub doc sync.
>
> Step 1, change gate: H = output of git rev-parse main in the code repo. If H equals last_synced_dev_commit in the log note, insert one line under the marker comment 'entries below, newest first': '- YYYY-MM-DD: no change on Dev main (short H).' Reply with that line and stop. Otherwise collect git log --oneline from the last synced commit to main (last 20 commits if the value is none) and git diff --stat between them.
>
> Step 2, audit the docs against Dev main. Read code from the main commit with git show main:PATH and git ls-tree -r main --name-only, not from the working tree (it may be on a feature branch). Check:
> a) Dev/README.md and Dev/.env.example vs code on main: every environment variable the code reads (name, required, default), stages, CLI flags, entrypoint commands, Dockerfile defaults, volumes, output layout, module list, test instructions.
> b) The project CLAUDE.md: layout table, key files, commands and repo facts still true.
> c) The project README.md (SPEAR format): Current Status table matches each story's frontmatter status in Docs/scrum; the Point line is not contradicted.
> d) Docs/README.md and the intro of Docs/scrum/Backlog - dnc-cron-scrub.md: counts of Epic and Story files and the GAP-xx / D-xx ranges in Docs/scrum/DNC Update - Scope.md.
> e) Wikilinks in those files resolve to an existing note somewhere under /workspace/vault.
> f) Judgment signals, report only: commits on main that look like they implement a story still marked to-do or in-review; backlog checkbox ticks that do not match status (ticked only when status is done); new TODO/FIXME or failure modes in the diff with no GAP in the Scope gap register; unresolved questions lacking the #open-question tag.
>
> Step 3, auto-fix factual drift only (items a to e) with minimal targeted edits in the existing style. Edit Dev/README.md and Dev/.env.example only when the code repo's current branch is main; otherwise list the proposed edit in the report. .env.example holds placeholders only.
>
> Step 4, log: insert a new entry directly under the marker comment in the log note (newest on top), then set last_synced_dev_commit to H. Entry format: a heading '## YYYY-MM-DD: Dev main <short H>', then **Commits since last sync** (one-line list or 'first baseline'), **Auto-fixed** (bullets: file, change, evidence path:line; or none), **Needs `<owner>`** (bullets of judgment items and anything not auto-fixed, each with evidence and a suggested action; or none). Keep it under about 25 lines. Final reply: the entry text.

<!-- entries below, newest first -->
- 2026-12-02: no change on Dev main (4979639).

## 2026-11-27: Dev main 4979639
**Commits since last sync:** 15 (b71cf98…4979639), merge of PR #3 `s2/feat/all-stages-postgres`: Stage 2–4 DDL `schema/002_stage_tables.sql` + `verify_all_stages.sql`, `dnc/pg_store.py` stage copy / run-status / stage-metrics writers wired into `run.py`, `tools/load_sqlite_fixture.py`, full UTC timestamps in `stage_metrics.py`, follow-up warning for post-Stage-6 Postgres failures, ITServer test fixes. 8 files, +3214/−5. No new env var, Dockerfile, volume or output-layout change.
**Auto-fixed:**
- `Dev/README.md:314` PostgreSQL section: Stages 2–4 copies, final run status and stage metrics written to Postgres, copy failures alerted, run continues (D-36), follow-up warning (`run.py:2248-2334,2529-2582`). Dev on `main`.
- `Dev/README.md:319-320`: + `002_stage_tables.sql`, `verify_all_stages.sql` (`schema/002_stage_tables.sql:1-19`, `verify_all_stages.sql:1-13`).
- `Dev/README.md:330`: + fixture loader flags (`tools/load_sqlite_fixture.py:203-235`).
- `Docs/README.md:16`: 53 → 54 stories; `:23` GAP-01…39 → 40, D-01…34 → 39 (`Scope.md:212,255`).
- Project `README.md:41` status table: + [[Story - All stages write to Postgres with lineage]] 🔄 Merged — awaiting ACs 7, 8 (story:8).
**Needs `<owner>`:**
- [[Story - All stages write to Postgres with lineage]] todo (story:19) cites `tools/load_memory_log.py`, which exists only on `s2/feat/order2-remaining-acs`, not `main`. Document it in `Dev/README.md` when that branch merges (AC8).
- `Dev/CLAUDE.md:15` `tools/` row lists 2 of 4 tools (missing `verify_raw_snapshot.py`, `load_sqlite_fixture.py`). Local file; edit by hand.
- Project `README.md:84-85` Roadmap: Now and Next lines are identical (both S2). Set Next to S3.
- Carried over: `schema/000_roles_and_database.sql:3` "PostgreSQL 13.23+" vs 17+ (D-23); fix on the next code branch.
- Carried over: project `README.md:91-92` Open Gaps: D-04 still pending, [[Decision - Dedicated PostgreSQL database]] "proposed"; D-23…39, GAP-35…40 absent. Edit by hand.
- Carried over: GAP-31/32/33 still "fixed on `s1/fix/code-review-findings`" (`Scope.md`); now on main.
- Checks clean: backlog boxes (54 stories) vs `status`, other 25 status rows, 14 epics / 54 stories in Backlog intro, wikilinks resolve, no new TODO/FIXME in the diff; GAP-40 covers the new `raw_phone` link failure mode.
- Uncommitted: `Dev/README.md`, `Docs/README.md` and this log (this run's edits). Commit when ready (neutral identity).

- 2026-11-24: no change on Dev main (b71cf98).

## 2026-11-23: Dev main b71cf98
**Commits since last sync:** 4 (d0f3457…b71cf98): `b35a022` merge PR #1 run_id UUID fix · `b4cd041` README pre-existing edits (commits the 11-17/18 auto-fixes) · `9dc3b15` mask owner identifiers (README, `.env.example`, 3 code comments) · `b71cf98` merge `s2/chore/mask-owner-pii`. 5 files, +15/−14. Placeholders/comments only; no env var, CLI, Dockerfile or output-layout change.
**Auto-fixed:**
- `README.md:42` status table: [[Story - Raw snapshot and run record land in Postgres]] 🔍 In Review → ✅ Done (story frontmatter `status: done`, story:8).
- `README.md:10` Point line: raw-snapshot story "in review" → "done" (same evidence).
- `Docs/README.md:23`: GAP-01…35 → GAP-01…36, D-01…27 → D-01…33 (`Docs/scrum/DNC Update - Scope.md:207,244`).
**Needs `<owner>`:**
- [[Story - Parallel run and early host move to the ITServer]] is untracked and `to-do`, yet D-33 (`Scope.md:244`) set the run for 2026-11-21 from `main` `b71cf98`. If it ran, record the result and update status.
- Carried over: `schema/000_roles_and_database.sql:3` still "PostgreSQL 13.23+" vs 17+ (D-23). Fix on the next code branch.
- Carried over: project `README.md:89-90` § Open Gaps lists D-04 as pending and [[Decision - Dedicated PostgreSQL database]] as "proposed"; D-23…33, GAP-35/36 not mentioned. Edit by hand.
- Carried over: GAP-31/32/33 still say "fixed on `s1/fix/code-review-findings`" (`Scope.md:200-202`); now on main.
- Docs repo: 19 modified files + 1 untracked story, uncommitted. Commit when ready (neutral identity, GAP-36).
- Resolved: `Dev/README.md` auto-fixes now committed (`b4cd041`); Dev working tree clean on `main`.
- Checks clean: backlog boxes (68) vs `status`, 14 epics / 54 stories matches Backlog intro, other 23 status rows, wikilinks resolve, no new TODO/FIXME in the diff.

## 2026-11-20: Dev main d0f3457
**Commits since last sync:** 1 (967308d…d0f3457): `d0f3457` Fix run_id UUID handling: psycopg 3 returns `uuid.UUID` for `RETURNING` (`dnc/pg_store.py`, `tests/test_pg_store.py`). 2 files, +20/−5. No env var, CLI, Dockerfile or output-layout change.
**Auto-fixed:**
- `Docs/README.md:23`: GAP-01…34 → GAP-01…35, D-01…25 → D-01…27 (`Docs/scrum/DNC Update - Scope.md:206,236-237`).
**Needs `<owner>`:**
- [[Story - Raw snapshot and run record land in Postgres]] still `in-review`: story:58 and GAP-34 row (`Scope.md:205`) still say GAP-34 is "in progress on `s2/fix/gap-34-streaming-checksum`", merged to main since 967308d. Story:62 already notes the UUID fix (d0f3457); rerun the ITServer dry-run, then update branch line + GAP-34 resolution and set `done`.
- Carried over: `schema/000_roles_and_database.sql:3` still "PostgreSQL 13.23+" vs 17+ (D-23). Fix on the next code branch.
- Carried over: project `README.md:88-89` § Open Gaps lists D-04 as pending and [[Decision - Dedicated PostgreSQL database]] as "proposed" (decided via D-04/D-18); D-23…27 and GAP-35 not mentioned. Edit by hand.
- Carried over: GAP-31/32/33 still say "fixed on `s1/fix/code-review-findings`" (`Scope.md:200-202`); now on main.
- `Dev/README.md` working tree carries the uncommitted 2026-11-17/18 auto-fixes (verify-tool text, `.run_id` layout line). Commit when ready.
- Checks clean: status table vs story `status` (24 rows), backlog boxes (67) vs `status`, 14 epics / 53 stories, wikilinks resolve (incl. [[Plan - Git history identifier rewrite]] in `Docs/Reference/`), no new TODO/FIXME in the diff. Docs repo is clean apart from this run's edits.

## 2026-11-18: Dev main 967308d
**Commits since last sync:** 4 (1bdd6b9…967308d): `bd682a3` PG 17 composite PK on `raw_snapshot`, skip-if-stored resume · `d6b7454` skip-if-stored rollback fix, SECURITY DEFINER `pg_temp` · `04d42b0` Updated for Postgres 17 (README/.env.example: `dnc-pgsocket` volume) · `967308d` GAP-34 shared `StreamingChecksum`, streaming verify tool, `sql.Identifier` schema names. 7 files, +823/−190.
**Auto-fixed:**
- `Dev/README.md:322` Verification tool: now streams via server-side cursor with the shared checksum, compares checksum + row count; exit codes 0 match / 1 mismatch / 2 usage, connection or unknown run (`tools/verify_raw_snapshot.py:14-17,73-141,162`). Dev on `main`.
- `Docs/README.md:23`: D-01…23 → D-01…25 (`Docs/scrum/DNC Update - Scope.md:233-234`).
**Needs `<owner>`:**
- [[Story - Raw snapshot and run record land in Postgres]] still `in-review`; story:56 says the GAP-34 follow-up is "in progress" on `s2/fix/gap-34-streaming-checksum`, but it is merged to main (967308d). GAP-34 row (`Scope.md:205`) has no fixed note. Update branch line + GAP-34 resolution; set `done` once verified on the ITServer.
- `schema/000_roles_and_database.sql:3` header still says "PostgreSQL 13.23+", while `001_raw_snapshot.sql`/`verify_raw_snapshot.sql` now say 17+ (D-23). Fix the header on the next code branch.
- Carried over: project `README.md:87-88` § Open Gaps lists D-04 as pending and [[Decision - Dedicated PostgreSQL database]] as "proposed" (decided via D-04/D-18); D-23…25 not mentioned. Edit by hand.
- Carried over: GAP-31/32/33 still say "fixed on `s1/fix/code-review-findings`" (`Scope.md:200-202`); now on main.
- Docs repo has ~30 uncommitted files (Scope, epics, stories, README) and untracked `Reference/ITServer PostgreSQL setup.md` (cited by `Dev/README.md:245`, `.env.example:161`). Commit when ready.
- Checks clean: status table vs story `status` (24 rows), backlog ticks vs `status` (67 boxes), 14 epics / 53 stories, GAP-01…34, wikilinks resolve, env vars (`POSTGRES_DSN`, `POSTGRES_SCHEMA`, `CODE_VERSION`) documented; no new TODO/FIXME in the diff.

## 2026-11-17: Dev main 1bdd6b9
**Commits since last sync:** 22 (399841a…1bdd6b9): merge of `s2/feat/raw-snapshot-postgres`: PG DDL (`schema/000_roles_and_database.sql`, `001_raw_snapshot.sql`, `verify_raw_snapshot.sql`), `dnc/pg_store.py` + Stage 1 hook, `tools/verify_raw_snapshot.py`, DSN password masking, `psycopg[binary]==3.2.3`, Dockerfile copies `tools/`, review fixes. 13 files, +1744/−1. README/.env.example already document `POSTGRES_DSN`/`POSTGRES_SCHEMA` (`dnc/pg_store.py:44-58`).
**Auto-fixed:**
- `Dev/README.md:381` Output Structure: + `processed/.run_id` (Postgres run UUID, reused on resume, only with `POSTGRES_DSN`) (`dnc/pg_store.py:136-147,191,260`; `dnc/run_paths.py:36`). Dev on `main`.
- `Docs/README.md:23`: D-01…22 → D-01…23 (`Docs/scrum/DNC Update - Scope.md:232`).
**Needs `<owner>`:**
- [[Story - Raw snapshot and run record land in Postgres]] is `in-review` but merged to main (1bdd6b9). Its GAP-34 `#open-question` (one streaming checksum, story:58) is still open, and the code still hashes in arrival order (`dnc/pg_store.py:276-279`) vs sorted `canonical_checksum` (`:71`). Set `done` only after GAP-34 is settled or moved to its own story.
- D-23 (PG 17 in its own container, `Scope.md:232`) vs commit b94aa56 "Fix DDL for PG13 compatibility" and `.env.example:158` socket DSN example (`host=/var/run/postgresql`): check the socket form still applies to a containerised server.
- Project `README.md` § Open Gaps: carried over (D-04 still listed pending; [[Decision - Dedicated PostgreSQL database]] still "proposed", accepted via D-18 `Scope.md:226`); D-23 not mentioned. Edit by hand.
- Carried over: GAP-31/32/33 still say "fixed on `s1/fix/code-review-findings`" (`Scope.md:200-202`); now on main.
- Not changed by design: `Dev/README.md:320` "no new log noise" vs the INFO "Postgres writing disabled" line (`dnc/pg_store.py:368`), kept per review #7 (story:39).
- Resolved: `tools/backfill_memory_log.py` sandbox path is now noted in code (86ce5c1) and README; D-19 row pipe fixed.
- Checks clean: status table vs story `status` (24 rows), backlog ticks vs `status` (67 boxes), 14 epics / 53 stories, GAP-01…34, wikilinks resolve. `Reference/ITServer PostgreSQL setup.md` (cited by `Dev/README.md:320`) is untracked in Docs.

## 2026-11-13: Dev main 399841a
**Commits since last sync:** 1 (65ac7d2…399841a): `399841a` Minor changes in README — lands the 2026-11-12 proposed `Dev/README.md` edits (`CODE_VERSION`/`RUN_TRIGGER` rows, `data/metrics/` layout, Memory Log Backfill). 1 file, +13/−3.
**Auto-fixed:**
- `Docs/README.md:23`: GAP-01…33 / D-01…21 → GAP-01…34 / D-01…22 (`Docs/scrum/DNC Update - Scope.md:205,231`).
- `Docs/README.md:5`: code repo link `<docs-repo-owner>/dnc_db_report` → `BriganteLaw/dnc_db_report` (`git -C Dev remote -v`, `CLAUDE.md:23`).
**Needs `<owner>`:**
- `README.md` (project) § Open Gaps is stale: lists D-04 as pending (decided no, `Scope.md:213`) and says [[Decision - Dedicated PostgreSQL database]] is "proposed, awaiting `<owner>`" (accepted via D-18, `Scope.md:226`, note `status: accepted`). Outside the job's audit scope; update the bullets by hand.
- Dev working tree is on `s2/feat/raw-snapshot-postgres`, not `main`; `Dev/README.md`/`.env.example` would only be edited from main (no drift found this run, so no proposed edits).
- Carried over: D-19 row still starts with `||` (`Scope.md:228`); GAP-31/32/33 still say "fixed on `s1/fix/code-review-findings`" (`Scope.md:200-202`).
- Checks clean: status table vs story `status` (24 rows), backlog ticks vs `status`, 14 epics / 53 stories, wikilinks resolve; GAP-34 is in the raw-snapshot story's `gaps`.

## 2026-11-12: Dev main 65ac7d2
**Commits since last sync:** 27 (e54ddd1…65ac7d2): README paths → `dnc-cron-scrub/Dev` (GAP-23), memory log + quarterly review (`dnc/memory_log.py`, `tools/backfill_memory_log.py`), historic-log scrubbing tool, Stage 4 lean working set, GAP-30 deadline = run date + 6 days, code-review fixes 1–9 (GAP-31/32/33), `GIT_SHA` build arg → `CODE_VERSION`. 32 files, +2929/−173.
**Auto-fixed:**
- `Dev/README.md` env table: + `CODE_VERSION` (`Dockerfile:7-8`, `run.py:2446`), + `RUN_TRIGGER` (`scheduler.py:46`, `run.py:2120`).
- `Dev/README.md` Output Structure: + `data/metrics/memory_log.csv` and dry-run `_dryrun/<ts>/metrics/` (`run.py:2436-2440`).
- `Dev/README.md` Maintenance Tools: + Memory Log Backfill (`tools/backfill_memory_log.py:1-11,125-129`).
- `README.md` (project): Current Status synced to story `status` (4 in-review → done; +6 rows: 4 done, 2 in-review); Point line updated; Key Resources code repo → `BriganteLaw/dnc_db_report` (`git remote -v`, `CLAUDE.md:23`).
- `Docs/README.md:23`: GAP-01…29 / D-01…10 → GAP-01…33 / D-01…21 (`Docs/scrum/DNC Update - Scope.md:167-229`).
**Needs `<owner>`:**
- `Docs/scrum/DNC Update - Scope.md:227`: D-19 row starts with `||`, so it renders broken (decision register is off-limits to the job). Fix the pipe by hand.
- GAP-31/32/33 still say "fixed on `s1/fix/code-review-findings`" (Scope:200-202); now on main (22b652d, 6039c78, f576f8d). Update the wording if you want it to say main.
- `tools/backfill_memory_log.py:125` hard-codes `/workspace/vault/...` (sandbox only); fine as a one-off, otherwise add `--data-dir`.
- Session cookie: `Dev/README.md` `LAWRULER_SESSION_COOKIE` row + project `README.md` Open Gaps still say "verify on a real run" though the cookie story is `done`; reword or close.
- `Docs/README.md:37` S6 "only if D-07 = automate" vs D-07 decided (Scope:215); check wording.
- Resolved since last sync: `law_ruler_client_id/secret` now validated (`dnc/config_check.py:11-12`); README paths moved (e54ddd1); stale `CLAUDE.md` helper list is gone.
- Uncommitted: `Dev/README.md` (on main), `Docs/README.md` + this log; project `README.md` is outside both repos.

## 2026-11-09: Dev main efe2647
**Commits since last sync:** 6 (9afc77b…efe2647): alert-delivery gaps (success message, config-failure Teams alert, `dnc/config_failure_alerts.py`), per-stage duration/memory tracking (`dnc/stage_metrics.py`), review fixes. 10 files, +1456/−175. The 2026-11-06 README/.env.example fixes are now on main.
**Auto-fixed:**
- `Dev/README.md:235-240`: 6 broken `||` env rows repaired (again).
- `Dev/README.md:179`: dropped stale "`cron.log` from the host" (no host cron; `Dockerfile` CMD `schedule`).
- `Dev/README.md:242,260`: "email failures never change the exit code" → exit 3 when every channel fails (README Exit Codes, `run.py` alert outcomes).
- `Dev/README.md:345`: per-stage metrics are on the Teams **success** card only, not warning (`run.py:2355` passes `metrics`; `send_warning_teams_alert` `run.py:1908` has no metrics arg).
- `Dev/README.md` Local Development: added test command (`pytest.ini`, `requirements-dev.txt`).
- `README.md` (project): Current Status +1 row, [[Story - Per-stage duration and memory in every run]] 🔍 In Review; Point line updated.
**Needs `<owner>`:**
- Stories `in-review` but merged on main: Per-stage duration and memory (a3ca7c5, efe2647; container recreated, story line 24), Alert delivery failure (fa17869), Teams alert channel (405d125). Move to `merged — pending Mac verification` if review is done.
- `CLAUDE.md:34,36` (edit blocked again, protected file): `dnc/` helper list stale (add alert delivery, config check/failure alerts, Teams, soft-delete request, run status/outcome, stage metrics, log excerpt, report email/summary); `Docs/Reference/` row says runbook + I/O spec "not written yet" but `DNC-runbook.md`, `pipeline-stages-reference.md` exist. Edit by hand.
- `Dev/README.md:62,69,104,106,114,169`: paths still `Projects/DNC-Update/...`; confirm the live `dnc-scrub` mount, then update.
- `Dev/README.md:197` + project `README.md:84`: session cookie still "verify on a real run" though the cookie story is `done`; reword or close.
- `law_ruler_client_id/secret` marked required but absent from `dnc/config_check.py:10-17`; add to the check or mark optional.
- `Docs/README.md:37`, Backlog:98 "only if D-07 = automate" vs D-07 decided; check wording.
- Soft-deletion email (between Stages 5 and 6) is not timed by stage metrics (story line 24); no GAP. Accept or log a gap.
- Uncommitted: `Dev/README.md` (this run, on main); project `README.md` is outside both repos.

## 2026-11-06: Dev main 05df099
**Commits since last sync:** 16 (378e54a…05df099): degraded-run polish, soft-deletion review email (D-10), Teams Workflows webhook channel + masking, alert-delivery tracking/exit code 3, README exit codes. 21 files, +2182/−180.
**Auto-fixed:**
- `Dev/README.md`: re-fixed 12 broken `||` env rows; re-added env vars missing on main: `*_RETRY_*` ×9 (`dnc/retry.py:73-95`), `OUTAGE_*` ×3 (`retry.py:245-247`), `LOG_LEVEL`/`LOG_LIBRARY_DEBUG` (`dnc/log_setup.py:35,39`), `TEAMS_WEBHOOK_URL`, `DRYRUN_TEAMS_WEBHOOK_URL`, `DRYRUN_RETENTION_DAYS` (`run.py:2155`); `DATA_DIR` code default `./data`, container sets `/data` via `.env` (`run.py:2046`, `.env.example:57`).
- `Dev/.env.example`: commented retry-policy defaults block; commented `SCHEDULE_CRON` default (`Dockerfile:10`).
- `README.md` (project): Current Status table synced to story `status` (+6 rows: 3 done, 3 in-review; report email now "awaiting first real run with business recipients"); Point line updated.
- `Docs/README.md:23`, Backlog intro line 10: D-01…09 → D-01…10 (`Docs/scrum/DNC Update - Scope.md:214`).
**Needs `<owner>`:**
- Yesterday's `Dev/README.md`/`.env.example` fixes were never committed and are gone from the working tree (redone above). Commit them on main this time.
- `CLAUDE.md:34,36` (edit blocked, protected file): `dnc/` helper list stale (add alert delivery, Teams, soft-delete request, run status/outcome, config check, log excerpt, report email/summary); `Docs/Reference/` row says runbook and I/O spec "not written yet", but `DNC-runbook.md` and `pipeline-stages-reference.md` exist. Edit by hand.
- Teams alert channel + Alert delivery failure stories are `in-review` but merged on main (405d125, 0bc3dd5, 05df099). Move to `merged — pending Mac verification` if review is done.
- Project `README.md:83` Open Gaps + `Dev/README.md` `LAWRULER_SESSION_COOKIE` row still say "unconfirmed / verify on real run" though the cookie story is `done`; reword or close.
- `Dev/README.md`: 6 paths still `Projects/DNC-Update/...`; confirm the live `dnc-scrub` mount, then update.
- `law_ruler_client_id/secret` marked required but not in `dnc/config_check.py`; add to the check or mark optional.
- `Docs/README.md:37` S6 "only if D-07 = automate" vs D-07 decided; check wording.
- Dev working tree has uncommitted README/.env.example edits from this run.

## 2026-11-05: Dev main ea3d03c
**Commits since last sync:** 20 (528f6b6…ea3d03c): lead-download truncation, failed batches reported, dry-run failure injection, config check before API, report labels, compact log excerpt on alerts, HTML summary report email, `_zip_output` removed, GAP-29 degraded run + review fixes. 22 files, +2804/−188.
**Auto-fixed:**
- `Dev/README.md`: repaired 6 broken `||` env rows; added 17 missing env vars with defaults (DRYRUN_*, OUTAGE_*, *_RETRY_*, LOG_LEVEL, LOG_LIBRARY_DEBUG) (`dnc/retry.py:73-95,235-237`, `dnc/log_setup.py:35,39`, `dnc/email_helpers.py:31`, `run.py:1713`); SCRUB_URL/LOGIN_ID real-run-only (`dnc/config_check.py:74`); DATA_DIR code default `./data` (`run.py:1613`); O365 partial-config fails startup (`run.py:1675-1681`); EMAIL_RECIPIENTS_* defaults (`run.py:1649-1651`); dropped stale host `cron.log`; added pytest command (`pytest.ini`, `requirements-dev.txt`).
- `Dev/.env.example`: commented retry-policy defaults block; O365 comment "email/Teams" → email only, enabled when any O365_* set (`run.py:1675`).
- `README.md` (project): Current Status table synced to story `status` (9 done, 2 merged-pending); Point line updated to match.
- `Docs/README.md`: 52→53 stories; GAP-01…29, D-01…09 (`Docs/scrum/DNC Update - Scope.md:199,213`). Backlog intro: same GAP/D ranges.
**Needs `<owner>`:**
- `CLAUDE.md` Layout row: `dnc/` helper list is stale (now also config check, fault injection, log excerpt, report email/summary, run outcome). Edit blocked (protected agent-instruction file); apply by hand. Branch examples (`s1/patch/one-retry-policy`) still valid.
- `Dev/README.md:62,69,104,106,114,143`: paths still `Projects/DNC-Update/...`; `Projects/DNC-Update/data/` still exists, so the live `dnc-scrub` mount likely still points there. Confirm the mount (`docker inspect dnc-scrub`), then update the README or recreate the container.
- 4 Story files are not linked from the Backlog (57 files vs 53 listed), all `to-do`: Success email carries only the report, Litigator action list for soft-deletes, Rotate exposed credentials and purge git history, Stage 1 streams pages instead of holding them. Delete if superseded or add to the Backlog.
- Commit c433d66 (zip attachment removed) overlaps to-do [[Story - Success email carries only the report]]; check whether it is now covered.
- Project README Open Gaps still says the session-cookie need is unconfirmed, but the cookie story is `done`; resolve or re-word. `Docs/README.md:37` S6 "only if D-07 = automate" vs D-07 decided (email request); check wording.
- `.env.example`/README mark `law_ruler_client_id/secret` required, but `dnc/config_check.py:64-71` does not validate them. Add to the check or mark optional.
- Docs repo has 13 uncommitted scrum edits (working tree); commit when ready.
- 2026-11-04: no change on Dev main (b3b5a85).
- 2026-11-03: no change on Dev main (b3b5a85).

## 2026-11-02: Dev main b3b5a85 (baseline)
**Commits since last sync:** first baseline (manual doc-maintenance pass in chat).
**Auto-fixed:** see the progress note in [[Story - README, Jira and vault references re-scoped]].
**Needs `<owner>`:** review both READMEs; decisions D-01…D-06 have no owner or date; PostgreSQL placement decision still proposed.
