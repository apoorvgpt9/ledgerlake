# LedgerLake — build plan

A retail-bank lakehouse that ingests messy source feeds, turns them into audited, tested,
documented data products (AML alerts, fraud features, regulatory cash report, loan staging,
customer 360), proves its performance choices with experiments, and explains itself as an
interview-grade docs site.

**Runs anywhere with Python + Java:** PySpark 4.0, Delta Lake 4.0 (OSS), Java 17, local mode.
Target machine: GitHub Actions standard runner (2 vCPU / 7 GB). Scales: `S` (~100k transactions,
for CI/demo) and `M` (~2M transactions, for the perf lab).

Each phase is sized for one ~50-minute session. Acceptance checks are commands or facts that must
be true before the phase is `DONE`.

---

## Phase 0 — Foundation

- `src/ledgerlake/` package: `spark.py` (session factory with Delta), `config.py` (paths, scale,
  reporting currency = USD, all settings overridable by env), `cli.py` (`ledgerlake <command>`).
- `pyproject.toml` (package + ruff + pytest config), `Makefile` with `install`, `lint`, `test`,
  `generate`, `demo`, `perf`, `docs`.
- CI workflow `.github/workflows/ci.yml`: Java 17 + Python 3.12, `make lint test`, coverage report.
- Docs skeleton: `mkdocs.yml` (Material theme, Mermaid via `pymdownx.superfences`), `docs/index.md`,
  `docs/decisions-log.md`, `docs/adr/0000-template.md`.
- Lakehouse layout under `data/` (gitignored): `landing/`, `bronze/`, `silver/`, `gold/`,
  `quarantine/`, `_checkpoints/`, `_ops/`.

**Accept:** `make lint test` green; smoke test writes and reads a Delta table; CI workflow present.

## Phase 1 — Synthetic bank + planted ground truth

Deterministic generator (`ledgerlake generate --scale S --seed 42 --days 14`) writing source files
the way banks receive them: daily file drops with a **manifest** per file (row count + amount sum).

Entities: `customers` (with fake PII: name, dob, national_id, email, phone; country, risk_rating,
kyc_status, segment), `customer_changes` CDC feed (op I/U/D, change_ts, seq), `accounts`
(CASA/CARD/LOAN, currency, status, branch), `transactions` as JSON micro-batch files (event time with
timezone offsets, amount, currency, channel CARD/ATM/BRANCH_CASH/WIRE/UPI, direction, merchant, MCC,
counterparty_country), `merchants`, `fx_rates` (daily), `loans` + daily `loan_snapshots` (DPD).

Planted defects (each documented with expected handling): ~0.5% duplicate transactions, late events
up to 48h, out-of-order CDC updates, nulls in required fields, invalid currency codes, negative
amounts on credit-only channels, one file with **schema drift** (new column + renamed column), one
file whose manifest does not match its contents.

Planted positives written to `data/ground_truth/` (never read by pipelines, only by tests/reports):
structuring cases, rapid-movement cases, high-risk-geo wires, dormant-reactivation cases, card
velocity fraud bursts, and the cash totals that should trigger the cash report.

Data contracts in `contracts/*.yaml` (schema, keys, nullability, allowed values, PII flags).

**Accept:** same seed → byte-identical output (test); every planted defect and positive class
appears at the stated rate (test); S scale generates in < 2 minutes.

## Phase 2 — Bronze ingestion

- Batch ingestion for reference files; **Structured Streaming file source with checkpoints** for
  transaction JSON (the Auto Loader pattern, `availableNow` trigger so it runs as a batch job).
- Every bronze row carries `_ingest_ts`, `_source_file`, `_batch_id`; unparseable or out-of-contract
  rows land in a `_rescued_data` column instead of failing the load.
- Schema evolution handled explicitly (additive columns merged; renames mapped via contract).
- Manifest reconciliation: per-file row count and amount checks recorded to `_ops/ingest_audit`;
  a mismatching file is quarantined, not half-loaded.

**Accept:** rerunning ingestion loads zero new rows (idempotency test); drift file ingested with
the new column; bad-manifest file quarantined and visible in the audit table.

## Phase 3 — Silver + data quality engine

- DQ engine: rules in `dq/rules/*.yaml` (not-null, unique, accepted values, range, referential,
  freshness, custom SQL). Each run writes to `_ops/dq_results` (rule, table, failed count, severity,
  run id); `error` rows go to `quarantine/<table>`, `warn` rows pass and are flagged.
- Transactions: dedup on business key with deterministic tie-break, event-time watermark for late
  data, normalise timestamps to UTC, FX-convert to reporting currency (as-of join on rate date).
- Customers: CDC applied with MERGE into **SCD Type 2** `dim_customer` (correct under out-of-order
  and duplicate change events, using `seq`), deletes as soft-delete end-dating.
- Accounts: SCD Type 1.
- PII: deterministic HMAC tokenization for national_id/email/phone in silver; raw PII only in a
  restricted bronze path; masked views for analyst access.

**Accept:** SCD2 tests for in-order, out-of-order, duplicate and delete events; DQ results table
populated with expected failures for every planted defect; no raw PII column in any silver table
(test scans schemas against contract PII flags).

## Phase 4 — Gold data products

- Star schema: `fact_transaction`, `dim_customer` (SCD2), `dim_account`, `dim_merchant`, `dim_date`;
  `fact_daily_balance` (periodic snapshot).
- `customer_360` (one row per current customer: products, balances, risk, last activity, alert count).
- **AML alerts** (illustrative rules, clearly labelled as not regulatory advice): structuring (≥3 cash
  deposits each 8,000–9,999.99 within 24h), rapid movement (inbound followed by ≥90% outbound within
  48h), high-risk geography wires, dormant-account reactivation. Each alert row explains *why* it fired.
- **Fraud features**: per-card velocity counts/amounts over 10 min / 1h / 24h windows, new-merchant
  and new-country flags.
- **Cash transaction report**: cash in/out aggregated per customer per day above 10,000 USD.
- **Loan staging**: IFRS 9-style Stage 1/2/3 from DPD (<30 / 30–89 / 90+) with stage-transition history.
- **Control totals**: landing → bronze → silver → gold row and amount reconciliation per run.

**Accept:** AML and fraud recall = 100% against planted ground truth and false positives reported
(test + `docs/results/detection.md`); control totals reconcile with every difference explained by a
quarantined or deduplicated row.

## Phase 5 — Orchestration, operations, compliance

- Thin DAG in `src/ledgerlake/pipeline/dag.py` (no external orchestrator): steps with dependencies,
  `ledgerlake run --from bronze --to gold --start 2026-01-01 --end 2026-01-07`, backfill by date
  range, retries, run log in `_ops/run_log`. ADR explaining this choice and the mapping to
  Airflow / Databricks Jobs / Lakeflow.
- Freshness SLAs per gold table with breach records.
- Lineage: generated table-level lineage (Mermaid) from the DAG definition, published in docs.
- **Right to erasure**: `ledgerlake erase --customer-id X` → DELETE across layers, VACUUM with a
  documented retention window, and an audit record proving completion (and why time travel stops
  being able to recover it after VACUUM).
- Audit queries using Delta history and time travel ("what did this report say on date D?").
- `make demo`: generate S → full pipeline → print a run summary, in < 10 minutes on CI.

**Accept:** `make demo` passes in CI; erasure test proves the customer is gone from every layer;
rerunning the same backfill twice leaves every gold table unchanged (test compares versions).

## Phase 6 — Performance lab (M scale)

Scripts in `perf_lab/`, each writing `perf_lab/results/<experiment>.json` (config, rows, median of 3
wall times, files scanned, key physical-plan lines) and a summary page `docs/perf-lab.md`:

1. Shuffle partitions: default vs tuned vs AQE coalescing.
2. Skewed join (one merchant ≈ 30% of transactions): baseline vs AQE skew join vs salting.
3. Broadcast hash join vs sort-merge join.
4. Small files: 2,000 tiny files vs after `OPTIMIZE`.
5. Data skipping: date partitioning vs `ZORDER BY account_id` for a point-lookup query.
6. Python UDF vs pandas UDF vs native functions for tokenization.
7. Cache/persist vs recompute in the multi-rule AML job.

State clearly that local-mode numbers on a small runner show *relative* effects only.

**Accept:** `make perf` runs all experiments in < 40 minutes; every experiment has a results file and
a written conclusion with the plan evidence.

## Phase 7 — Docs site

- MkDocs Material site, deployed by `.github/workflows/docs.yml` to GitHub Pages on push to main.
- Architecture overview with Mermaid: system context, end-to-end data flow, medallion layers,
  SCD2 state transitions, AML rule pipeline, streaming checkpoint/idempotency sequence.
- One page per module using the template in `.github/copilot-instructions.md`.
- ADRs (at least 8): Delta vs Iceberg, streaming file source vs Kafka, SCD2 MERGE strategy, HMAC
  tokenization vs encryption, partitioning vs Z-order, DQ quarantine vs fail-fast, in-repo DAG vs
  orchestrator, watermark length for late data.
- Runbooks: late data arrives after watermark, backfill a week, DQ error spike, manifest mismatch,
  erasure request, failed run recovery.

**Accept:** `mkdocs build --strict` passes; every module, ADR and runbook page exists and links work.

## Phase 8 — Cloud mapping + interview kit

- `docs/port-to-databricks.md`: component-by-component mapping (Auto Loader, Lakeflow Declarative
  Pipelines, Unity Catalog grants/masks/lineage, Jobs, Asset Bundles, liquid clustering, Photon),
  what changes, and a cost sketch.
- `docs/port-to-snowflake.md`: Snowpipe, Streams & Tasks, Dynamic Tables, masking and row access
  policies, Time Travel/Fail-safe, cost sketch.
- `docs/interview/`: 75+ questions with answers grouped by topic (ingestion, streaming, modelling,
  SCD, DQ, performance, governance/PII, BFSI regulation, system design), every answer citing files in
  this repo; a 45-minute system-design walkthrough script; "what I'd change at 100x"; the 10 hardest
  trade-offs in this project and how to defend each.

**Accept:** every interview answer cites at least one existing repo path (test checks the paths exist).

## Phase 9 — Hardening and polish

- README: one-paragraph pitch, architecture diagram, quickstart (3 commands), sample outputs,
  links to docs site, perf lab and interview kit; CI and docs badges.
- Coverage ≥ 80% on `src/ledgerlake/` enforced in CI.
- Re-read `PLAN.md`; list every acceptance check with pass/fail evidence in `docs/acceptance.md`;
  fix any failures.
- Final pass for dead code, TODOs and stale docs.

**Accept:** `docs/acceptance.md` shows every check passing; CI green on the PR.
