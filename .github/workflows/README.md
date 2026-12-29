# Reusable workflows

Every workflow here except the `self-*.yaml` ones is a reusable workflow (`on: workflow_call`). Callers copy a stub from `templates/workflows/`, pin this repo by full SHA with a `# vX.Y.Z` comment, and own triggers, path filters, and concurrency. Inputs listed below are a summary; see the file header and `on.workflow_call.inputs` block of each file for the authoritative input list and defaults.

All callees declare top-level `permissions: contents: read` and set `timeout-minutes` on every job. A callee cannot hold more permissions than the calling job grants, so the "Caller permissions" below go on the caller's job, not its top level. Secrets are passed explicitly by name; never use `secrets: inherit`.

R package and test jobs set `R_PROFILE_USER=/dev/null` and `RENV_CONFIG_AUTOLOADER_ENABLED=false` at job level. During `setup-r-dependencies` only, the package workflows and the R setup composite set `R_PROFILE_USER=~/.Rprofile`. This selects setup-r's repositories for pak even when the checkout has its own `.Rprofile`. The project profile stays out of the session and renv autoloading stays disabled.

Callee concurrency is limited to the jobs that need serialization: Pages deploys (group `pages`), releases (group `release`), and rolling prereleases (one group per tag), all with `cancel-in-progress: false`.

## `r-cmd-check.yaml`

Runs `R CMD check` through `r-lib/actions/check-r-package` across an OS and R matrix, with `fail-fast: false`, and uploads testthat snapshots. Inputs: `matrix` (JSON array of `{os, r}` objects; default is release on ubuntu, windows, and macos; add `{"os":"ubuntu-latest","r":"oldrel-1"}` or `devel` in the caller), `quarto` (bool), `setup-air` (bool, for packages that shell out to air), `extra-packages` (default `any::rcmdcheck`), `error-on` (default `warning`), and `testthat-parallel-windows` (bool, default false, which sets `TESTTHAT_PARALLEL=FALSE` only on Windows; elsewhere the variable stays unset so package defaults apply). Secrets: none. Caller permissions: `contents: read`. Do not add `paths-ignore` entries for `DESCRIPTION`, `NAMESPACE`, or `.github/**` in the caller. See file header for the authoritative input list.

## `test-coverage.yaml`

Runs `covr::package_coverage()` once on ubuntu-latest with R release, writes `cobertura.xml` as an artifact, and writes a coverage summary to the step summary. There is no OS matrix; OS coverage belongs to r-cmd-check. Inputs: `codecov` (bool, default false; uploads through Codecov OIDC with no token) and `quarto` (bool). Thresholds and PR comments live in the caller's `codecov.yml`, not in the workflow. Secrets: none. Caller permissions: `contents: read` and `id-token: write`. The job declares `id-token: write`, so callers must grant it even when `codecov` is false. See file header for the authoritative input list.

## `build-package.yaml`

Builds the R source tarball with `R CMD build` and uploads it as a workflow artifact. Package name and version come from DESCRIPTION. Inputs: `quarto` (bool, for Quarto vignettes) and `pre-build-script` (optional repo-relative R script run before the build; ComptoxR's stable stripped-exports profile goes here). Output: `artifact-name`. Secrets: none. Caller permissions: `contents: read`. See file header for the authoritative input list.

## `pkgdown.yaml`

Builds a pkgdown site and deploys it with the Pages artifact actions. The build job runs on every event with `contents: read`. The deploy job is skipped on `pull_request`, holds `pages: write` and `id-token: write`, and uses concurrency group `pages` without cancel. Inputs: `quarto` (bool) and `pre-build-script` (optional R script run before the build, for example ComptoxR's `check_public_api`). Secrets: none. Caller permissions: `contents: read`, `pages: write`, `id-token: write`. The repo's Pages source must be set to "GitHub Actions". See file header for the authoritative input list.

## `release-r-package.yaml`

Stable release for R packages. The `release-mode` input defaults to `direct`, preserving existing callers: bump, generate NEWS, check the source tarball, atomically push main and the version tag, then publish. `prepare-pr` instead pushes a `release/vVERSION` branch and opens a PR after the check; it never pushes main or the remote version tag. After that PR is reviewed and merged, run `publish` from main to check and release the merged version without bumping or regenerating NEWS. Publication is manual so unrelated merges never cut a release. Publishing reruns accept an existing tag only when it points to the same checked commit, and never force-update version tags. Prefer rerunning failed jobs in the original run if publishing fails after the tag push.

Inputs: `release-mode` (`direct`, `prepare-pr`, `publish`), `version-type` (`major`, `minor`, `patch`, `dev`; ignored when publishing), `notes-mode` (`autonewsmd`, `generate-notes`), `news-postprocess-script`, `pre-release-check-script`, `quarto`, and `dry-run`. Dry runs do not push refs, open PRs, or publish. A publish operation builds the exact merged tree and extracts the existing NEWS section when using autonewsmd. Release PR commits omit CI-skip markers so their checks run. If branch push succeeds but PR creation fails, open a PR from the existing `release/vVERSION` branch rather than preparing another version.

Secrets: `RELEASE_PAT` remains required for compatibility. Use a fine-grained PAT with Contents read/write; `prepare-pr` also needs Pull requests read/write to open the PR and trigger its checks. Only direct releases need permission to bypass a PR-only main rule. Checkout uses the read-only job token with `persist-credentials: false`; the PAT is passed only to ref-push and PR-creation steps after checks. Caller permissions remain `contents: write`; no additional GITHUB_TOKEN permissions are required. The callee owns concurrency group `release`, with no cancellation, and separate groups for dry runs. See `templates/workflows/release-r-package-pr.yaml` for the PR release caller.

## `notify-downstream.yaml`

Sends a `repository_dispatch` event to each listed repository, so downstream repos can react to a release immediately. Inputs: `event-type` (required; `^[a-z0-9-]+$`) and `repositories` (whitespace or newline separated `owner/repo`; empty sends nothing). A failing repository does not stop the rest; the job fails at the end and names each failure. Secrets: `DISPATCH_PAT` (required; fine-grained, Contents read/write on only the repos it notifies). Caller permissions: `contents: read`. Run it as a job that `needs` the release job, because releases created with `GITHUB_TOKEN` do not trigger `on: release` workflows. See `templates/workflows/release-r-package-pr-notify.yaml`.

## `track-release-pr.yaml`

Opens or updates one PR that moves a dependency pin to an upstream repo's latest published release. Inputs: `upstream` (required, `owner/repo`), `pin-type` (required: `description-remote` rewrites `<upstream>@<tag>` in `DESCRIPTION`; `workflow-sha` rewrites `uses: <upstream>/<path>@<sha>` pins in `.github/**/*.yaml|yml` to the release's commit SHA with a `# <tag>` comment), `base` (default `main`), and `auto-merge` (bool, default false). With `auto-merge`, the workflow turns on GitHub auto-merge (squash, with `BUMP_PAT`, so the merge push starts the downstream repo's workflows) for a bump within the same major version, and turns it off when the current version is unknown or when a major release replaces the bump on the branch. It skips with a notice while the base branch has no required-status-checks rule, and fails if repo setting "Allow auto-merge" is off. Auto-merge is only attempted when the workflow opens or edits the PR: a bump PR opened before the setting was on stays manual. Require a check that runs the bumped workflows (for example R CMD check without a path filter), or a broken baseline release merges everywhere at once. The tag always comes from `releases/latest`, never the event payload, and a release older than the current pin is ignored. The PR uses the fixed branch `chore/bump-<repo>` (lowercased repo name). When a newer release arrives, the branch is force-pushed (leased to the tip it just inspected) and the PR edited in place, but only if the branch tip is the workflow's own commit; a commit added by anyone else is left alone. A PR for the same release (same title) in any state, including one closed on purpose, stops the run before it pushes, so a closed bump stays closed even after the base branch moves. Secrets: `BUMP_PAT` (required; Contents and Pull requests read/write, plus Workflows read/write for `workflow-sha`). Caller permissions: `contents: read`. The PAT pushes and opens the PR so its checks run. The caller owns triggers (`repository_dispatch`, `workflow_dispatch`, a weekly backstop) and concurrency. See `templates/workflows/track-release-pr.yaml`.

## `dependabot-automerge.yaml`

Turns on GitHub auto-merge (squash) for a Dependabot PR whose highest update, read with `dependabot/fetch-metadata`, is a minor or patch version. A major or unparsed update gets a notice and auto-merge is turned off, so a PR that grows a major update after a rebase waits for a person. The job runs only when the PR author is `dependabot[bot]`. GitHub merges only after the required checks pass, so the workflow does not enable auto-merge while the base branch's ruleset (rulesets only, not classic branch protection) has no required-status-checks rule; it leaves a notice instead of merging an unchecked PR. Repo setting "Allow auto-merge" must be on, or the merge step fails. Pick required checks that run on every PR (Commit Lint, Gitleaks): a required check behind a path filter never reports on other PRs and blocks them. Auto-merge is turned on with `GITHUB_TOKEN`, so the merge push starts no workflows: push-triggered runs on main (releases, pkgdown deploys, R CMD check on main, rolling prereleases) wait for the next human merge, which also keeps Dependabot bumps from reaching downstream repos with no person in the loop. Inputs: none. Secrets: none. Caller permissions: `contents: write` and `pull-requests: write` on the calling job. Trigger it from `pull_request`. See `templates/workflows/dependabot-automerge.yaml`.

## `rolling-prerelease.yaml`

Builds an R package from a ref and publishes it to a moving prerelease tag such as `package-latest` or `integration-latest`. The tag moves only after every asset has uploaded, and stale assets are pruned. Inputs: `ref` (default `main`), `tag` (default `package-latest`), `build-binaries` (bool; adds Windows and macOS binaries), and `require-dev-version` (bool; fails unless the version has four components, the `.9000` guard). Secrets: none (uses `GITHUB_TOKEN`). Caller permissions: `contents: write` on the calling job; only the publish job uses it. Concurrency is one group per tag, no cancel. See file header for the authoritative input list.

## `commit-lint.yaml`

Checks every non-merge PR commit subject and the PR title (the squash-merge subject) against Conventional Commits restricted to the autonewsmd types. It also checks that the head branch name is Conventional Branch `type/description`, where type is `feature`, `feat`, `bugfix`, `fix`, `hotfix`, `release`, `chore`, `ci`, `docs`, `refactor`, or `test`, with no agent or model tokens (codex, claude, ai/, copilot, gpt, and similar). The names `main`, `master`, `develop`, and `staging` are also allowed as head branches. It rejects AI attribution in every PR commit, merge commits included, and in the PR description: a `Co-authored-by:` trailer naming an AI tool or vendor, a line starting "Generated with/by <AI tool>" or with the robot emoji, and an author or committer email at `anthropic.com` or `openai.com`. Prose that only names a tool passes. Descriptions of PRs opened by `github-actions[bot]` or `dependabot[bot]` are skipped, because they quote upstream changelogs. Values are read through `env:`, and no Node is needed. All non-merge commits are checked, including commits using bot author names. Only the branch-name exemption uses the authenticated PR author login. Inputs: `types` (default `feat|fix|refactor|perf|build|test|ci|docs|style|chore`) and `scope-regex` (default `[A-Za-z0-9_]+`). Secrets: none. Caller permissions: `contents: read`. Trigger it from `pull_request` with types `opened, edited, synchronize, reopened` and no branch filter, so title and description edits re-run the check and PRs to a `staging` branch are covered too. Never write the literal `[skip ci]` (or `[ci skip]`, `[no ci]`, `[skip actions]`, `[actions skip]`) anywhere in a commit message, body included: when the PR's head commit carries it, GitHub skips every `push` and `pull_request` workflow, and no checks appear at all. Only the release workflow's own bot commit uses it. See file header for the authoritative input list.

## `docs-check.yaml`

Fails a PR until user docs are confirmed. It passes when the PR body has a ticked `- [x] User docs` box (copy `templates/config/pull_request_template.md` to `.github/pull_request_template.md`). With `diff-mode` it also passes when no changed file matches `code-regex`, or when a changed file matches `docs-regex`, using `git diff base...head` on the PR. The box is the override for code changes that need no docs, such as internal refactors. Inputs: `diff-mode` (bool, default true), `code-regex` (default `^R/`), and `docs-regex` (default `^(man|vignettes)/|^README\.(Rmd|md)$`). Secrets: none. Caller permissions: `contents: read`. Trigger it from `pull_request` with types `opened, edited, synchronize, reopened`, so ticking the box re-runs the check, and add no path filter: a required check that never runs blocks merge. Make `Docs Check / Docs confirmation` a required status check on `main`. See file header for the authoritative input list.

## `gitleaks.yaml`

Scans full git history (`fetch-depth: 0`) with gitleaks-action and reads the caller's repo-root `.gitleaks.toml`. Bot commits are scanned too; there is no actor skip. Inputs: none. Secrets: `GITLEAKS_LICENSE` (optional; only for organization-owned repos). Caller permissions, granted on the calling job: `contents: read` and `pull-requests: read` (the action lists a pull request's commits through the API; a caller that grants less fails at startup). PR comments are disabled, so no write permission or PAT is needed. The caller template scans pushes to `main` and `master` and every pull request; add other long-lived branches (for example `staging`) to `push.branches`. Keep the weekly `schedule` in the caller and change the cron minute per repo to stagger runs. See file header for the authoritative input list.

## `quarto-pages.yaml`

Renders a Quarto project and deploys it to GitHub Pages. The build runs on pull requests as a check, and deploy is skipped on `pull_request`. The deploy job holds `pages: write` and `id-token: write` and uses concurrency group `pages` without cancel. Inputs: `quarto-version` (required; pin a specific release), `output-dir` (default `_site`), and `needs-r` (bool; installs R and restores `renv.lock` if present). With `needs-r: false`, every `.qmd` with R chunks needs committed `_freeze/` output, and the build fails fast with a clear message when it is missing. Secrets: none. Caller permissions: `contents: read`, `pages: write`, `id-token: write`. See file header for the authoritative input list.

## `r-renv-tests.yaml`

Runs testthat for R projects that are not packages, against the environment in `renv.lock`. R is installed with `r-version: renv` and packages with `setup-renv`. Inputs: `os` (default `ubuntu-latest`), `test-dir` (default `tests/testthat`), `test-filter` (optional; concert's locked lane passes `review|modules-render`), `air-format-check` (bool; runs `air format --check .` once), `shiny-smoke` (bool; starts the app in the background, waits for `Listening on`, then stops it), and `shiny-run-command` (R expression that starts the app; default `shiny::runApp(port=3838, launch.browser=FALSE)`). Secrets: none. Caller permissions: `contents: read`. Timeout is 45 minutes, which guards against hung renv restores on Windows. See file header for the authoritative input list.

## `r-format-lint.yaml`

Checks R formatting with `air format --check .` and lints with jarl through `etiennebacher/setup-jarl`, which runs `jarl check --output-format github` and annotates the PR. The jarl step runs even when air fails. Repo-local `air.toml` and `jarl.toml` apply. Inputs: `air-version` (default `0.13.0`) and `jarl-version` (default `0.7.1`); the defaults must equal the frozen revs of the air and jarl hooks in `templates/config/.pre-commit-config.yaml` (the tests check it). Secrets: none. Caller permissions: `contents: read`. One ubuntu job, timeout 5 minutes. Needs baseline v2.5.0 or newer. Adoption steps are in the README, "Formatting and linting". See file header for the authoritative input list.

## `lint-workflows.yaml`

Runs actionlint and zizmor over the caller's `.github/workflows/`. zizmor flags `${{ inputs.* }}` or `${{ github.event.* }}` interpolated into `run:` scripts, missing permissions, and unpinned actions. Inputs: none. Secrets: none. Caller permissions: `contents: read`. Trigger it on changes to `.github/**`. See file header for the authoritative input list.

## `add-to-project.yaml`

Adds the issue or pull request that triggered the caller to a GitHub Project with `actions/add-to-project`. A project's built-in auto-add workflow covers one repository; this covers any repo that calls it. Inputs: `project-url` (required). Secrets: `ADD_TO_PROJECT_PAT` (required; classic PAT with the `project` scope, plus `repo` when the calling repository is private, because `GITHUB_TOKEN` cannot write to a user-level project). Caller permissions: `contents: read`. The caller template triggers on `issues: types: [opened]`. See file header for the authoritative input list.

## `self-lint.yaml`

Not reusable by other repos. Runs `lint-workflows.yaml` and the workflow regression tests against this repository on pull requests that touch `.github/**`, `tests/**`, `templates/config/.gitignore*` or `templates/config/.pre-commit-config.yaml`. `self-release.yaml` calls it on every push to `main`.

## `self-gitleaks.yaml`

Not reusable by other repos. Calls `gitleaks.yaml` on every pull request to this repository, with the calling job granting exactly the permissions the callee requests, so a mismatch fails here first. Dispatch it for a full-history scan.

## `self-commit-lint.yaml`

Not reusable by other repos. Runs `commit-lint.yaml` on every pull request to this repository, so PR titles and commit subjects stay readable by `self-release.yaml`.

## `self-add-to-project.yaml`

Not reusable by other repos. Calls `add-to-project.yaml` for each new issue in this repository, adding it to the cross-repo Tooling project.

## `self-release.yaml`

Not reusable by other repos. On each push to `main` it waits for `self-lint.yaml`, picks the next `vX.Y.Z` from the Conventional Commit subjects since the last tag, and publishes a GitHub release with generated notes using `GITHUB_TOKEN` (no branch push). When a release is published and the repository variable `DOWNSTREAM_REPOS` is set, a `notify` job then calls `notify-downstream.yaml` with the `DISPATCH_PAT` secret and event type `baseline-release`. Manual dispatch takes `bump` (`auto`, `patch`, `minor`, `major`) and `dry-run` (default true) and only runs on `main`. See the Versioning section of the README for which commit types release.

## Not here

- The shinylive Pages deploy is a copied example in `examples/shinylive-pages.yaml`, because it already wraps `posit-dev/r-shinylive`'s reusable workflow.
- Project-specific workflows (ComptoxR db builds, schema-check, cassette recording, epa-sswqs data release) stay in their own repos. They may use the composite actions in `.github/actions/r-setup` and `.github/actions/pkg-metadata`, pinned by SHA.

### R package repositories

All R setup steps explicitly set `cran: https://p3m.dev/cran/latest` and retain
`use-public-rspm: true` for platform-aware binary selection. renv restore jobs
set `RENV_CONFIG_PAK_ENABLED=true`, including the optional renv branch of the
R setup composite and Quarto builds. Package dependency jobs already install
with pak via setup-r-dependencies. Existing renv lockfile repositories are
preserved. For local settings, merge `templates/config/.Rprofile`; for renv
projects, run `boosterpak::write_portable_setup()` (boosterpak 0.11.0 or newer,
installed from GitHub). CI skips automatic project profiles and can opt into the
explicit portable setup command below.

### Portable renv setup

`r-renv-tests` and `quarto-pages` accept `portable-setup` (boolean, default
`false`). After running `boosterpak::write_portable_setup()` in the project, enable it to
restore through boosterpak's environment-only tooling. The project must commit
`renv.lock` and `renv/activate.R`. Quarto uses locked R when this input and
`needs-r` are true. The R setup composite has the same opt-in alongside
`use-renv: true`; set `r-version: renv` for locked R.

The portable step exports its prepared library for following R processes.
Existing callers retain setup-renv by default. R setup steps keep P3M primary
and include Cloud CRAN as a binary fallback, without changing package version pins.
