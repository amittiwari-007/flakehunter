# FlakeHunter

> 🚧 **Status: in active development.** The design is complete ([docs/ENGINEERING_PLAN.md](docs/ENGINEERING_PLAN.md)); implementation is in progress. See the [roadmap](#roadmap) for what works today.

**FlakeHunter finds flaky tests in your CI before they waste your team's time.**

It reads the test reports your CI already produces (JUnit XML, `go test -json`, Jest JSON), keeps a history of every test across runs, and flags tests that pass and fail without any code change. Flaky tests can then be **quarantined** so they stop blocking merges, while a tracking issue is opened automatically so they still get fixed.

## Why

Flaky tests are one of the biggest sources of wasted developer time in CI:

- Engineers re-run pipelines "until green" and lose trust in the test suite.
- Real failures get ignored because "that test is always flaky."
- Nobody knows *which* tests are flaky, how often, or since when.

FlakeHunter turns that into data: a per-test flake score, a history of every pass/fail, and an automated workflow to quarantine and track flaky tests.

## How it works

```
 CI run ──► test reports ──► flakehunter ingest ──► history store (SQLite / PostgreSQL)
                                                           │
                         flakehunter analyze  ◄────────────┘
                                 │
          ┌──────────────────────┼───────────────────────┐
          ▼                      ▼                       ▼
   quarantine list        GitHub issues           HTML report
 (flakehunter gate)    (one per flaky test)   (flake rate per test)
```

1. **Ingest** – parse test reports from each CI run and record every test result with its commit SHA, branch, and run ID.
2. **Analyze** – detect flaky tests:
   - **Definite flake:** the same test both passed and failed on the *same commit*.
   - **Statistical flake:** a test flips between pass and fail on the default branch more often than a configurable threshold.
3. **Act**
   - `flakehunter gate` – fail the build only on *non-quarantined* failures.
   - Open (or update) a GitHub issue per flaky test with its failure history.
   - Generate a static HTML report showing flake rate per test and over time.

## Quick start (planned interface)

```bash
# Install
go install github.com/amitt00/flakehunter/cmd/flakehunter@latest

# Record results from a CI run
flakehunter ingest --format junit --commit $GIT_SHA --branch main --run-id 1234 reports/*.xml

# Find flaky tests
flakehunter analyze

# Fail the build only on real (non-quarantined) failures
flakehunter gate --format junit reports/*.xml

# Build an HTML report
flakehunter report --out flake-report.html
```

### GitHub Action (planned)

```yaml
- name: FlakeHunter
  if: always()
  uses: amitt00/flakehunter@v1
  with:
    format: junit
    reports: "build/test-results/**/*.xml"
    github-token: ${{ secrets.GITHUB_TOKEN }}
    open-issues: true
```

## Supported report formats

| Format | Produced by |
|---|---|
| JUnit XML | JUnit/Gradle/Maven, pytest (`--junitxml`), Jest (`jest-junit`), most CI tools |
| `go test -json` | Go's built-in test runner |
| Jest JSON | `jest --json` |

## Roadmap

- [ ] M1 – Core: parsers + SQLite history store + `ingest` command
- [ ] M2 – Detection: `analyze` with same-commit and statistical flake detection
- [ ] M3 – Quarantine: quarantine file + `gate` command
- [ ] M4 – GitHub integration: composite Action + automatic issues
- [ ] M5 – HTML report / dashboard
- [ ] M6 – PostgreSQL backend for shared, long-term history

## Tech stack

Go · SQLite (pure-Go driver) · PostgreSQL (pgx) · GitHub REST API · GitHub Actions

## Contributing

The full design, data model, algorithms, and milestone plan are in [docs/ENGINEERING_PLAN.md](docs/ENGINEERING_PLAN.md). Issues and PRs are welcome.

## License

MIT
