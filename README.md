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

### 2. Build and unit tests (`.NET/actions/build-and-test`, `publish-project`)

- `dotnet restore` succeeds against the organization feed `https://nuget.pkg.github.com/Stafraen-Heilsa/index.json`.
- The solution compiles (the test run builds in `Debug`) and `dotnet publish … -c Release` of the main project succeeds.
- `Directory.Build.props` exists in the root; `<Version>`, `<FileVersion>`, `<InformationalVersion>` are rewritten in it.
- The build job is skipped only when every changed file is under `.kube/` or `.github/`.
- All tests in the project given by `test-project-path` pass (`dotnet test` exit code 0). Results are published to the PR.
- If `test-project-path` is empty the tests are skipped with a warning.

### 3. Coverage

- **Services (`build-and-test`):** coverage is collected with `dotnet-coverage` into `coverage.xml` and handed to
  SonarCloud. The action contains no numeric threshold of its own; the SonarCloud quality gate decides.
- **NuGet libraries (`build-and-test-package`):** a Cobertura report is published with `minimum_coverage: 80`,
  `only_changed_files: true`. The step is `continue-on-error: true` and does not set a fail-below option, so as
  implemented 80 % is a reported target, not a pipeline failure.
- With SonarCloud disabled in the templates, the coverage requirement (at least 80 % on changed code and 65 % overall)
  is enforced by the automated AI review: missing it is a Critical finding. See `gervigreind`.

### 4. SonarCloud quality gate

- **Currently disabled in the SH templates.** The action's own default is `sonar-disabled: 'false'`, but the workflows in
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
