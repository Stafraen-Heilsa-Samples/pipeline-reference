# build-and-test-package

A composite GitHub Action that builds a .NET solution, optionally runs unit tests with coverage, optionally runs SonarCloud analysis, and (intended) exposes a path to built artifacts for packaging.

---

## What this action does

* Sets up the requested .NET SDK version via `actions/setup-dotnet`.
* Optionally configures a private GitHub Packages NuGet source when a repository token is provided.
* Restores dependencies (optionally for a specific solution directory).
* Generates a calendar-based semantic version and (optionally) a branch-based version suffix; writes these into your `Directory.Build.props` (or another specified file).
* Optionally runs unit tests (when a test project path is provided).
* Generates test coverage (`dotnet-coverage`) and publishes a Cobertura report.
* Optionally runs SonarCloud analysis (when not disabled) and waits on the quality gate.
* Publishes unit test results to the Checks tab.
* Declares an output `publish-path` (see note under **Output parameters**).

> **Important:** This composite does **not** perform a repository checkout. Add a `actions/checkout@v4` step in your workflow before invoking it.

---

## Required permissions

> Configure at the workflow or job level.

| Permission            | Required | Why                                                                                                   |
| --------------------- | -------: | ----------------------------------------------------------------------------------------------------- |
| `contents: read`      |        ✅ | Needed by typical `actions/checkout` used alongside this action and to read repo files.               |
| `checks: write`       |        ✅ | Required by `EnricoMi/publish-unit-test-result-action` to publish results to the Checks tab.          |
| `packages: read`      |        ✅ | Required **only if** you add a private GitHub Packages NuGet source (when `repository-token` is set). |
| `pull-requests: read` |        ✅ | Safe default for tools that annotate PRs (coverage/quality gate summaries).                           |

> If your SonarCloud configuration posts PR decorations, ensure your SonarCloud project is linked appropriately; GitHub permissions above are sufficient for this composite.

---

## Input parameters

| Name                        | Required |                 Default | Description                                                                                                 |
| --------------------------- | :------: | ----------------------: | ----------------------------------------------------------------------------------------------------------- |
| `test-project-path`         |     ❌    |                       — | Path to the unit-test project (relative to repo root). Leave empty to disable tests/coverage/publish steps. |
| `dotnet-version`            |     ❌    |                  `10.x` | .NET SDK version to install (`actions/setup-dotnet` semver).                                                |
| `repository-token`          |     ❌    |                       — | Token used to add the GitHub Packages NuGet source (PAT or `GITHUB_TOKEN` with `packages:read`).            |
| `repository-user`           |     ❌    |                `<ci-bot-user>` | Username for the NuGet source when `repository-token` is used.                                              |
| `version-file-path`         |     ❌    | `Directory.Build.props` | XML file (e.g., `*.csproj` or `Directory.Build.props`) to receive version fields.                           |
| `sonar-token`               |     ❌    |                       — | SonarCloud token. **Required when** `sonar-disabled` is `'false'`.                                          |
| `sonar-project-key`         |     ❌    |                       — | SonarCloud project key. **Required when** `sonar-disabled` is `'false'`.                                    |
| `sonar-exclusions`          |     ❌    |              `Tests/**` | Paths fully excluded from Sonar analysis.                                                                   |
| `sonar-testdir`             |     ❌    |              `Tests/**` | Top-level test directory pattern (used for coverage/test exclusions).                                       |
| `sonar-additional-settings` |     ❌    |                       — | Extra `/d:` arguments passed to Sonar scanner.                                                              |
| `sonar-disabled`            |     ❌    |                 `false` | Set to `'true'` to turn SonarCloud off entirely.                                                            |

> Undeclared-but-referenced inputs: `project-solution-dir`, `debug`. They are checked/used in conditions or commands but are **not** declared as inputs. When absent, they evaluate as empty and effectively disable the related behavior (see **Parameter effects**).

---

## Output parameters

| Name           | Description                                                                                                                                                                                                                                                                   |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `publish-path` | Intended to expose the path to published artifacts for packaging. **Note:** the current implementation does not set `publish_path` on the `publish` step, so this output will be empty. Consumers should not rely on it until the composite sets `GITHUB_OUTPUT` accordingly. |

---

## Parameter effects on execution

* **`test-project-path`**

    * Empty → Skips test build, coverage generation, coverage publishing, and results publishing; a warning is emitted: “No unit-tests are specified for this package”.
    * Non-empty → Runs `dotnet build` (Debug), `dotnet test`, collects coverage, publishes results.

* **`dotnet-version`**

    * Drives the `actions/setup-dotnet` step. Ensure the version exists on the runner.

* **`repository-token` / `repository-user`**

    * When `repository-token` is non-empty, the action configures a GitHub Packages NuGet source named `github`. Without a token, this step is skipped.

* **Versioning (`version-file-path`)**

    * The action computes a time-based version `YYYY.MM.DD.HHMM` and a branch-based suffix (empty on `main`, else `-<slugified-branch>`), and writes:

        * `<InformationalVersion>`, `<VersionPrefix>`, `<VersionSuffix>`, `<Version>`, `<FileVersion>`, and lowercase `<version>` in the specified XML file.

* **SonarCloud (`sonar-disabled`, `sonar-token`, `sonar-project-key`, `sonar-*`)**

    * If `sonar-disabled` is `'false'`:

        * Validates that `sonar-token` and `sonar-project-key` are provided; otherwise the job fails early.
        * Installs and runs `dotnet-sonarscanner`, starts analysis before build/tests, and ends it after coverage has been produced.
    * If `sonar-disabled` is `'true'`:

        * Sonar steps are skipped. A warning message step is **attempted** (see “Known quirk” under **Failure conditions**).

* **Undeclared inputs (`project-solution-dir`, `debug`)**

    * `project-solution-dir` (used in `dotnet restore`) is not declared; when empty, `dotnet restore` runs at repo root.
    * `debug` (used to print directory listings) is not declared; conditions evaluate to false and those diagnostic steps are skipped.

---

## Failure conditions

* **Sonar validation failure**
  When `sonar-disabled` is `'false'` and either `sonar-token` or `sonar-project-key` is missing, the action emits an error and exits.

* **Sonar scanner/tooling missing**
  If the dotnet global tools cannot be installed (e.g., network issues) the Sonar begin/end steps will fail.

* **Coverage/report steps**
  If `test-project-path` is set but tests fail or no results are produced, coverage conversion and/or publishing may fail.

* **Version file update**
  If `version-file-path` does not exist or is not valid XML containing the targeted elements, the `sed` replacements will fail and the job may error.

* **NuGet source configuration**
  If `repository-token` is set but invalid, `dotnet nuget add source` will fail and subsequent restores from that source will fail.

* **Known quirk: “Sonar disabled” warning condition**
  The step `WARNING MESSAGE, SONAR DISABLED` uses `if: inputs.sonar-disabled`. In GitHub Actions, any non-empty string is truthy; therefore this step will run even when `sonar-disabled` is `'false'`. All other Sonar conditionals correctly compare strings (e.g., `!= 'true'`). Expect a benign warning unless you adjust the condition to `if: inputs.sonar-disabled == 'true'`.

* **Declared output not set**
  The composite declares `outputs.publish-path` but the step with `id: publish` does not set `publish_path` via `$GITHUB_OUTPUT`. As a result, `steps.publish.outputs.publish_path` is empty.

* **Cache path portability**
  The cache paths use Windows-style separators (e.g., `~\sonar\cache`, `.\.sonar\scanner`) while the rest of the job uses Bash/Unix paths (e.g., `~/.sonar/scanner`). On Linux runners this may lead to ineffective caches.

---

## Example: integrate into a workflow

```yaml
name: Build & Test (Package)

on:
  pull_request:
  push:
    branches: [ main ]

permissions:
  contents: read
  checks: write
  packages: read
  pull-requests: read

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # Use the composite action
      - name: Build and Test Package
        id: build_test
        uses: ./.github/actions/build-and-test-package   # <-- path to your composite action
        with:
          dotnet-version: 10.x
          # Leave empty to skip tests:
          # test-project-path: ''
          test-project-path: src/YourProject.Tests/YourProject.Tests.csproj
          # Configure private NuGet source if needed:
          repository-token: ${{ secrets.GITHUB_TOKEN }}
          repository-user: <ci-bot-user>
          # SonarCloud (enable by leaving sonar-disabled as 'false')
          sonar-disabled: 'false'
          sonar-token: ${{ secrets.SONAR_TOKEN }}
          sonar-project-key: your-org_your-project
          sonar-exclusions: "Tests/**"
          sonar-testdir: "Tests/**"
          # sonar-additional-settings: "/d:sonar.sensor.cache.project.enable=true"

      # (Optional) consume the declared output — note: currently empty in the composite
      - name: Use publish-path output (if set in the future)
        if: ${{ steps.build_test.outputs.publish-path != '' }}
        run: |
          echo "Artifacts published to: ${{ steps.build_test.outputs.publish-path }}"
          ls -al "${{ steps.build_test.outputs.publish-path }}"
```

> If you want `publish-path` to be usable, ensure the composite sets the output in the `publish` step, e.g.:
>
> ```bash
> echo "publish_path=<your path>" >> "$GITHUB_OUTPUT"
> ```
