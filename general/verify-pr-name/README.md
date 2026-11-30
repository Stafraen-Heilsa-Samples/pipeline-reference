# verify-pr-name

Verifies that pull requests (PRs) follow a strict naming convention based on branch names. It validates the PR/branch format, extracts useful metadata, and exposes it as outputs for downstream jobs.

---

## What this action does

* Ensures the **PR title exactly matches the source branch name** (all lowercase) except when triggered from a `workflow_run` event.
* Validates branch naming for the following prefixes:

  * `feature/…`, `hotfix/…`, `bug/…` → must be descriptive text, **must not** contain CalVer.
  * `qa/YYYY.MM.DD[-suffix][-rcN]` → must follow CalVer and **must end** with `-rcN`, optionally followed by `-hotfixN` (e.g. `qa/2025.02.16-rc1-hotfix2`).
  * `release/YYYY.MM.DD[-suffix]` and `test/YYYY.MM.DD[-suffix]` → must follow CalVer and **must not** end with `-rcN` (release only).
* Accepts `dependabot/…` branches without checking the title, but only when the PR was opened by `dependabot[bot]`. Its `prefix` is `dependabot`, so build and test jobs still run.
* Derives and publishes:

  * `version` (parsed from branch; for feature/hotfix/bug it’s the slugified branch),
  * `prefix` (environment or type: `qa`, `release`, `test`, `feature`, `hotfix`, `bug`),
  * `prid` (PR number),
  * `sha` (head commit of the PR),
  * `repo-name` (repository identifier).
* Works with `pull_request` and `workflow_run` events; it can also read values from `repository_dispatch` via `client_payload`.

---

## Required permissions

Add the minimal permissions below to any job that uses this action. The `GITHUB_TOKEN` is used implicitly by `actions/github-script`.

```yaml
permissions:
  contents: read         # read repository data
  pull-requests: read    # read PR metadata (number, title, head ref/sha)
  actions: read          # required when triggered from workflow_run to read PR info
```

> If you run this action only on `pull_request` events, `actions: read` can be omitted.

---

## Input parameters

| Name                             | Default                 | Description |
| -------------------------------- | ----------------------- | ----------- |
| `allow-files-in-deploy-branches` | `false`                 | `true` skips the check that `qa/`, `release/` and `test/` PRs carry no file changes. |
| `github-token`                   | `${{ github.token }}`   | Token for listing the PR's files in that check; needs pull-requests read. |

When the job's `GITHUB_TOKEN` has no pull-requests permission, the file check fails with 403 *Resource not accessible
by integration*. Pass a token that has pull-requests read through the `github-token` input.

---

## Output parameters

| Name        | Description                                                      |
| ----------- | ---------------------------------------------------------------- |
| `version`   | The version string detected from the PR branch name.             |
| `prefix`    | The branch/PR prefix (e.g., `qa`, `release`, `test`, `feature`). |
| `prid`      | The pull request number (ID).                                    |
| `sha`       | The head commit SHA of the PR being validated.                   |
| `repo-name` | The repository name (service identifier).                        |

---

## Parameter effects on execution

The branch prefix determines validation behavior and what `version` is set to:

| Prefix     | CalVer required | `-rcN` required | `-rcN` forbidden | `version` value                                   | Example branch                      | Passes |
| ---------- | --------------- | --------------- | ---------------- | ------------------------------------------------- | ----------------------------------- | ------ |
| `feature/` | ❌               | ❌               | —                | Slugified full branch name                        | `feature/add-cart-endpoint`         | ✅      |
| `hotfix/`  | ❌               | ❌               | —                | Slugified full branch name                        | `hotfix/fix-null-pointer`           | ✅      |
| `bug/`     | ❌               | ❌               | —                | Slugified full branch name                        | `bug/checkout-button-not-clickable` | ✅      |
| `qa/`      | ✅               | ✅               | —                | `YYYY.MM.DD[-suffix][-rcN][-hotfixN]` (portion after `qa/`) | `qa/2025.02.16-rc1`, `qa/2025.02.16-rc1-hotfix2` | ✅      |
| `release/` | ✅               | —               | ✅                | `YYYY.MM.DD[-suffix]` (portion after `release/`)  | `release/2025.02.16`, `release/2025.02.16-hotfix1` | ✅      |
| `test/`    | ✅               | ❌               | —                | `YYYY.MM.DD[-suffix]` (portion after `test/`)     | `test/2025.02.16-a`                 | ✅      |

Additional behavior:

* **PR title must equal branch name** (case-insensitive, but the branch must be lowercase) for all events **except** `workflow_run`.

  * Example: branch `feature/add-cart-endpoint` → PR title must be `feature/add-cart-endpoint`.
* **CalVer format**: `YYYY.MM.DD[-suffix]` (lowercase), with optional extra `-rcN` (only for `qa/`).
* For `feature/`, `hotfix/`, `bug/`: names **must not** include CalVer; must contain a text description after the prefix.

Outputs mapping (for reference):

* `version` → `${{ steps.publish.outputs.version_out }}`
* `prefix` → `${{ steps.publish.outputs.version_prefix_out }}`
* `prid` → `${{ steps.publish.outputs.pr_id_out }}`
* `sha` → `${{ steps.publish.outputs.pr_sha_out }}`
* `repo-name` → `${{ steps.publish.outputs.pr_servicename_out }}`

---

## The `edited` event

A PR `edited` event fires for a title change, a body change and a base-branch
change alike. Only the first of those is relevant to name validation, so the
action treats them differently:

| What the edit changed | Behavior |
| --------------------- | -------- |
| **Title** | Validation runs normally against the new title. This is the only way to clear a failed check after correcting a wrong PR title: re-running the workflow replays the original, frozen event payload and reads the **old** title, so it just fails again. |
| **Body, or base branch** | The action fails immediately, before any validation. Jobs that `needs:` this one are skipped, so a description tweak does not re-run the whole pipeline. |

Putting `edited` in your trigger types is therefore a trade: you gain title
re-validation, and you accept a failed check whenever someone edits a PR
description. Leaving it out is still a reasonable default — pushing a commit
fires `synchronize`, whose payload also carries the current title.

---

## Failure conditions

The action will `core.setFailed(...)` and stop when any of the following occur:

* **PR title and branch mismatch** (when event is not `workflow_run`).
  *Message*: “The name of the branch and the name of the PR do not match…”
* **Feature/Hotfix/Bug branches contain CalVer.**
  *Message*: “…must not include CalVer information…”
* **Feature/Hotfix/Bug branches missing descriptive text** or not all lowercase.
  *Message*: “…must contain a text description following the prefix.”
* **QA/Release/Test branches do not match CalVer** or include invalid characters.
  *Message*: “…does not conform to the PR naming convention…”
* **QA branch missing `-rcN` suffix.**
  *Message*: “qa/ branches must end with a -rcNN ending…”
* **Release branch ends with `-rcN`.**
  *Message*: “release/ branches must NOT end with a -rcNN ending…”
* **Branch does not start with an allowed prefix** (`feature/`, `hotfix/`, `bug/`, `qa/`, `release/`, `test/`).
  *Message*: “…please revise. PRs must be all lowercase…”
* **Triggered by a PR `edited` event that did not change the title.** Body and
  base-branch edits stop here; see [The `edited` event](#the-edited-event).
  *Message*: “…did not change the title — skipping to prevent duplicate runs…”

---

## Example: integrate into a workflow

Below are two usage patterns—**local action** and **published action**. Choose one depending on where your composite action lives.

### 1) Using a local action (in-repo)

```yaml
name: PR validation

on:
  pull_request:
    # `edited` is optional; read "The `edited` event" above before including it.
    types: [opened, edited, synchronize, reopened]

permissions:
  contents: read
  pull-requests: read

jobs:
  validate-pr:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # Path to your composite action folder
      - name: Verify PR name
        id: verify
        uses: ./.github/actions/verify-pr-name

      - name: Use outputs
        run: |
          echo "Version:      ${{ steps.verify.outputs.version }}"
          echo "Prefix:       ${{ steps.verify.outputs.prefix }}"
          echo "PR ID:        ${{ steps.verify.outputs.prid }}"
          echo "PR SHA:       ${{ steps.verify.outputs.sha }}"
          echo "Service name: ${{ steps.verify.outputs['repo-name'] }}"
```

### 2) Using a published action (marketplace/reusable)

```yaml
name: PR validation (published)

on:
  workflow_run:
    workflows: ["CI"]
    types: [requested, completed]

permissions:
  contents: read
  pull-requests: read
  actions: read

jobs:
  validate-pr:
    runs-on: ubuntu-latest
    steps:
      - name: Verify PR name
        id: verify
        uses: my-org/verify-pr-name@v1

      - name: Annotate build
        run: |
          echo "PR #${{ steps.verify.outputs.prid }} on ${{
            steps.verify.outputs['repo-name'] }} at ${{ steps.verify.outputs.sha }}"
```

> Replace `my-org/verify-pr-name@v1` with the actual repository and version tag where this action is published, or use the local path form if it resides in your repository.
