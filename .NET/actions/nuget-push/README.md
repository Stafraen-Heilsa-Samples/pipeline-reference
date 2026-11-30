# nuget-push

Push one or more NuGet (`.nupkg`) packages to the GitHub Packages feed for the **Stafraen-Heilsa** organization.

## What this action does

* Prints the repository directory tree (grouped in logs) to aid debugging.
* Configures a NuGet source named `github` that points to `https://nuget.pkg.github.com/Stafraen-Heilsa/index.json`.
* Pushes all packages matching the provided glob pattern to the configured source using `dotnet nuget push --skip-duplicate`.

> **Note:** The feed URL is hardcoded to the `Stafraen-Heilsa` organization. Use this action only when publishing to that org’s GitHub Packages registry.

## Required permissions

Set the workflow job permissions to allow package publishing:

```yaml
permissions:
  packages: write
  contents: read
```

* `packages: write` — required to upload packages to GitHub Packages.
* `contents: read` — default for checking out the repository (often implied but shown here for clarity).

## Input parameters

| Name                 | Description                                                                                                    | Required | Default               |
| -------------------- | -------------------------------------------------------------------------------------------------------------- | -------- | --------------------- |
| `nuget-username`     | Username for the NuGet source. Use `github.actor`.                                                             | ✅        | `${{ github.actor }}` |
| `github-token`       | GitHub token used both to add the source and as the API key during push. Prefer `${{ secrets.GITHUB_TOKEN }}`. | ✅        | *none*                |
| `packages-to-upload` | Glob pattern of `.nupkg` files to publish.                                                                     | ✅        | `*.nupkg`             |

## Parameter effects on execution

* **`nuget-username`**
  Used when adding the NuGet source. Must correspond to an identity that can publish to the `Stafraen-Heilsa` feed (typically the workflow actor).
* **`github-token`**
  Used as the password when adding the source and as `--api-key` during `dotnet nuget push`. Must carry `packages: write` permission for the repository under the `Stafraen-Heilsa` organization.
* **`packages-to-upload`**
  Controls which `.nupkg` files are pushed. All matching files are attempted; duplicates on the server are skipped due to `--skip-duplicate`.

## Failure conditions

The action will fail in (but not limited to) the following cases:

* **Authentication/authorization issues**

    * `github-token` missing, expired, or lacks `packages: write`.
    * The actor is not permitted to publish to `Stafraen-Heilsa` packages.
* **Environment/tooling problems**

    * .NET SDK/CLI is not available on the runner (no `dotnet` in PATH).
    * Network/DNS errors reaching `nuget.pkg.github.com`.
* **Configuration problems**

    * No files match `packages-to-upload` (glob resolves to nothing).
    * Publishing to an organization/feed other than `Stafraen-Heilsa` (the URL is fixed).
    * The NuGet source manipulation fails (e.g., `dotnet nuget add source` or `remove source` errors).
* **Package issues**

    * Corrupt or invalid `.nupkg` files.
    * Server-side validation failures unrelated to duplicates (note: duplicates are skipped, not failed).

## Example workflow integration
This example builds and packs a project on tag pushes, then publishes all resulting .nupkg files to the Stafraen-Heilsa GitHub Packages NuGet feed, skipping duplicates.
```yaml
name: Publish NuGet package

on:
  push:
    tags:
      - 'v*'   # e.g., v1.2.3

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      packages: write
      contents: read

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.x'

      - name: Restore, build, and pack
        run: |
          dotnet restore
          dotnet build --configuration Release --no-restore
          dotnet pack ./src/MyProject/MyProject.csproj \
            --configuration Release \
            --no-build \
            -p:PackageVersion=${GITHUB_REF_NAME#v} \
            -o ./artifacts

      - name: Push packages to GitHub Packages (Stafraen-Heilsa)
        uses: Stafraen-Heilsa/nuget-push@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          # Optional override if your packages are in a custom folder:
          packages-to-upload: "artifacts/*.nupkg"
          # Optional (defaults to github.actor):
          # nuget-username: ${{ github.actor }}
```
