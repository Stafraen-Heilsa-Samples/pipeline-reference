# publish-project

Runs `dotnet publish` for a specified .NET project and stages the published artifacts—plus selected repository files—into a unique, timestamped output folder suitable for packaging or containerization.

## What this action does

* Creates a unique output folder name (`myapp_<unix-timestamp>`) for the current run.
* Logs the top-level contents and the full directory tree (grouped in workflow logs) to aid troubleshooting.
* Executes `dotnet publish` in **Release** configuration with:

    * Output directory set to the unique folder under `$GITHUB_WORKSPACE`.
    * `--no-restore` (expects dependencies to be restored earlier in the job).
    * `/p:UseAppHost=false` (framework-dependent output without app host).
* Copies `Dockerfile*` and `.dockerignore` (if present) into the output folder to simplify building a Docker image from the published output.
* Copies the `.github/` directory into the output to make related files available to later steps.
* Exposes the final output directory path as an action output (`publish-path`).

## Required permissions

No special permissions are required beyond the defaults typically used with `actions/checkout`. If your workflow uses private package feeds or other resources, ensure your job grants the appropriate permissions in your workflow.

```yaml
permissions:
  contents: read
```

## Input parameters

| Name           | Description                                                                                       | Required | Default |
| -------------- | ------------------------------------------------------------------------------------------------- | -------- | ------- |
| `project-path` | Path to the project to publish, relative to the repository root (e.g., `src/MyApp/MyApp.csproj`). | ✅        | *none*  |

## Output parameters

| Name           | Description                                                                                                                        |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `publish-path` | Absolute path to the folder containing the published artifacts and copied aux files (e.g., DLLs, deps, `Dockerfile*`, `.github/`). |

## Parameter effects on execution

* **`project-path`**
  Determines which project is published. The output contents depend on this project and its publish profile. The action does **not** run `restore`; your workflow should restore beforehand or publish a solution that does not require restore.

## Failure conditions

This action will fail if any of the following occur:

* **Environment/tooling**

    * `.NET SDK` is not available on the runner (no `dotnet` in `PATH`).
* **Build configuration**

    * `project-path` is missing, incorrect, or does not point to a valid .NET project file.
    * Required dependencies are not restored and `--no-restore` causes `dotnet publish` to fail.
* **File operations**

    * Copy steps fail because `Dockerfile*` or `.dockerignore` paths are invalid (copy step tolerates missing patterns poorly on some shells).
    * Insufficient permissions to create or write to the output directory.
* **General**

    * Any non-zero exit from `dotnet publish`.

## Example workflow integration

```yaml
name: Build and Publish Project
on:
  push:
    branches: [ main ]

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'

      - name: Restore
        run: dotnet restore ./src/MyApp/MyApp.csproj

      - name: Publish project
        id: publish_step
        uses: your-org/your-repo/.github/actions/publish-project@v1
        with:
          project-path: src/MyApp/MyApp.csproj

      - name: Inspect published output
        run: |
          echo "Publish path: ${{ steps.publish_step.outputs['publish-path'] }}"
          ls -la "${{ steps.publish_step.outputs['publish-path'] }}"

      - name: Build container image from published output
        working-directory: ${{ steps.publish_step.outputs['publish-path'] }}
        run: |
          docker build -t ghcr.io/your-org/myapp:latest .

      - name: Upload artifact (optional)
        uses: actions/upload-artifact@v4
        with:
          name: published-myapp
          path: ${{ steps.publish_step.outputs['publish-path'] }}
```

**Notes:**

* The output name contains a hyphen. Use bracket notation when referencing it in expressions:
  `steps.publish_step.outputs['publish-path']`.
* Ensure your repository includes a `Dockerfile` or `Dockerfile.*` and `.dockerignore` at the repository root if you intend to build a container from the published output.
