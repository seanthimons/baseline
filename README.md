# baseline

Public source of truth for CI across seanthimons repositories.

baseline provides two things:

- **Reusable workflows** (`on: workflow_call`) in `.github/workflows/`. Each repo keeps a thin caller stub (about 10 to 20 lines) that owns triggers, path filters, cron stagger, and concurrency. The callee owns the jobs, timeouts, action pins, and setup steps.
- **Copied templates** in `templates/` for things GitHub cannot inherit: caller stubs, `dependabot.yml`, `.gitleaks.toml`, `air.toml`, `codecov.yml`, and `.gitattributes`.

The reasons for this layout and the findings behind it are in [`docs/audit-2026-09-24.md`](docs/audit-2026-09-24.md). The rollout order is in [`docs/migration.md`](docs/migration.md).

This repo must stay public. Public caller repos cannot call reusable workflows from a private repo.

## Scope and boundary with boosterpak

baseline and [boosterpak](https://github.com/seanthimons/boosterpak) are separate on purpose. The boundary is where the code runs, not the topic.

- **baseline's consumer is a repository**: a GitHub runner, or static files copied into a repo. baseline owns policy and wiring: workflows, action pins, and static config templates.
- **boosterpak's consumer is an R session inside a project.** boosterpak owns mechanism: anything that needs R logic, and R unit tests, to be correct. Its purpose is to smooth the rough edges of working in R: binaries versus compiling, OS and R version differences, portable restores. Packs are one feature of that.

Two rules keep the line sharp:

- **The laptop test.** If an R fix in baseline would also be needed on a laptop, it belongs in boosterpak. A CI runner is just another new machine.
- **Values, not branches.** baseline may copy a value from boosterpak (for example the P3M URL) but never a branch of logic (for example "if Linux, rewrite to manylinux").

boosterpak generates the portable setup files, the way renv generates `renv/activate.R`; baseline does not author them. Run `boosterpak::write_portable_setup()` (boosterpak 0.11.0 or newer, installed from GitHub) in a renv project. It writes a root `setup.R` that pins the boosterpak commit that generated it, and a managed block in `.Rprofile` (`# BEGIN boosterpak portable startup` to `# END boosterpak portable startup`) that replaces renv's `source("renv/activate.R")` line. See [R repositories and cross-platform installs](#r-repositories-and-cross-platform-installs).

### The contract

This is everything baseline's CI needs from boosterpak, and everything baseline may know about it:

1. `setup.R` is committed at the project root, and running it restores the locked library on Windows, macOS and Linux.
2. After `source("setup.R")` in a vanilla session, `renv::paths$library(project = getwd())` works.
3. Opening the project before setup installs nothing.
4. baseline reads nothing else from boosterpak: no marker files, no internals, and no knowledge of packs or `boosters.toml`.

The `portable-setup: true` input of `r-renv-tests.yaml`, `quarto-pages.yaml` and the `r-setup` composite relies on points 1 and 2 only: it runs `source("setup.R")` and reads `renv::paths$library()`. Point 3 is a guarantee for people opening a clone; the CI setup step runs with `--vanilla`, so the project profile is never read before setup. Point 4 limits what baseline's workflows and templates may do.

### Adoption order for a new project

A new project adopts in three steps. This is a recommendation, not a dependency.

1. **baseline hygiene first, before the first commit.** `.gitignore`, `.gitattributes`, `.gitleaks.toml`, `.pre-commit-config.yaml` (then run `pre-commit install`, so the gitleaks hook checks every commit before it enters history), `dependabot.yml`, and the callers every repo takes: commit-lint, gitleaks and lint-workflows. These are worth most before any history exists. For example, [boosterpak's own adoption PR](https://github.com/seanthimons/boosterpak/pull/41) had to renormalize line endings in two files because `.gitattributes` arrived late.
2. **boosterpak second.** It sets up the R environment: packs, restores and portable lockfiles. For a portable renv project it also generates the portable setup files, `setup.R` and the startup block in `.Rprofile`, with `boosterpak::write_portable_setup()` (boosterpak 0.11.0 or newer, installed from GitHub).
3. **baseline's R callers last.** Which ones apply depends on the project type that step 2 established (see [Which workflows apply to which project](#which-workflows-apply-to-which-project)), and `portable-setup: true` needs the `setup.R` from step 2.

Neither tool needs the other installed: boosterpak works in a project with no repo, and baseline works in a repo with no R. Only `portable-setup: true` depends on step 2's `setup.R`. What makes either order safe is that every file, or managed block within a file, has one owner:

- baseline owns the hygiene files and `.github/`.
- boosterpak owns its own project files and its managed block in `.Rprofile`. `setup.R` is boosterpak's too: it generates the file.
- `.Rprofile` otherwise belongs to the project: baseline's template is merged by hand and never replaces the file. `air.toml` is kept by whichever tool wrote it first, and neither tool overwrites an existing one automatically.

Neither tool overwrites a file or block the other owns.

## Layout

```
.github/
  workflows/          reusable workflows (workflow_call), plus the self-*.yaml workflows that run on this repo
  workflows/README.md one paragraph per reusable workflow: inputs, secrets, permissions
  actions/r-setup/    composite: pandoc, R, optional Quarto/Air, deps or renv, profile isolation
  actions/pkg-metadata/ composite: package, version, short SHA from DESCRIPTION
  dependabot.yml      bumps this repo's own action pins
templates/
  workflows/          caller stubs to copy into <repo>/.github/workflows/
  config/             dependabot.yml, .gitleaks.toml, .pre-commit-config.yaml, air.toml, codecov.yml, .gitattributes, .gitignore, .gitignore.python
examples/             standalone workflows to copy and edit (shinylive Pages deploy)
docs/                 audit report, raw audit data, migration plan
```

The composite actions are for project-specific workflows in caller repos (for example ComptoxR's db builds). The reusable workflows in this repo inline their own setup steps and do not depend on the composites.

## How to adopt

1. Pick the workflows for your project type from the table below.
2. Copy each caller stub from `templates/workflows/` on `main` into `<repo>/.github/workflows/`. Keep the `.yaml` extension. Do not copy from inside a release tag: a release is tagged before its stubs are repinned, so the stubs in the `v2.0.0` tag still pin `v1.5.0`. Check the pin comment of what you copied.
3. Pin the `uses:` ref to a full commit SHA of a baseline release tag, with the tag as a trailing comment:
   ```yaml
   uses: seanthimons/baseline/.github/workflows/r-cmd-check.yaml@<40-char-sha> # v2.3.0
   ```
   Get the SHA with `git ls-remote https://github.com/seanthimons/baseline refs/tags/v2.3.0`.
4. Edit the caller's triggers, branch filters, and inputs. Pass secrets explicitly by name. Do not use `secrets: inherit`.
5. Grant permissions on the calling job only. A callee cannot escalate beyond what the caller grants. Keep the caller's top-level `permissions: contents: read`.
6. Copy the config files you need from `templates/config/` (`.gitignore` there is the root-local pattern: ignores every root dot-file, dot-directory and `*.md` without naming agent files, with the usual tracked ones such as `.github/`, `README.md` and `NEWS.md` already opted in; opt anything else in with `!/<name>`; it also ignores common secret files at any depth, such as `.env.*` (except `.env.example`), `credentials.json`, `mcp.json`, `*.pem` and `id_rsa*`, so a nested copy is caught too; it also carries the GitHub R defaults, and Python repos append `.gitignore.python`) to the repo root (`dependabot.yml` and `pull_request_template.md` go in `.github/`).
7. Delete the repo's old local copy of each workflow you replaced.
8. Update branch protection. Required status check names change to `caller-job / callee-job (matrix)`, for example `R CMD check / ubuntu-latest (release)`. Change them in the same PR, or PRs block on a check that never reports. `docs-check.yaml` only blocks merge once `Docs Check / Docs confirmation` is a required check.

## Optional: staging branch

Use a long-lived `staging` branch to batch feature PRs, so the expensive checks run once per batch instead of once per PR.

- Feature PRs target `staging`. A single `staging` -> `main` PR ships the batch.
- `r-cmd-check.yaml` and `r-renv-tests.yaml` callers filter `pull_request` to `branches: [main]`, so they run on the `staging` -> `main` PR and not on feature PRs. `test-coverage.yaml` already does this. `pkgdown.yaml` and `quarto-pages.yaml` still build on every PR; add the same filter to their callers if that is too slow.
- `commit-lint` and `gitleaks` stay unfiltered, so they cover every PR into `staging`. `lint-workflows` has no branch filter either (it only runs when a PR touches `.github/`). Add `staging` to the gitleaks caller's `push.branches` (the template lists it).
- Branch protection: on `main`, require the expensive checks plus `Commit Lint / Conventional Commits` and `Gitleaks / Detect secrets`. On `staging`, require only `Commit Lint / Conventional Commits` and `Gitleaks / Detect secrets`; never require R CMD check or the renv tests there, because they never report on PRs into `staging`. Linting feature PR titles on the way in matters: a bad subject that lands in `staging` blocks the batch PR.
- Squash feature PRs into `staging`, but merge `staging` into `main` with a merge commit, not a squash. Release tooling reads the Conventional Commit subjects since the last tag, and a squash collapses them into one. Set the merge commit message to the pull request title so it is itself a Conventional Commit, and leave "Require linear history" off on `main`.
- Release and dependency-bump PRs that target `main` directly put `staging` behind `main`. Merge `main` back into `staging` afterwards.
- Head branch names `staging`, `main`, `master`, and `develop` pass `commit-lint` as is. That needs baseline v2.2.0 or newer; a caller pinned to an older release fails the branch-name check on the `staging` -> `main` PR.

## Versioning

- Releases are tagged `vX.Y.Z`. Patch and minor releases never break callers.
- Removing or renaming an input, changing a default in a breaking way, adding a required secret, or requiring a permission that existing callers do not already grant requires a new major tag (for example `v2.0.0`).
- Callers pin a full SHA with a `# vX.Y.Z` comment, never a branch or bare tag.
- `self-release.yaml` tags and publishes a release on each merge to `main` that ships a change, after Self lint and the workflow regression checks pass, then sends `repository_dispatch` `baseline-release` to the repos in `DOWNSTREAM_REPOS` (see "Release propagation"). It reads the Conventional Commit subjects since the last tag: `feat` is a minor release; `fix`, `perf`, `refactor`, `build`, and `ci` commits that change a callee or composite action are patches. `docs`, `chore`, `test`, `style`, other `ci` commits (templates, Dependabot config, `self-*` workflows), and subjects that are not Conventional Commits do not release. Direct pushes to `main` by an admin release the same way.
- A breaking change (`!` in the subject or a `BREAKING CHANGE:` footer) does not release on its own, and neither do later merges until it ships. Run the **Release** workflow from `main` with `bump: major` and `dry-run` off. The same dispatch forces any other bump.
- Make `Commit Lint / Conventional Commits` a required check on `main`, because releases trust the PR title that squash-merge writes to `main`.
- Release callers pin by SHA, so the `# vX.Y.Z` comments in `templates/workflows/` are updated by hand in a `ci:` PR after a release. Until that PR merges, `main` and the release tag still pin the previous release, and the stubs inside a tag always do.
- `templates/config/dependabot.yml` covers the `github-actions` ecosystem, which includes `uses: seanthimons/baseline/...@<sha>` refs. By default Dependabot opens grouped `ci:` PRs that bump both third-party pins and baseline pins, but only on its weekly schedule. Repos that adopt `track-release-pr.yaml` get a baseline bump PR as soon as a release is published, and uncomment the `ignore` entry in their Dependabot config so the two do not duplicate; third-party actions stay with Dependabot.
- Every third-party action in this repo is pinned by full SHA with a version comment. This repo's own `.github/dependabot.yml` keeps those pins current.

## Which workflows apply to which project

| Workflow | R package | R app with renv | Quarto site | Shinylive app | Node / Rust |
|---|---|---|---|---|---|
| `commit-lint.yaml` | yes | yes | yes | yes | yes |
| `gitleaks.yaml` | yes | yes | yes | yes | yes |
| `lint-workflows.yaml` | yes | yes | yes | yes | yes |
| `add-to-project.yaml` (baseline v2.3.0 or newer) | optional | optional | optional | optional | optional |
| `dependabot-automerge.yaml` (baseline v2.4.0 or newer) | optional | optional | optional | optional | optional |
| `r-format-lint.yaml` (baseline v2.5.0 or newer) | yes | yes | if it has R code | | |
| `r-cmd-check.yaml` | yes | | | | |
| `test-coverage.yaml` | optional | | | | |
| `build-package.yaml` | yes | | | | |
| `pkgdown.yaml` | if it has `_pkgdown.yml` | | | | |
| `release-r-package.yaml` | if it uses autonewsmd | | | | |
| `rolling-prerelease.yaml` | optional | | | | |
| `notify-downstream.yaml` | optional: repos other repos depend on | | | | |
| `track-release-pr.yaml` | optional: repos that pin another repo's releases | optional | optional | | |
| `docs-check.yaml` | optional | | | | |
| `r-renv-tests.yaml` | | yes | | | |
| `quarto-pages.yaml` | | | yes | | |
| `examples/shinylive-pages.yaml` | | | | copy and edit | |

Node and Rust builds stay project-specific. baseline ships no Node or Rust workflows or composites; those repos take only the hygiene callers, plus `add-to-project` if they want it.

Config files:

| File | Applies to |
|---|---|
| `.github/dependabot.yml` | every repo (add `npm` and `cargo` entries locally where needed). Keep the template's `cooldown` block on every update entry: an older config without it fails `lint-workflows` (zizmor `dependabot-cooldown`, medium) on every PR that touches `.github/`, including Dependabot's own. |
| `.gitattributes` | every repo |
| `.gitleaks.toml` | every repo; each repo keeps its own allowlist entries |
| `.pre-commit-config.yaml` | every repo: a gitleaks hook that scans staged changes before each commit, plus air and jarl hooks that only touch R, Rmd and qmd files (R repos add the new version in their format cleanup PR; see [Formatting and linting](#formatting-and-linting)). It is inactive until `pre-commit install` runs in each clone. Refresh the pin with `pre-commit autoupdate --freeze`. `git commit --no-verify` skips it, so the gitleaks workflow stays the backstop. |
| `air.toml` | R repos. baseline's template is canonical, and `boosterpak::init()` writes an identical default (plus an ownership marker line) when its setting asks for one and no `air.toml` exists, so the two must stay the same: a PR that changes this template says that boosterpak's default needs the same change. Neither tool overwrites an existing file automatically. |
| `.Rprofile` | R repos: merge P3M and renv/pak defaults into the existing profile |
| `codecov.yml` | repos that enable Codecov in `test-coverage.yaml` |

## Formatting and linting

`r-format-lint.yaml` runs `air format --check .` and `jarl check` in one job of about 20 seconds. It has no path filter and no `pull_request` branch filter, so it can be a required check; unlike the expensive R checks, it also runs on feature PRs into `staging`, on purpose. The tool versions are inputs whose defaults match the air and jarl hooks in `templates/config/.pre-commit-config.yaml`; a version bump ships in its own release, because it can fail every repo's check at once.

Pin-bump PRs only update callers a repo already has, so each R repo adopts this once, in one PR:

1. Copy `templates/config/air.toml` if the repo has none. Then run `air format .`, then `jarl check . --fix --allow-dirty`, then `air format .` again. jarl refuses to fix a dirty tree without `--allow-dirty`, and its fixes can leave lines that air reformats. Fix the remaining jarl findings by hand, or list rules that are not clean yet under `[lint] ignore = [...]` in `jarl.toml` and remove them as they are fixed.
   - Read every jarl fix. The `coalesce` fix rewrites the body of a local `` `%||%` <- function(x, y) if (is.null(x)) y else x `` helper to `x %||% y`, so the helper calls itself forever. Delete such helpers when the package requires R >= 4.4, which is when base R added `%||%`. Otherwise list the file under `[lint] exclude` in `jarl.toml`.
   - Exclude files that must not be reformatted: data written by `dput()`, templates copied verbatim into other packages (a template may target an older R than the repo itself), and generated code. List them under `[format] exclude` in `air.toml` and `[lint] exclude` in `jarl.toml`. Directory patterns such as `"inst/templates/"` work.
   - Do not adopt in a repo whose R code specmill generates until specmill emits air-clean output (seanthimons/specmill#393). specmill records a hash of each generated file's exact text, so a file air reformats is treated as hand-edited and is never regenerated.
2. Copy the caller from `templates/workflows/r-format-lint.yaml` and the new `templates/config/.pre-commit-config.yaml` (then `pre-commit install` in each clone). Add the hooks in this PR, never before: a hook added before the cleanup reformats the whole of every file a commit touches.
   - In an R package, add `^air\.toml$`, `^jarl\.toml$`, `^\.pre-commit-config\.yaml$` and `^\.git-blame-ignore-revs$` to `.Rbuildignore` where missing, or `R CMD check` notes the new top-level files.
   - Run `git status --ignored` before committing. A `.gitignore` that ignores dotfiles (`/.*` or `/.*/`) silently drops `.pre-commit-config.yaml`, `.git-blame-ignore-revs` or `.github/`. Add `!` rules for them instead of relying on `git add -f`.
3. List the cleanup commit's SHA in `.git-blame-ignore-revs` (a second commit in the same PR), so `git blame` and GitHub's blame view skip it. Merge the PR with a merge commit: squash and rebase merges both rewrite the SHA.
   - If a release workflow runs on push to `main`, edit the merge commit message to include `[skip ci]`. Otherwise the formatting merge cuts a patch release. `[skip ci]` skips every push-triggered workflow on that commit, including R CMD check, so the PR's checks are the last run before the next push.
4. Require `R format and lint / air + jarl` in the branch ruleset.

After this, agents' edits stay small: the pre-commit hook formats what they stage, and the check catches commits that skipped it. `r-renv-tests.yaml`'s `air-format-check` input does the same air check and stays for existing callers; a repo with this caller can turn it off.

## Required secrets

| Secret | Used by | Required | Scope |
|---|---|---|---|
| `RELEASE_PAT` | `release-r-package.yaml` | yes | Fine-grained PAT limited to the one repository, with Repository permissions > Contents: Read and write. For `prepare-pr`, also grant Pull requests read/write. PR releases need no main bypass; only the legacy `direct` mode requires an owner allowed to push to protected main. Checkout uses a read-only token; the PAT is scoped to push and PR-creation steps. |
| `DISPATCH_PAT` | `notify-downstream.yaml` | when notifying | Fine-grained PAT with Repository permissions > Contents: Read and write on only the downstream repositories it notifies (the dispatches API requires it). Store it on the upstream repo, ideally as an environment secret restricted to `main`. |
| `BUMP_PAT` | `track-release-pr.yaml` | when tracking | Fine-grained PAT on the one downstream repository: Contents and Pull requests read/write, plus Workflows read/write for `workflow-sha` (it edits files under `.github/`). Add read access to the upstream if it is private. Map an existing secret in the caller if you prefer. |
| `GITLEAKS_LICENSE` | `gitleaks.yaml` | no | Only needed if the repo moves to an organization account. Personal-account repos do not need it. |
| `ADD_TO_PROJECT_PAT` | `add-to-project.yaml` | when adding to a project | Classic PAT with the `project` scope, plus `repo` when the calling repository is private. A fine-grained PAT cannot write to a user-level project. |

No other workflow takes secrets. Repository variable `DOWNSTREAM_REPOS` (whitespace-separated `owner/repo`) lists the repos baseline's own release notifies. API keys such as `CTX_API_KEY` stay in project-specific live-API workflows and must never be passed to baseline callees.

## Releases through a PR

Copy `templates/workflows/release-r-package-pr.yaml` and pin it to a baseline
release supporting `release-mode`. Run `prepare-pr` with `dry-run: false` from
main to open a checked version-and-NEWS PR. Review and merge it normally, then
run `publish` from main with `dry-run: false`. Publishing checks the merged
source without bumping again and creates only the version tag. Neither step
pushes main, so the PR-only branch rule needs no bypass. Dry-run defaults to
true in this template. The legacy caller and direct mode remain supported.

## Release propagation

When a repo publishes a release, repos that depend on it get a PR immediately instead of waiting for a poll or Dependabot.

1. The upstream's release workflow ends with a `notify` job calling `notify-downstream.yaml`, which sends a `repository_dispatch` event (for example `comptoxr-release`) to each listed repo. Copy `templates/workflows/release-r-package-pr-notify.yaml`, or add the same job to an existing release workflow, after the release is published. Set the repository variable `DOWNSTREAM_REPOS` and the secret `DISPATCH_PAT`.
2. Each downstream repo has a `track-release-pr.yaml` caller (template in `templates/workflows/`) listening for that event. It reads the upstream's latest release, rewrites the pin, and opens one PR on a fixed branch `chore/bump-<repo>` (lowercased repo name). A newer release updates that PR in place. It never moves a pin to a lower version. `pin-type: description-remote` rewrites `Remotes: owner/repo@tag` in `DESCRIPTION`; `pin-type: workflow-sha` rewrites `uses: owner/repo/...@<sha>` pins under `.github/` and sets the `# vX.Y.Z` comment. Set the secret `BUMP_PAT`.

Set `auto-merge: true` in the receiver caller to merge non-major bumps without a click once the required checks pass; see `track-release-pr.yaml` in `.github/workflows/README.md` for the preconditions.

The event carries no data the receiver trusts: the tag always comes from the upstream's API, so a stray or late dispatch only triggers a re-check. Keep a weekly schedule in the receiver caller as a backstop for a missed event. Repository names containing a word such as `ai` fail the commit-lint branch rule because the branch includes the name.

## GitHub Pages setting

`pkgdown.yaml` and `quarto-pages.yaml` deploy with the Pages artifact actions (`upload-pages-artifact` plus `deploy-pages`), not a `gh-pages` branch push. Before the first deploy, set each repo's **Settings > Pages > Build and deployment > Source** to **GitHub Actions**. The caller job needs `pages: write` and `id-token: write`. After a successful deploy, delete the old `gh-pages` branch.

Deploy jobs are skipped on `pull_request` events. The build still runs as a PR check.

## Rules every callee follows

- Top-level `permissions: contents: read`. Write scopes are granted per job only.
- `timeout-minutes` on every job.
- No concurrency in callees (callers own it), except release (group `release`, no cancel) and Pages deploys (group `pages`, no cancel).
- No `${{ inputs.* }}` or `${{ github.event.* }}` in `run:` scripts. Values pass through `env:`.
- R package and test jobs disable renv autoloading and set `R_PROFILE_USER=/dev/null` by default. Only `setup-r-dependencies` selects `~/.Rprofile` so pak sees setup-r's binary repositories and skips the project's `.Rprofile`.
- `lint-workflows.yaml` (actionlint and zizmor) enforces these rules. `self-lint.yaml` runs it on this repo.

## R repositories and cross-platform installs

R workflows and the R setup composite explicitly use `https://p3m.dev/cran/latest`
as CRAN and keep `use-public-rspm: true` so setup-r can choose platform binaries.
Cloud CRAN is an additional binary fallback when P3M does not provide a package.
renv restores enable pak with `RENV_CONFIG_PAK_ENABLED=true`; package dependency
workflows already use pak through setup-r-dependencies.

For local development, merge `templates/config/.Rprofile` into the repo's existing
`.Rprofile`, preserving other project startup code. The template sets CRAN while
preserving other named repositories and enables pak. For renv projects, run
`boosterpak::write_portable_setup()` (boosterpak 0.11.0 or newer, installed from GitHub) to generate
`setup.R` and the managed startup block that replaces the
`source("renv/activate.R")` line. Keep `renv/activate.R` for the explicit setup
command.
Use the portable P3M URL in shared configuration, rather than copying a Linux
distribution-specific binary URL or a machine's library/cache paths. Existing
lockfile repositories and pinned versions still apply during renv restore. The CI
repository defaults do not rewrite lockfiles. See the
[renv configuration reference](https://rstudio.github.io/renv/reference/config.html)
for pak configuration and option precedence.

Downstream repos receive CI changes by bumping their baseline workflow/composite
SHA pins after merge. Local defaults require merging the copied template too;
CI deliberately skips project `.Rprofile` files. No downstream files are changed
by updating baseline alone.

For a renv project that needs portable setup without capability packs, run
`boosterpak::write_portable_setup()` (boosterpak 0.11.0 or newer, installed from
GitHub). Run `Rscript --vanilla setup.R` on each new machine (Windows, macOS, or
Linux). boosterpak owns the file's behavior; baseline relies only on the
contract above.
To refresh a project's generated files, run `boosterpak::upgrade_project()`
(boosterpak 0.13.0 or newer, installed from GitHub). In a project without packs,
it moves the pin in `setup.R` to the installed boosterpak commit and repairs the
managed `.Rprofile` block. It never moves the pin to an older boosterpak than the
one that generated the file.
Keep `renv/activate.R` and `renv.lock` committed.

After deliberate dependency changes, use `boosterpak::snapshot_project()` to
save a portable lockfile. A plain `renv::snapshot()` bypasses cleanup.

For reusable `r-renv-tests` and `quarto-pages` jobs, opt into this same restore
path with `portable-setup: true` after running `boosterpak::write_portable_setup()` and pinning a
baseline version that supports the input. The R setup composite supports the
same input with `use-renv: true`; set `r-version: renv` there for locked R.
Following CI steps receive the prepared library automatically. Existing callers
keep `setup-renv` unless they opt in.
