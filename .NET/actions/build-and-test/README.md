# build-and-test

Runs a .NET build/test pipeline with optional SonarCloud quality analysis, optional local/organization NuGet sources, and unit-test result publishing. Designed for repositories in the **Stafræn Heilsa** organization.

## What this action does

* Sets up the requested .NET SDK using `actions/setup-dotnet`.
* Optionally adds the organization NuGet feed (`nuget.pkg.github.com/Stafraen-Heilsa`) when a repository token is provided.
* Optionally adds one or more local NuGet package sources.
* Restores dependencies (solution or folder specified by `project-solution-dir`).
* Optionally runs unit tests (when `test-project-path` is provided), captures TRX results, and publishes them via `EnricoMi/publish-unit-test-result-action`.
* Optionally measures code coverage (`dotnet-coverage`) and performs SonarCloud analysis and Quality Gate check (when `sonar-disabled` is `false` and tokens/keys are provided).
* Emits debug directory listings when `debug` is `true`.

## Required permissions

These are the minimal permissions generally needed by the steps used in this action. Adjust as your repository policies require.

```yaml
permissions:
  contents: read              # checkout / restore
  checks: write               # to publish test results annotations/summaries
  pull-requests: write        # to comment on PRs with test results (if applicable)
```

* If you do **not** use the unit-test publishing step on PRs, you may drop `pull-requests: write`.
* SonarCloud authentication is done with the provided `sonar-token` and does not require extra GitHub token scopes from the job.

## Input parameters

| Name                        | Description                                                          | Required | Default    |
| --------------------------- | -------------------------------------------------------------------- | -------: | ---------- |
| `debug`                     | Enable verbose directory listings.                                   |        ❌ | `false`    |
| `test-project-path`         | Path to the unit-test project. Leave empty to **disable** tests.     |        ❌ |            |
| `dotnet-version`            | .NET SDK version passed to `actions/setup-dotnet`.                   |        ❌ | `10.x`     |
| `local-package-sources`     | Comma-separated absolute/relative paths to add as NuGet sources.     |        ❌ | `""`       |
| `repository-token`          | Token for the organization NuGet feed (adds GitHub Packages source). |        ❌ |            |
| `repository-user`           | Username for the organization NuGet feed.                            |        ❌ | `<ci-bot-user>`   |
| `sonar-token`               | SonarCloud token used when Sonar is enabled.                         |       ❌* |            |
| `sonar-project-key`         | SonarCloud project key used when Sonar is enabled.                   |       ❌* |            |
| `sonar-exclusions`          | Paths to exclude from analysis.                                      |        ❌ | `Tests/**` |
| `sonar-testdir`             | Top-level test directory glob.                                       |        ❌ | `Tests/**` |
| `sonar-additional-settings` | Extra `/d:` settings to pass to the Sonar scanner.                   |        ❌ |            |
| `version`                   | Version string used to update build metadata files.                  |        ✅ |            |
| `sonar-disabled`            | When `true`, skips all SonarCloud steps.                             |        ✅ | `false`    |
| `project-solution-dir`      | Solution root for `dotnet restore`.                                  |        ❌ | `./`       |

* **Conditional requirement:** `sonar-token` and `sonar-project-key` are required **when** `sonar-disabled` is `false`.

## Output parameters

| Name           | Description                                                                                |
| -------------- | ------------------------------------------------------------------------------------------ |
| `publish-path` | Intended to expose the path to published artifacts (`steps.publish.outputs.publish_path`). |

> **Important:** The current steps do **not** define a `publish` step or set `publish_path`; this output will be empty/undefined unless you add a step with `id: publish` that sets `publish_path` to `$GITHUB_OUTPUT`.

## Parameter effects on execution

* **`debug`**
  When `true`, emits grouped logs for the top-level directory and the full tree to aid troubleshooting.
* **`test-project-path`**
  When non-empty, runs `dotnet test`, collects TRX, and publishes results; also installs `dotnet-coverage` and generates `coverage.xml`.
* **`dotnet-version`**
  The SDK installed for all subsequent .NET CLI operations. Must be a valid `actions/setup-dotnet` version spec.
* **`local-package-sources`**
  Each listed folder is added as a NuGet source (name `local-<basename>`). Missing paths generate a warning.
* **`repository-token` / `repository-user`**
  When `repository-token` is provided, configures the GitHub Packages source named `github` pointing at the organization feed.
* **`sonar-disabled`**

   * If `false`: validates `sonar-token` and `sonar-project-key`, then runs Sonar begin/test/coverage/end with Quality Gate wait.
   * If `true`: skips all Sonar steps and logs a warning.
   * **Quirk:** One step uses `if: inputs.sonar-disabled` which treats a non-empty string (including `"false"`) as truthy; thus the “WARNING MESSAGE, SONAR DISABLED” step will run even when the value is `"false"`.
* **`version`**
  Parsed/normalized by a GitHub Script step to a `YYYY.MM.DD.HHMM` format (based on either the provided value or current date/time). Used to update several version fields in `Directory.Build.props`.
* **`project-solution-dir`**
  Path passed to `dotnet restore`.

## Failure conditions

The action fails when any of the following occur:

* **Sonar validation**: `sonar-disabled` is `false` **and** either `sonar-token` or `sonar-project-key` is missing.
* **.NET environment**: .NET SDK not available or `actions/setup-dotnet` fails.
* **Restore**: `dotnet restore` fails for `project-solution-dir`.
* **Tests**: `dotnet test` exits non-zero when `test-project-path` is provided.
* **Coverage**: `dotnet-coverage` fails to produce `coverage.xml` when tests are enabled.
* **NuGet source config**: Adding/removing NuGet sources fails (e.g., invalid token).
* **File edits**: `sed` updates to `Directory.Build.props` fail or the file is missing.
* **Quality Gate**: Sonar scanner end step fails (e.g., Quality Gate failure when `sonar.qualitygate.wait=true`).

## Example workflow integration

Below is a complete example showing how to consume the action and (optionally) use the `publish-path` output safely if you later add a publish step to the action.

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [ main ]

jobs:
  build-test:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      checks: write
      pull-requests: write

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Run build-and-test
        id: bat
        uses: your-org/your-repo/.github/actions/build-and-test@v1
        with:
          debug: 'true'
          dotnet-version: '8.0.x'
          project-solution-dir: ./           # restore here
          test-project-path: Tests/MyApp.Tests/MyApp.Tests.csproj
          sonar-disabled: 'false'
          sonar-token: ${{ secrets.SONAR_TOKEN }}
          sonar-project-key: your_org_your_project
          sonar-exclusions: 'Tests/**'
          version: ${{ github.ref_name }}    # example; provide your own version string
          repository-token: ${{ secrets.GITHUB_TOKEN }}
          repository-user: ${{ github.actor }}

      # Example of using the (optional) publish-path output if/when it is wired up
      - name: Use publish-path (if set)
        if: steps.bat.outputs.publish-path != ''
        run: |
          echo "Artifacts are in: ${{ steps.bat.outputs['publish-path'] }}"
          ls -la "${{ steps.bat.outputs['publish-path'] }}"
```

**Notes**

* Boolean inputs in GitHub Actions are strings. Use `'true'` / `'false'` consistently (including quotes) to match this action’s conditions.
* If you want `publish-path` to be usable, add a step within the composite action that produces it, e.g., a `dotnet publish` step with `id: publish` writing `publish_path` to `$GITHUB_OUTPUT`.
