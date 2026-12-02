# FlakeHunter — Engineering Plan

| | |
|---|---|
| **Owner** | Amit Tiwari ([@amitt00](https://github.com/amitt00)) |
| **Status** | Approved design, not yet implemented |
| **Language** | Go 1.22+ |
| **Repo** | `github.com/amitt00/flakehunter` |

> **For the implementer (human or AI agent):** This document is the single source of truth. Build it milestone by milestone (Section 12), in order. Each milestone must compile, pass `go test ./...` and `golangci-lint run`, and leave the repo in a releasable state. Follow the "Implementation rules" in Section 14. When a decision here is ambiguous, choose the simplest option that satisfies the acceptance criteria, and record the decision in `docs/DECISIONS.md`.

---

## 1. Problem

Flaky tests pass and fail on the same code. They:

- block merges and force engineers to re-run CI "until green";
- erode trust in the suite, so real failures get ignored;
- are invisible: nobody knows which tests are flaky, how often, or since when.

## 2. Goals

1. Parse test results from common CI report formats into one normalized model.
2. Keep a durable history of every test result per CI run.
3. Detect flaky tests reliably, with few false positives.
4. Let teams **quarantine** flaky tests so they do not block merges, in a language-agnostic way.
5. Automatically open and update a **GitHub issue** per flaky test.
6. Produce a **static HTML report** of flake rates.
7. Ship as a **single Go binary** and a **GitHub Action**.

## 3. Non-goals (v1)

- Re-running tests automatically (the CI system does that).
- Root-causing flakiness (e.g. detecting timing or ordering issues in code).
- A hosted multi-tenant SaaS or a live web server. The report is a static file.
- CI systems other than GitHub Actions for the Action wrapper. The CLI itself works in any CI.

## 4. Glossary

| Term | Meaning |
|---|---|
| **Run** | One CI execution, identified by `run_id` (e.g. GitHub `run_id` + `run_attempt`). |
| **Test ID** | Stable identity of a test: `suite` + `::` + `name`, e.g. `com.acme.UserServiceTest::testCreate` or `github.com/x/pkg::TestFoo/sub_case`. |
| **Result** | Outcome of one test in one run: `pass`, `fail`, `error`, or `skip`. `error` is treated as `fail` for detection. |
| **Flip** | Consecutive runs of the same test on the same branch where the outcome changes between pass and fail. |
| **Quarantine** | List of test IDs whose failures should not fail the build. |

## 5. User stories

1. *As a developer*, when CI fails only because of quarantined tests, the build still passes, and I see a clear note listing the quarantined failures.
2. *As a tech lead*, I can see the top 20 flakiest tests with flake rate, last-seen date, and a link to the issue.
3. *As a maintainer*, when a new test becomes flaky, an issue is opened automatically with its recent failure messages, and it is not duplicated on later runs.
4. *As a developer*, I can run FlakeHunter locally on report files without any GitHub token or database server.

## 6. Architecture

```
                 ┌──────────────────────────────── flakehunter (single binary) ────────────────────────────────┐
 report files ──►│ parser (junit | gojson | jest) ──► model.Result[] ──► store.Store (SQLite | Postgres)        │
                 │                                                             │                              │
                 │                                    detector ◄───────────────┘                              │
                 │                                       │                                                     │
                 │          ┌────────────────────────────┼─────────────────────────────┐                      │
                 │          ▼                            ▼                             ▼                      │
                 │   quarantine (file)          github (issues API)            report (HTML)                  │
                 │          │                                                                                  │
                 │        gate  ◄── report files of the current run                                           │
                 └─────────────────────────────────────────────────────────────────────────────────────────────┘
```

All components talk through small interfaces so each can be unit-tested with fakes.

## 7. Repository layout

```
flakehunter/
├── cmd/flakehunter/main.go          # CLI entrypoint (cobra)
├── internal/
│   ├── model/                       # Result, Run, TestStats, Outcome
│   ├── parser/                      # Parser interface + junit/, gojson/, jest/
│   │   └── testdata/                # sample reports used by tests
│   ├── store/                       # Store interface
│   │   ├── sqlite/                  # modernc.org/sqlite (pure Go, no CGO)
│   │   └── postgres/                # pgx/v5 (Milestone 6)
│   ├── detector/                    # flake detection algorithms
│   ├── quarantine/                  # read/write .flakehunter/quarantine.yaml
│   ├── gate/                        # pass/fail decision for the current run
│   ├── ghissues/                    # GitHub issue sync (google/go-github)
│   ├── report/                      # HTML report (html/template + embedded assets)
│   └── config/                      # .flakehunter.yaml loading + defaults
├── action.yml                       # composite GitHub Action
├── migrations/                      # SQL schema, embedded with go:embed
├── docs/
│   ├── ENGINEERING_PLAN.md          # this file
│   └── DECISIONS.md                 # running log of implementation decisions
├── .github/workflows/ci.yml         # lint + test + build on every push/PR
├── .golangci.yml
├── Makefile                         # build, test, lint, cover
├── go.mod
└── README.md
```

## 8. Data model

### 8.1 Go types (`internal/model`)

```go
type Outcome string

const (
    Pass  Outcome = "pass"
    Fail  Outcome = "fail"
    Error Outcome = "error"
    Skip  Outcome = "skip"
)

type Run struct {
    ID        string    // e.g. "8123456789-1" (run_id-run_attempt); unique
    Repo      string    // "owner/name"
    Commit    string    // full SHA
    Branch    string
    StartedAt time.Time
}

type Result struct {
    RunID      string
    TestID     string        // suite + "::" + name
    Suite      string
    Name       string
    Outcome    Outcome
    Duration   time.Duration
    Message    string        // failure message, truncated to 4 KB
    RetriedPass bool         // failed then passed on retry within the same run
}

type TestStats struct {
    TestID        string
    Runs          int       // non-skip results considered
    Failures      int
    Flips         int
    SameCommitFlake bool    // passed and failed on the same commit
    FlakeScore    float64   // 0..1, see Section 9
    FirstSeen     time.Time
    LastFailure   time.Time
    Classification string   // "flaky" | "broken" | "healthy"
}
```

### 8.2 SQL schema (`migrations/0001_init.sql`, SQLite and Postgres compatible)

```sql
CREATE TABLE runs (
    id          TEXT PRIMARY KEY,
    repo        TEXT NOT NULL,
    commit_sha  TEXT NOT NULL,
    branch      TEXT NOT NULL,
    started_at  TIMESTAMP NOT NULL
);

CREATE TABLE results (
    run_id      TEXT NOT NULL REFERENCES runs(id),
    test_id     TEXT NOT NULL,
    suite       TEXT NOT NULL,
    name        TEXT NOT NULL,
    outcome     TEXT NOT NULL CHECK (outcome IN ('pass','fail','error','skip')),
    duration_ms INTEGER NOT NULL,
    message     TEXT,
    retried_pass BOOLEAN NOT NULL DEFAULT FALSE,  -- failed, then passed on retry in the same run
    PRIMARY KEY (run_id, test_id)
);

CREATE INDEX idx_results_test   ON results(test_id);
CREATE INDEX idx_runs_commit    ON runs(commit_sha);
CREATE INDEX idx_runs_branch_ts ON runs(branch, started_at);

CREATE TABLE issues (
    test_id      TEXT PRIMARY KEY,
    issue_number INTEGER NOT NULL,
    state        TEXT NOT NULL      -- 'open' | 'closed'
);
```

- Ingest is **idempotent**: re-ingesting the same `run_id` replaces that run's results in one transaction (`DELETE` then `INSERT`).
- If a report contains the same test more than once in one run (e.g. built-in retries), store **one** row with the worst outcome (`error` > `fail` > `pass` > `skip`). If at least one attempt passed and at least one failed, set `retried_pass = TRUE` on that row. The detector treats `retried_pass` as a same-commit flake (Section 9, Signal A).

### 8.3 Store interface (`internal/store`)

```go
type Store interface {
    SaveRun(ctx context.Context, run model.Run, results []model.Result) error // idempotent per run.ID
    ResultsSince(ctx context.Context, since time.Time) ([]ResultRow, error)   // ResultRow = Result + Run fields
    UpsertIssue(ctx context.Context, testID string, number int, state string) error
    Issue(ctx context.Context, testID string) (number int, state string, ok bool, err error)
    Close() error
}
```

The store is selected by DSN: `sqlite://path/to/flakehunter.db` (default `.flakehunter/history.db`) or `postgres://...`.

## 9. Flake detection algorithm (`internal/detector`)

The input is all non-skip results within a lookback window (default **30 days**, max **500 runs per test**), grouped by `test_id`.

**Signal A: same-commit flake (high confidence).**
For each test, group results by `commit_sha`. If any commit has at least one `pass` and at least one `fail/error`, set `SameCommitFlake = true`. Any result with `RetriedPass = true` also sets it. Code did not change, so the outcome did. This is the strongest signal.

**Signal B: flip rate on the default branch.**
Take the test's results on the default branch (config `default_branch`, default `main`), ordered by `started_at`. Count flips (pass→fail or fail→pass between consecutive results).
`flipRate = flips / (n - 1)` when `n >= min_runs` (default **10**), otherwise 0.

**Signal C: intermittent failure rate.**
`failRate = failures / n`. Use the **Wilson score lower bound** (z = 1.96) of failRate so that tests with few runs do not get a high score from 1 failure in 2 runs.

**Score and classification**

```
FlakeScore = 1.0                                     if SameCommitFlake
           = max(flipRate, wilsonLower(failures, n)) otherwise

Classification:
  "broken"  if the last `broken_streak` (default 5) results on the default branch are all failures
            (consistently failing is a real bug, not flakiness; never quarantine these)
  "flaky"   if SameCommitFlake, or FlakeScore >= flake_threshold (default 0.10) and failures >= 2
  "healthy" otherwise
```

Output: `[]model.TestStats`, sorted by FlakeScore desc, then LastFailure desc.

**Required unit tests** (table-driven, in `detector_test.go`):
- always passing → healthy, score 0
- always failing for the last 5 runs → broken
- pass and fail on the same SHA → flaky, score 1.0
- 1 fail in 3 runs → healthy (below `min_runs`)
- alternating P/F over 20 runs → flaky
- 2 isolated fails in 100 runs → healthy (Wilson bound is below the threshold)
- skips are ignored and do not count as flips

## 10. CLI specification (`cmd/flakehunter`, using `spf13/cobra`)

Global flags: `--db <dsn>`, `--config <path>` (default `.flakehunter.yaml`), `--log-level`.
Exit codes: `0` ok, `1` gate failure (real test failures), `2` usage or config error, `3` internal error.

| Command | Purpose | Key flags |
|---|---|---|
| `ingest <files/globs...>` | Parse reports and save one run | `--format junit\|gojson\|jest\|auto` (auto = detect by content), `--run-id`, `--commit`, `--branch`, `--repo`, `--started-at`. All default from `GITHUB_*` env vars when present. |
| `analyze` | Run detection and print a table | `--since 30d`, `--json`, `--top 20`, `--update-quarantine` (writes the quarantine file) |
| `quarantine list\|add\|remove <test-id>` | Manage the quarantine file manually | `--reason` |
| `gate <files/globs...>` | Decide pass/fail for the current run | `--format`. Exit 1 only if a failed test is **not** quarantined. Prints quarantined failures separately. |
| `issues sync` | Open/update/close GitHub issues | `--repo`, `--token` (env `GITHUB_TOKEN`), `--dry-run`, `--label flaky-test` |
| `report` | Write the static HTML report | `--out flake-report.html`, `--since 30d` |
| `version` | Print the version (set via `-ldflags`) | |

Example `analyze` output:

```
TEST                                              SCORE  RUNS  FAILS  FLIPS  SAME-SHA  CLASS
com.acme.PaymentServiceTest::refundTimeout        1.00    42      6     10   yes       flaky
github.com/acme/api::TestWebhookRetry/slow        0.18    55      8     10   no        flaky
```

## 11. Component details

### 11.1 Parsers (`internal/parser`)

```go
type Parser interface {
    Parse(r io.Reader) ([]model.Result, error) // RunID is filled by the caller
}
```

- **JUnit XML** (`encoding/xml`). Accept both a `<testsuites>` root and a single `<testsuite>` root. `suite` = `testcase@classname` (falling back to `testsuite@name`), `name` = `testcase@name`. `<failure>` → fail, `<error>` → error, `<skipped>` → skip, otherwise pass. `time` is in seconds (float). Must handle nested `<testsuite>` elements.
- **go test -json** (line-delimited JSON events). Use the `Action` values `pass`/`fail`/`skip` on events that have a `Test` field. `suite` = `Package`, `name` = `Test` (subtests included, e.g. `TestA/case_1`). Collect `output` events per test as the message on failure. Ignore package-level events.
- **Jest JSON** (`jest --json`). `testResults[].assertionResults[]`: `suite` = test file path relative to rootDir, `name` = `ancestorTitles` joined with ` › ` + ` › ` + `title`. `status` passed/failed/pending|skipped|todo → pass/fail/skip. `failureMessages` joined become the message.
- **auto**: `<?xml` or `<testsuite` → junit; first line is JSON with `"Action"` → gojson; JSON object with `"testResults"` → jest.
- Add 2–3 real sample files per format in `internal/parser/testdata/`, including edge cases (empty suite, unicode names, nested suites, a 10k-test file for a benchmark).
- Failure messages are truncated to 4 KB. Strip ANSI color codes.

### 11.2 Quarantine (`internal/quarantine`)

File: `.flakehunter/quarantine.yaml`, committed to the user's repo.

```yaml
version: 1
tests:
  - id: "com.acme.PaymentServiceTest::refundTimeout"
    reason: "auto: same-commit flake"
    added: 2027-01-15
    issue: 42
```

- `analyze --update-quarantine` adds newly flaky tests and **never removes** entries automatically. Removal happens via `quarantine remove` or by the issue-close flow (Section 11.4).
- Matching is exact on test ID. Also support a `*` glob suffix (e.g. `pkg::TestIntegration*`).

### 11.3 Gate (`internal/gate`)

Parse the current run's reports → split failures into `quarantined` and `real` → print both lists → exit 1 if `real` is not empty. This works for any language because it judges the result files rather than changing how tests run.

### 11.4 GitHub issues (`internal/ghissues`, using `google/go-github`)

- For each test classified `flaky` without an open issue: create an issue titled `Flaky test: <test name>`, labelled `flaky-test`. The body contains:
  - a hidden marker `<!-- flakehunter:test-id=<id> -->` (used for de-duplication; search for it before creating, in case the local DB was lost);
  - score, runs, failures, first seen, and last failure;
  - the last 5 failure messages in collapsible `<details>` blocks, with links to the runs.
- For tests that already have an open issue: edit the body with updated stats. Do not add a comment on every run (no noise).
- If a test has been `healthy` for `heal_runs` (default 30) consecutive default-branch runs: comment "No failures in the last 30 runs, closing", close the issue, and remove the test from quarantine (in `--update-quarantine` mode).
- Respect rate limits: back off on 403/429 using the `Retry-After` header. `--dry-run` prints the planned actions only.

### 11.5 HTML report (`internal/report`)

A single self-contained HTML file (`html/template`, CSS and JS inlined via `go:embed`, no CDN). It contains:
- summary tiles: total tests, flaky, broken, quarantined, overall flake rate;
- a sortable table of flaky tests (score, runs, failures, last failure, issue link);
- a per-test sparkline of the last 30 outcomes (green/red cells), drawn as inline SVG;
- a daily chart of flaky failures over the lookback window (inline SVG, no chart library).

It can be published with GitHub Pages or uploaded as a workflow artifact.

### 11.6 GitHub Action (`action.yml`, composite)

Steps:
1. Download the released binary for the runner OS and arch (from GitHub Releases, pinned to the action's tag).
2. Restore history with `actions/cache/restore`, key `flakehunter-db-${{ github.repository }}-${{ github.run_id }}`, restore-keys `flakehunter-db-${{ github.repository }}-`.
3. `flakehunter ingest` with the `reports` input glob.
4. `flakehunter analyze --update-quarantine` (only on the default branch).
5. If `open-issues: true` and on the default branch, run `flakehunter issues sync`.
6. `flakehunter report` → upload as an artifact.
7. Save history with `actions/cache/save`.
8. If `gate: true`, run `flakehunter gate`. This sets the step result.

Inputs: `format`, `reports`, `github-token`, `open-issues` (default false), `gate` (default true), `db` (optional Postgres DSN; skips the cache steps), `config`.
Docs must say the action should run with `if: always()` after the test step, and that the test step should use `continue-on-error: true` when gate mode is on.

### 11.7 Configuration (`.flakehunter.yaml`)

```yaml
default_branch: main
lookback: 30d
min_runs: 10
flake_threshold: 0.10
broken_streak: 5
heal_runs: 30
issue_label: flaky-test
quarantine_file: .flakehunter/quarantine.yaml
```

CLI flags override the file, and the file overrides defaults. Validate on load and exit 2 with a clear message.

## 12. Milestones

Each milestone ends with: green CI, updated README roadmap checkbox, and a git tag (`v0.1.0`, `v0.2.0`, …).

| # | Deliverable | Acceptance criteria |
|---|---|---|
| **M0** | Scaffolding | `go.mod`, cobra root + `version`, Makefile, `.golangci.yml`, `.github/workflows/ci.yml` (lint, `go test -race -cover`, build). CI passes. |
| **M1** | Parsers + SQLite store + `ingest` | All three parsers with testdata and ≥90% coverage; `auto` detection works; ingest is idempotent (test: ingest the same run twice → same row count); embedded migrations run automatically. |
| **M2** | Detector + `analyze` | All detector table tests in Section 9 pass; `--json` output is stable (golden-file test); benchmark: 100k results analyzed in < 1 s. |
| **M3** | Quarantine + `gate` | Gate exits 0 when only quarantined tests fail and 1 otherwise (integration test using testdata); glob matching works; `--update-quarantine` never removes entries. |
| **M4** | GitHub issues + Action | `issues sync` tested against an `httptest` fake GitHub API (create, update, de-dupe via marker, close); `action.yml` works in an `examples/` workflow in this repo; GoReleaser builds linux/darwin/windows amd64/arm64 binaries on tag. |
| **M5** | HTML report | Golden-file test of the rendered HTML; the file opens offline; it renders a 1,000-test history without lag. |
| **M6** | PostgreSQL store | Same `Store` contract tests run against SQLite and Postgres (Postgres via **Testcontainers-go**); DSN switch works. |
| **M7** | Dogfooding and polish | FlakeHunter runs on its own CI; the README shows a real screenshot of the report; publish to the GitHub Marketplace. |

## 13. Testing strategy

- **Unit tests:** table-driven for parsers, detector, quarantine matching, and gate decisions.
- **Contract tests:** one shared test suite (`store/storetest`) that every `Store` implementation must pass.
- **Golden files:** `analyze --json` and the HTML report, stored under `testdata/golden/`. Update them with `go test ./... -update`.
- **Integration tests:** an end-to-end CLI test that builds the binary, ingests 30 synthetic runs, then asserts `analyze` and `gate` output and exit codes.
- **Fake GitHub:** `net/http/httptest` server implementing only the issue endpoints used.
- **Benchmarks:** parser throughput (10k-test JUnit file) and detector speed (100k results).
- **Synthetic data generator:** `internal/testutil/gen.go` creates N runs with configurable flaky, broken, and healthy tests from a fixed seed. It is used by integration tests and benchmarks.

Coverage target: ≥ 80% overall, ≥ 90% for `parser` and `detector`.

## 14. Implementation rules

1. Go 1.22+, standard library first. Allowed dependencies: `spf13/cobra`, `gopkg.in/yaml.v3`, `modernc.org/sqlite`, `jackc/pgx/v5`, `google/go-github`, `testcontainers-go`, `stretchr/testify` (tests only). Ask the owner before adding anything else.
2. No CGO (the binary must cross-compile cleanly).
3. Pass `context.Context` through all I/O. No global state except the cobra root.
4. Wrap errors with `fmt.Errorf("...: %w", err)`. Never print and also return the same error.
5. Use `log/slog` for logs; logs go to stderr, command output to stdout.
6. Every exported identifier has a doc comment. `golangci-lint` must be clean (enable `govet`, `staticcheck`, `errcheck`, `revive`, `gocyclo` with max 15).
7. Make small commits using Conventional Commit messages (`feat(parser): add go test -json parser`).
8. Keep the README roadmap and `docs/DECISIONS.md` updated as you go.
9. Never commit secrets. The GitHub token comes only from a flag or the `GITHUB_TOKEN` env var.

## 15. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Test IDs change when tests are renamed, so history is lost | Accepted for v1. Document it. A future `alias` field in config could fix it. |
| Cache eviction in GitHub Actions loses SQLite history | Detection degrades gracefully; issue de-dupe uses the body marker, not the DB; recommend the Postgres DSN for large repos. |
| False positives quarantine a real regression | Broken tests (consistent failures) are never auto-quarantined; the same-commit signal is required for score 1.0; every quarantine is visible in an issue. |
| Huge reports exhaust memory | Stream parse (`xml.Decoder.Token`, `bufio.Scanner` for JSON lines). Truncate messages. |
| Noisy GitHub notifications | Edit the issue body instead of commenting; close only after `heal_runs` healthy runs. |

## 16. Future work

- More report formats: TRX (.NET), TAP, pytest JSON.
- Detect order-dependent tests by comparing shuffled runs.
- A Slack/webhook notifier.
- Auto-generated skip flags for test runners (`go test -skip`, JUnit 5 tags, `jest --testNamePattern`).
- A small hosted dashboard backed by Postgres.
