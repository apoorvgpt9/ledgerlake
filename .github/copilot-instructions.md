# LedgerLake — rules for every Copilot session

LedgerLake is a BFSI lakehouse reference platform (PySpark 4 + Delta Lake 4) that runs end to end
on a single GitHub Actions runner. The full spec is `PLAN.md`; live status is `PROGRESS.md`.
You are working **autonomously across many sessions of at most 59 minutes each**. Nobody will answer
questions mid-session, so decide, record the decision, and keep going.

## Session protocol (do this every session, in order)

1. Run `date -u` and note the session start time.
2. Read `PLAN.md`, then `PROGRESS.md`. Pick the first phase whose status is not `DONE`.
   If it is `IN PROGRESS`, read its handoff notes and resume exactly from "Next step".
3. Set that phase to `IN PROGRESS` in `PROGRESS.md`.
4. Work in small slices. After each slice that has passing tests, **commit and push** (report progress).
   Never hold more than ~10 minutes of work uncommitted — the session can be cut off at 59 minutes.
5. Check `date -u` between slices. **At 45 minutes elapsed: start nothing new.** Get `make test` green,
   then update `PROGRESS.md` (status, done, left, exact next step, known issues) and push.
6. If a phase meets every acceptance check in `PLAN.md` with time to spare, mark it `DONE`
   (with the date and the commands you ran) and start the next phase.
7. Ambiguity → choose the simplest option that satisfies `PLAN.md`, then add one line to
   `docs/decisions-log.md` (date, phase, decision, why). Never stop to ask.

## Hard rules

- Never delete, skip or weaken a test to make it pass. Fix the code or record a known issue.
- Never commit generated data, checkpoints, `spark-warehouse/` or `site/` (see `.gitignore`).
- No cloud accounts, no secrets, no network calls except package installs. Synthetic data only;
  all PII is fake (Faker). Tokenization salt comes from env var `LEDGERLAKE_TOKEN_SALT` with a
  clearly-marked dev default.
- Add dependencies only to `requirements-dev.txt` and only when the standard library, PySpark or an
  existing dependency can't do it.
- Every phase leaves `make test` and `make lint` green.

## Engineering conventions

- Python 3.12, type hints, `ruff` clean. Package lives in `src/ledgerlake/`; tests in `tests/`.
- One `SparkSession` factory (`ledgerlake.spark.get_spark`) with Delta configured; tests use a
  session-scoped fixture with `local[2]` and `spark.sql.shuffle.partitions=4`.
- Unit suite must finish in under 4 minutes on 2 vCPU / 7 GB. Use tiny hand-built fixtures
  (chispa for DataFrame equality); scale runs belong in `make demo` / perf lab, not unit tests.
- Prefer native Spark functions over Python UDFs (the perf lab measures why). No `collect()` /
  `toPandas()` on unbounded data.
- Table writes are idempotent: rerunning any step for the same date range gives the same result
  (MERGE or `replaceWhere`, never blind append for reprocessed data).
- Comments explain *why*, not *what*. No speculative abstractions.

## Docs voice (for everything under `docs/`)

Written for a senior data engineer preparing for Staff/Principal interviews in banking.
Each module page uses: What it does · How it works (Mermaid diagram) · Design decisions & named
trade-offs · Failure modes & how they're handled · What changes at 100x scale · BFSI/GRC angle
(controls, audit evidence, regulation) · Interview questions with answers that cite repo file paths.
