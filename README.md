# Default community templates

This is the community `.github` repository for [@89jobrien](https://github.com/89jobrien).
GitHub applies these defaults to every repository under the account that does
not define its own:

- `.github/ISSUE_TEMPLATE/*` — bug report, feature request, and refactor issue forms
- `docs/pull_request_template.md` — default pull request template

Repositories with their own templates override these defaults.

## Reusable workflows

`.github/workflows/` holds reusable (`workflow_call`) workflows that caller
repositories invoke with a thin stub (`uses: 89jobrien/.github/.github/workflows/<name>.yml@main`):

- `ci.yml` — fmt/clippy/test gates; runs `taskit check ci` when the caller repo has a `taskit.toml`, generic cargo gates otherwise (uploads `*.snap.new` artifacts on failure)
- `ci-watchdog.yml` — opens/tracks an issue when the default branch CI stays red past a threshold
- `issue-triage.yml` — ensures standard labels, keyword-labels, auto-assigns the maintainer
- `pr-triage.yml` — auto-assigns, size-labels, welcomes first-time contributors
- `pr-labeler.yml` — wraps `actions/labeler` with the caller's `.github/labeler.yml`
- `stale.yml` — marks and closes stale issues/PRs
- `dependabot-auto-merge.yml` — auto-merges dependabot patch/minor PRs once checks pass (majors stay manual)
- `dependency-review.yml` — fails PRs introducing known-vulnerable dependencies
- `cargo-audit.yml` — runs `cargo audit` against the caller's `Cargo.lock`
