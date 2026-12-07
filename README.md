# pipeline-reference

Published, redacted copies of the shared pipeline building blocks that Stafræn Heilsa repositories call from
`Stafraen-Heilsa/github-actions`. Use them to see exactly which checks a pull request has to pass.

- The copies are **illustrative**. The live versions in `Stafraen-Heilsa/github-actions` are authoritative and may be ahead.
- The handbooks remain authoritative for requirements: https://island.is/s/stafraen-heilsa/stefnur
- `<ci-bot-user>`, `<sonar-project-key>`, `<sonar-organization>` are placeholders. Action and tool versions shown are indicative.

## What your pull request must pass

### 1. Branch and PR name (`general/verify-pr-name`)

1. **PR title equals the branch name.** The branch name is lowercased and compared to the title, so the title must be
   the lowercase branch name, character for character.
2. **The branch starts with an allowed prefix.** Anything else fails.

| Prefix | Rule as implemented | File changes allowed |
| --- | --- | --- |
| `feature/`, `hotfix/`, `bug/` | Whole name matches `(feature\|hotfix\|bug)\/.+` and is **not** a whole match of `(feature\|hotfix\|bug)\/[0-9]{4}\.[0-9]{2}\.[0-9]{2}(\-[0-9a-z]{1,15})?` | `feature/`, `hotfix/` yes. `bug/`: see note |
| `qa/`, `release/`, `test/` | Whole name matches `(qa\|release\|test)\/[0-9]{4}\.[0-9]{2}\.[0-9]{2}(\-[0-9a-z]{1,15})?(\-hotfix[0-9]{1,4})?` | No |
| `qa/` (additional) | Must match `qa\/[0-9]{4}\.[0-9]{2}\.[0-9]{2}([A-Zaz0-9\-\_]*)(\-rc[0-9]{1,4})(\-hotfix[0-9]{1,4})?$` (ends in `-rcN`, optionally `-hotfixN`) | No |
| `release/` (additional) | Must **not** match `release\/[0-9]{4}\.[0-9]{2}\.[0-9]{2}([A-Zaz0-9\-\_]*)(\-rc[0-9]{1,4})$` (never ends in `-rcN`) | No |
| `dependabot/` | Accepted only when the PR author is `dependabot[bot]`; title is not checked | Yes |

3. **`qa/`, `release/` and `test/` pull requests must contain no file changes** (unless the repository sets
   `allow-files-in-deploy-branches: true`). All code changes go in a `feature/` branch.
4. **Note on `bug/`:** the name check accepts `bug/…`, but the file-change check only exempts `feature`, `hotfix`,
   `bugfix` and `dependabot`. A `bug/` PR that contains files therefore fails as implemented. Use `feature/` or `hotfix/`.
5. Editing a PR body or base branch (an `edited` event that does not change the title) fails the check if the workflow
   listens for `edited`. The published template does not.

| Valid | Invalid | Why invalid |
| --- | --- | --- |
| `feature/abc-123-add-cart-endpoint` | `Feature/ABC-123` as the PR title | Title must equal the lowercased branch name |
| `hotfix/fix-null-pointer` | `feature/` | No description after the prefix |
| `feature/2025.02.16-new-import-job` | `feature/2025.02.16` | Feature names must not be a bare CalVer |
| `qa/2025.02.16-rc1` | `qa/2025.02.16` | `qa/` must end in `-rcN` |
| `qa/2025.02.16-rc1-hotfix2` | `qa/2025.02.16-beta-rc1` | Only one `-suffix` of 1 to 15 chars `[0-9a-z]` is accepted |
| `release/2025.02.16`, `release/2025.02.16-hotfix1` | `release/2025.02.16-rc1` | `release/` must not end in `-rcN` |
| `test/2025.02.16-a` | `fix/login-bug`, `bugfix/login` | Prefix not in the allowed list |

#### Handbook vs. the live check

The handbook's branch table (the delivery handbook (Handbók um afhendingu hugbúnaðar), chapter 6.3; release rules in chapter 14) is:

| Type | Name format | Purpose | Environments |
| --- | --- | --- | --- |
| Feature | `feature/<description>` | New functionality or a change | Not released; used to receive and review code |
| Bug | `bug/<description>` | Bug fix | Not released; used to receive and review code |
| Hotfix | `hotfix/YYYY.MM.DD-DESCRIPTION` | Temporary fix of code running in production | Pre-Production, Production |
| Test | `test/YYYY.MM.DD` | Release to the development environment (empty PR) | Development |
| QA | `qa/YYYY.MM.DD-rcNN` | Test release, Pre-Production only | Pre-Production |
| Release | `release/YYYY.MM.DD` or `release/YYYY.MM.DD-hotfixN` | Production release | Pre-Production, Production |

The check above is not identical to the table:

1. **`bug/`:** a handbook branch type for bug fixes, and the check accepts the name, but a `bug/` PR that changes files
   fails the file-change check (note 4 under section 1: it exempts `bugfix`, not `bug`). Until the live check is fixed, open
   bug fixes as `feature/`. `test/YYYY.MM.DD` works as implemented.
2. **`hotfix/`:** the handbook requires a date and a description. The check accepts a hotfix without a date (`hotfix/fix-null-pointer`). It also **rejects** the handbook format when the description is a single word of 1 to 15 lowercase letters or digits (`hotfix/2025.02.16-loginfix` fails).
   - Use a date and a hyphenated description, e.g. `hotfix/2025.02.16-fix-login-timeout`. That satisfies both.
3. **`qa/`:** the check also accepts extra text before `-rcN` and a trailing `-hotfixN`. Use the plain handbook form, e.g. `qa/2025.02.16-rc1`.
4. **`feature/`:** the handbook requires a description or work-item reference, not only a date. The check also rejects a date plus one short word. Start with a work-item reference or description, e.g. `feature/abc-123-add-cart-endpoint`.
5. **Case:** the handbook requires the PR title to equal the branch name exactly. The check also requires both to be lowercase.
6. **`dependabot/`** is an exception that exists only in the check, for Dependabot's own PRs.

Other edition 6 rules that apply to pull requests:

- **Where the PR comes from:** you may develop in your own fork, but you deliver by pushing the branch to the buyer's
  repository and opening the pull request there. AI review, the review document and decisions need the branch in the
  buyer's repository; pull requests from a fork do not pass the decision gate. You have write access to branches, not to
  `main` (the delivery handbook (Handbók um afhendingu hugbúnaðar), chapters 6.2 and 12). Delete all forks and copies
  when the work ends (chapter 6.1).
- **PR title** = branch name, exactly, in lowercase (the delivery handbook, chapter 6.3).
- **Scope:** a PR contains only changes for the defined task, with no unrelated clean-ups (kafli 10.1.1).
- **`qa/` and `release/` PRs contain no file changes.** They are built from `main`, tagged and closed without merge (the delivery handbook (Handbók um afhendingu hugbúnaðar), chapters 14 and 14.5). The check enforces this.
- **Hotfixes are merged back into `main`** after release (the delivery handbook (Handbók um afhendingu hugbúnaðar), chapters 14.2 and 14.4).
- **Your own CI in the fork:** if you use GitHub Actions there, prefix your workflow files with `xternal-` and guard them so they do not run in the buyer's organization (Viðaukar 6.2.3 and 6.2.4).

### 2. Build and unit tests (`.NET/actions/build-and-test`, `publish-project`)

- `dotnet restore` succeeds against the organization feed `https://nuget.pkg.github.com/Stafraen-Heilsa/index.json`.
- The solution compiles (the test run builds in `Debug`) and `dotnet publish … -c Release` of the main project succeeds.
- `Directory.Build.props` exists in the root; `<Version>`, `<FileVersion>`, `<InformationalVersion>` are rewritten in it.
- The build job is skipped only when every changed file is under `.kube/` or `.github/`.
- All tests in the project given by `test-project-path` pass (`dotnet test` exit code 0). Results are published to the PR.
- If `test-project-path` is empty the tests are skipped with a warning.

### 3. Coverage

**Edition 6 requirement** (Þróunarhandbók 6. útg., kafli 13.2.1, 13.2.2 and 6.3; Viðaukar 15.6):

- Coverage of at least 80 % on new code.
- Total coverage of at least 65 %, and it must not decrease between releases.
- The buyer's SonarCloud quality gate enforces both thresholds. A PR that misses either one is rejected automatically, with no manual interpretation.

**Current implementation:**

- **Services (`build-and-test`):** coverage is collected with `dotnet-coverage` into `coverage.xml` and handed to
  SonarCloud. The action contains no numeric threshold of its own; the SonarCloud quality gate decides.
- **NuGet libraries (`build-and-test-package`):** a Cobertura report is published with `minimum_coverage: 80`,
  `only_changed_files: true`. The step is `continue-on-error: true` and does not set a fail-below option, so as
  implemented 80 % is a reported target, not a pipeline failure.
- **Gap:** SonarCloud is disabled in the templates (section 4), so **no pipeline step currently fails a PR on coverage**.
  Until it is enabled, the only automated check of the thresholds is the AI review, which reports a shortfall as a
  Critical finding that blocks approval (see `gervigreind`, `kóðaskil/dotnet`). Meet the edition 6 numbers regardless:
  they will be enforced by the pipeline when the quality gate is switched on.

### 4. SonarCloud quality gate

**Edition 6 requirement:** every PR must pass the buyer's SonarCloud quality gate, which stops the process when the
criteria are not met (the delivery handbook (Handbók um afhendingu hugbúnaðar), chapter 7.3; Þróunarhandbók 6. útg., kafli 24.1.2; Viðaukar 15.6). The gate uses clean-as-you-code
(new code is compared with the current state of the codebase) and treats code-analysis warnings as errors.
The buyer owns its settings; they may not be changed without formal approval (the delivery handbook, chapter 7.3).

**Current implementation:**

- **Disabled in the SH templates.** The action's own default is `sonar-disabled: 'false'`, but the workflows in
  the template repositories (and the reference repositories in this lausnabanki) pass `sonar-disabled: true`.
  The generic copies in `workflow-templates/` do not set it.
- When enabled, the scanner starts with `/d:sonar.qualitygate.wait=true`, so a failed quality gate fails the job.
- When enabled, a missing `sonar-token` or `sonar-project-key` fails the job immediately.
- Test projects and the `sonar-testdir` path (default `Tests/**`) are excluded from analysis and from coverage.

### 5. Package versioning (NuGet libraries, `build-and-test-package`)

- Version is generated at build time as `YYYY.MM.DD.HHMM`; you do not set it by hand.
- On any branch other than `main` a suffix `-<slugified-branch-name>` is added, which makes it a pre-release package.
- Written with `sed` into `Directory.Build.props` (or `version-file-path`): `<VersionPrefix>`, `<VersionSuffix>`,
  `<Version>`, `<FileVersion>`, `<InformationalVersion>`. The elements must already be present in the file.
- `nuget-push` uses `--skip-duplicate`: an existing version is skipped, not overwritten.
- **Exception to the handbook's CalVer.** Þróunarhandbók 6. útg., Viðauki 7 ("Útgáfunúmer og merking") sets `YYYY.0M.0D-breyta`
  for software released to environments (Git tags, Docker images). NuGet libraries are the documented exception: they
  use the four-part numeric `YYYY.MM.DD.HHMM`, because NuGet treats any `-suffix` as a pre-release, so a CalVer suffix
  such as `-rc1` would make every release a pre-release and break version ordering for consumers. NuGet drops leading
  zeros, so a build at 18:30 on 22 September 2026 is `2026.9.22.1830`.

### 6. Automated AI review

An automated AI review runs on pull requests. Its criteria are published in the lausnabanki repository `gervigreind`.

## Run the same checks locally

Run from the repository root (bash). Paths are the template defaults; adapt them to your solution.

```bash
# Feed (once) - needs a GitHub token with read:packages
dotnet nuget add source --username <your-github-user> --password <token> --store-password-in-clear-text \
  --name github "https://nuget.pkg.github.com/Stafraen-Heilsa/index.json"
dotnet restore ./

# Unit tests. NuGet libraries: run `dotnet build --configuration Debug --no-restore` first, then omit `--configuration Debug`
dotnet test Tests/UnitTests/UnitTests.csproj --configuration Debug --no-restore \
  --property:SolutionDir="$PWD/" --results-directory "$PWD/TestResults" --logger "trx;LogFilePrefix=testResults"

# Coverage
dotnet tool update dotnet-coverage --tool-path ~/.coverage
~/.coverage/dotnet-coverage collect -f xml -o "coverage.xml" \
  "dotnet test Tests/UnitTests/UnitTests.csproj --no-restore --property:SolutionDir=$PWD/"
~/.coverage/dotnet-coverage merge -f cobertura -o "coverage-cobertura.xml" coverage.xml   # libraries only
# Publish check (service)
dotnet publish Clients/MyService/MyService.csproj -c Release -o ./out /p:UseAppHost=false --no-restore \
  --property:SolutionDir="$PWD/"
```

The SonarCloud quality gate needs the project token and runs in the pipeline only.

## Included files

| File | Purpose |
| --- | --- |
| `general/verify-pr-name/action.yml`, `README.md` | Branch and PR naming rules; outputs `version`, `prefix`, `prid`, `sha` |
| `.NET/actions/build-and-test/action.yml`, `README.md` | Restore, unit tests, coverage and SonarCloud quality gate for services |
| `.NET/actions/build-and-test-package/action.yml`, `README.md` | The same for NuGet libraries, plus package versioning and coverage report |
| `.NET/actions/publish-project/action.yml`, `README.md` | `dotnet publish` of the main project |
| `.NET/actions/publish-tool/action.yml` | `dotnet pack` of a .NET tool project |
| `.NET/actions/nuget-push/action.yml`, `README.md` | Push `.nupkg` files to the organization feed |
| `workflow-templates/01-pr-submitted.yml` | Workflow that runs when a PR is opened or updated: name check, build, tests, quality gate |
| `workflow-templates/main-merged-run-qualitygates.yml` | Quality-gate run on `main` after a direct push |

## Not published

Release, deployment and approval steps are internal and not part of this folder. A comment marks each removed step.
