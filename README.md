# ⚙️ Central Configurations (.github)

This repository serves as the **Central Command Center** for my GitHub account. It contains global defaults, CI/CD configurations, and community health files used across all my projects.

## 📦 What's Shared

| File | Purpose |
| --- | --- |
| [`.github/labeler.yml`](./.github/labeler.yml) | Label rules for Pull Requests |
| [`.github/pull_request_template.md`](./.github/pull_request_template.md) | Default pull request template, used by repos that do not have their own |
| [`.github/workflows/labeler.yml`](./.github/workflows/labeler.yml) | Reusable workflow that applies those labels |
| [`.github/workflows/triage.yml`](./.github/workflows/triage.yml) | Reusable workflow that applies the labels and assigns the PR to its author |
| [`.github/workflows/validate-changeset.yml`](./.github/workflows/validate-changeset.yml) | Reusable workflow that checks the format of changeset files |
| [`.github/actions/setup`](./.github/actions/setup/action.yml) | Composite action that sets up pnpm and Node.js and installs dependencies |

## 🏷️ Global Labeling Logic

The labeler config defines how Pull Requests are categorized:

| Label | Applied when |
| --- | --- |
| `dev ops` | Files under `.github/` change |
| `changeset` | Files under `.changeset/` change |
| `dependencies` | `package.json` or `pnpm-lock.yaml` change |
| `feature` | Branch name starts with `feat/` |
| `refactor` | Branch name starts with `refactor/` |
| `bug` | Branch name starts with `fix/` |
| `docs` | Branch name starts with `docs/`, or any `.md` file changes |

## 🚀 Use in New Projects

Call the reusable workflow from `.github/workflows/labeler.yml` in your project:

```yaml
name: Pull Request Labeler

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  labeler:
    permissions:
      contents: read
      pull-requests: write
    uses: tyalau/.github/.github/workflows/labeler.yml@main
```

The caller must grant `contents: read` and `pull-requests: write`, since a reusable workflow cannot exceed the permissions of its caller.

### Using a project-specific config

By default the shared [`labeler.yml`](./.github/labeler.yml) is used. To use a config from the calling repository instead, pass `configuration-path`:

```yaml
jobs:
  labeler:
    permissions:
      contents: read
      pull-requests: write
    uses: tyalau/.github/.github/workflows/labeler.yml@main
    with:
      configuration-path: .github/labeler.yml
```

## 🧰 Other shared workflows and actions

### Triage (labels and assignee)

`triage.yml` runs the labeler and assigns the PR to its author (bots are skipped). It takes the same optional `configuration-path` input as the labeler:

```yaml
name: Pull Request Triage

on:
  pull_request:

jobs:
  triage:
    permissions:
      contents: read
      pull-requests: write
    uses: tyalau/.github/.github/workflows/triage.yml@main
```

### Validate changesets

Fails a PR when a changeset file's first line does not start with a letter. Empty changesets are skipped:

```yaml
name: Validate Changesets

on:
  pull_request:

jobs:
  validate-changeset:
    permissions:
      contents: read
    uses: tyalau/.github/.github/workflows/validate-changeset.yml@main
```

### Setup action

Sets up pnpm (version from `packageManager` in the project's `package.json`), Node.js and the dependencies. Check out the repository first. `node-version` is optional and defaults to `26`:

```yaml
steps:
  - uses: actions/checkout@v7

  - uses: tyalau/.github/.github/actions/setup@main
    with:
      node-version: "26"
```

## 🧪 Testing a change

Callers reference `@main`, so a merged change reaches every repo on its next run. There is no way to run these workflows from this repository alone, so test them from a caller first:

1. Push your branch here.
2. In a consumer repo (on a draft or throwaway PR), change the reference to your branch, for example `uses: tyalau/.github/.github/workflows/triage.yml@feat/my-change`, or `uses: tyalau/.github/.github/actions/setup@feat/my-change`.
3. Check that the caller's run does what you expect, including its permissions.
4. Merge here, then switch the caller back to `@main` (or merge the consumer PR once it is switched back).

`lint.yml` runs [actionlint](https://github.com/rhysd/actionlint) on every PR and catches syntax and expression mistakes, but not what a workflow does at runtime. When you change an input, a permission or a job name, check that existing callers still work.

## 📌 Notes

- Keep this repository as the single source of truth for labels and reusable workflows.
- Callers reference `@main`, so updates to the labeler config or workflow apply automatically on the next PR event. Pin to a tag or commit SHA if you need stability.
- Labels are synced (`sync-labels: true`), so labels that no longer match a rule are removed from the PR.
