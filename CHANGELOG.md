# Changelog

All notable changes to this repository are documented here.
Actions are released together under the major tag (`v1`).

## Unreleased

### Added

- 2026-11-17 — `betterleaks`: README section "Weekly full-history audit": a scheduled `mode: git`,
  `log-opts: --all` workflow with a history baseline (`.betterleaks-history-baseline.json`) for
  findings that were already handled. `tests/scan-local.sh` takes `LOG_OPTS` and `BASELINE` to
  create it.

### Fixed

- 2026-12-22 — `betterleaks` base config: false positives found in most Plone backends are
  allowlisted, so their history audits need no baseline for them: the Jenkins `passwordVariable` argument
  (a variable name), shell arrays filled from a command, Python code passing an unquoted variable,
  `None` or `config.get()`, and the throwaway database passwords in `test/tests/*/run.sh` and
  `develop/docker-compose.yml`. Real values of the same shape are
  still reported.
- 2026-11-18 — `betterleaks` base config: the `.env` rule reported the committed setup file of the
  repositories that moved to Vitest (`.env` holding `VITEST_USE_SETUP=ON`) and the comment lines of
  the older Jest setup files. The rule now ignores comment lines and allows the Jest and the Vitest
  setup line, with or without its trailing comment; every other line is still reported.
- 2026-11-17 — `betterleaks` base config: a committed baseline file was reported by the generic rules
  (its redacted entries look like `password: 'REDACTED'`). Redacted values in `.betterleaks-*baseline.json`
  are allowlisted; a real value in such a file is still reported.

## v1 — 2026-11-17 (`3de517b`)

### Added

- 2026-11-04 — `betterleaks`: `mention-author` (default `false`) and `comment-token` inputs. On leaks,
  a commit comment @mentions the author so GitHub notifies them at their own address (works for
  no-reply commit emails). One comment per commit, updated on re-runs; bots and unlinked authors are
  skipped; a failed comment only logs a warning. Unit-tested with a fake `gh`
  (`tests/mention-author.test.sh`).

### Changed

- 2026-11-16 — `betterleaks`: Betterleaks image bumped to v1.10.1 (pinned by digest).

### Fixed

- 2026-11-04 — `betterleaks` base config: shell required-variable checks such as
  `: "${GH_TOKEN:?GH_TOKEN is required}"` were reported by `env-short-secret-assignment`. Matches of the
  form `NAME:?…` are allowlisted; defaults (`:-`) and plain assignments are still reported.

## v1 — before 2026-11-17 (up to `239d736`)

### Added (comparison with other Betterleaks and Gitleaks actions)

- 2026-11-03 — `betterleaks`: results on the check itself — one error annotation per finding at its
  file and line (also inline in pull request diffs), a notice for clean scans, and a job summary
  with all findings, scan details and config.
- 2026-11-03 — `betterleaks`: `baseline` input (default `.betterleaks-baseline.json`, used when
  present) so repositories with existing findings fail only on new ones;
  `tests/scan-local.sh <repo> dir --write-baseline` creates it.
- 2026-11-03 — `betterleaks`: `timeout-minutes` input (default 15). Enforced outside the scanner:
  Betterleaks' own `--timeout` stops early and still reports "no leaks found".
- 2026-11-03 — `betterleaks`: a scan that did not read the repository fails as an error instead of
  passing as clean (Betterleaks "partial scan" warning, or 0 bytes scanned in `dir` mode).
- 2026-11-03 — `betterleaks`: live validation explicitly disabled (`--validation=false`), so found
  secrets are never sent to provider APIs even if a future release changes the default.
- 2026-11-03 — `betterleaks` README: "Handling findings" — real secret → remove and rotate; one line →
  `betterleaks:allow`; pattern or comment-less file → repo allowlist; shared pattern → EEA base config;
  baseline only temporarily when adopting the scan. The job summary links to it.

### Added

- 2026-11-02 — `betterleaks`: composite action that scans for secrets with Betterleaks
  (`dir` or `git` mode), uploads a redacted JSON report, emails the committer and fails the job.
  Replaces the per-repository Betterleaks workflows.
- 2026-11-02 — `betterleaks`: shared EEA base config (`betterleaks/config/eea-base.toml`), applied
  automatically. Repository `.gitleaks.toml` files only need their own allowlists.
- 2026-11-02 — `betterleaks`: Betterleaks image pinned by tag and digest (v1.9.0), and a weekly
  update check that opens a tested bump PR.
- 2026-11-02 — Self-test workflow with a runtime-generated fake leak.
- 2026-11-03 — Self-test `notify` job: verifies the report artifact upload, the committer
  email (via a Mailpit SMTP service container) and the failing final step, so bumps of
  `upload-artifact` and `action-send-mail` are actually exercised.

- 2026-11-03 — `betterleaks`: `fallback-email` input, and lookup of the public email on the commit
  author's GitHub profile when the commit only has no-reply addresses.

- 2026-11-03 — `betterleaks` README: example workflow skips the duplicate `pull_request` scan for
  branches of the same repository (`push` covers them); `pull_request` only runs for forks.

### Changed (review of the action's shell code)

- 2026-11-03 — `betterleaks`: scan logic moved to `scripts/scan.sh`, shared by the action and
  `tests/scan-local.sh` (no more duplicated config merge); shellcheck-clean, `set -euo pipefail`.
- 2026-11-03 — `betterleaks`: the repository is mounted read-only into the scanner; the report is
  written under `RUNNER_TEMP` instead of the checkout.
- 2026-11-03 — `betterleaks`: the image pull is retried 3 times; pull failures and scanner errors fail
  the step as errors and no longer email the committer as if a leak was found.
- 2026-11-03 — `betterleaks`: the email names the scanned commit and the PR head branch (was the merge
  commit / `N/merge` on `pull_request`). New outputs `result` and `commit`.
- 2026-11-03 — `betterleaks`: inputs are validated (`mode`, boolean inputs, `path` and `config` must
  stay inside the workspace); an invalid `fallback-email` is reported.

### Fixed
- 2026-11-03 — `betterleaks` base config: `docker run -v "$PWD:/path"` was reported by
  `secret-literal-assignment` (`PWD` read as a password name). Allowlisted when the match is
  `PWD:/…` only; `pwd=…`, `DB_PWD: …` and similar are still reported.
- 2026-11-03 — `betterleaks`: the committer email was sent to `noreply@github.com` for commits made in
  the GitHub web UI. All no-reply addresses are now skipped and the chosen recipient is logged.

### Changed

- 2026-11-03 — Bumped `actions/checkout` to v7.0.1, `actions/upload-artifact` to v7.0.2 and
  `dawidd6/action-send-mail` to v24 (no input changes; send-mail ignores `HTTP_PROXY` since v20).
