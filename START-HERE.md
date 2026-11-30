# Start here: running LedgerLake on the Copilot cloud agent

Copilot cloud agent sessions on GitHub Actions stop at **59 minutes**, and you can't raise that limit.
So the 6–9 hour run is about 9–11 chained sessions. Each one reads `PROGRESS.md`, does the next
phase, commits as it goes and leaves a handoff note for the next session. Starting each session
takes you one comment.

## 1. Create the repo (one time, about 5 minutes)

Make the repo public. Actions minutes are free on public repos, GitHub Pages works on any plan,
and all the data is synthetic.

```bash
cd ledgerlake-copilot-kit
```

```bash
git init -b main && git add -A && git commit -m "LedgerLake: plan, rules and Copilot setup"
```

```bash
gh repo create ledgerlake --public --source . --push
```

Next:

- Open the **Actions** tab and check that **Copilot Setup Steps** ran green. It installs Java 17,
  PySpark 4 and Delta, and preloads the Delta jars. If it failed, fix it now, because every session
  depends on it.
- Go to **Settings → Pages → Source** and choose **GitHub Actions**. Phase 7 deploys the docs site there.

## 2. Kick off session 1

Open github.com/copilot/agents (or the Agents panel in your repo, or use "Delegate to cloud agent"
from VS Code). Select the `ledgerlake` repo, choose the strongest model available, and paste:

```text
Build LedgerLake as specified in PLAN.md, following .github/copilot-instructions.md exactly.
This is a multi-session autonomous build: each session is capped at 59 minutes, so follow the
session protocol — commit and push after every working slice, stop new work at 45 minutes, and
leave a precise handoff in PROGRESS.md. Never ask me questions; decide, log the decision in
docs/decisions-log.md, and continue. Start with Phase 0 and complete as many phases as fit.
Open a single pull request for the whole build and keep all later sessions on that PR.
```

## 3. Continue, about once an hour

When a session finishes (you'll get a notification and the PR will show the agent has stopped),
comment on the PR:

```text
@copilot Continue LedgerLake: follow the session protocol in .github/copilot-instructions.md,
resume from the handoff in PROGRESS.md, and complete as many phases as fit in this session.
```

Before you comment, skim the latest handoff note in `PROGRESS.md`. If a phase is stuck on the same
problem for two sessions, mention the problem in your comment, for example
"Phase 3 SCD2 out-of-order test is failing: fix that first".

## 4. Finish

When every phase in `PROGRESS.md` shows `DONE` and `docs/acceptance.md` is all passing:
review the PR, merge it, and the docs site deploys to `https://<you>.github.io/ledgerlake/`.

## Rough timeline

| Session | Expected work |
|---|---|
| 1 | Phase 0, start of Phase 1 |
| 2 | Phase 1 (generator + ground truth) |
| 3 | Phase 2 (bronze, streaming, manifests) |
| 4–5 | Phase 3 (SCD2, DQ engine, tokenization) |
| 6 | Phase 4 (gold, AML, fraud, cash report, loan staging) |
| 7 | Phase 5 (DAG, erasure, demo) |
| 8 | Phase 6 (perf lab) |
| 9 | Phase 7 (docs site) |
| 10 | Phase 8 (Databricks/Snowflake mapping, interview kit) |
| 11 | Phase 9 (polish, acceptance) |
