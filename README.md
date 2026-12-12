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
| [`.github/workflows/claude.yml`](./.github/workflows/claude.yml) | Reusable workflow for `@claude` comments on PRs (read-only) |
| [`.github/workflows/dependabot-triage.yml`](./.github/workflows/dependabot-triage.yml) | Reusable workflow that triages each new Dependabot PR with Claude |
| [`.github/workflows/sync-claude.yml`](./.github/workflows/sync-claude.yml) | Reusable workflow that opens a PR when `claude/` changed |
| [`claude/rules`](./claude/rules) | Generic Claude Code rules, pulled into each repo's `.claude/rules` |
| [`claude/skills`](./claude/skills) | Generic Claude Code skills (`changeset`, `dependabot-triage`), pulled into each repo's `.claude/skills` |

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

### Claude workflows

These need `CLAUDE_CODE_OAUTH_TOKEN` in the caller's Actions secrets (and in its Dependabot secrets for `dependabot-triage`) and the Claude GitHub App installed on the caller. `claude-code-action` checks that the caller's workflow file exists on the default branch, so a PR that edits a caller is not reviewed. A thin caller of a reusable workflow passes that check. A sync PR opened with `GITHUB_TOKEN` has its `pull_request` runs held as `action_required` until someone approves them.

`claude.yml` answers `@claude ...` comments on PRs, read-only. `@claude triage this` on a Dependabot PR uses the `dependabot-triage` skill:

```yaml
name: Claude

on:
  issue_comment:
    types: [created]

jobs:
  claude:
    permissions:
      contents: read
      pull-requests: read
      issues: read
      actions: read
      id-token: write
    uses: tyalau/.github/.github/workflows/claude.yml@main
    secrets: inherit
```

`dependabot-triage.yml` comments a triage report on each new Dependabot PR:

```yaml
name: Dependabot Triage

on:
  pull_request:
    types: [opened, reopened]

jobs:
  triage:
    permissions:
      contents: read
      pull-requests: read
      issues: read
      actions: read
      id-token: write
    uses: tyalau/.github/.github/workflows/dependabot-triage.yml@main
    secrets: inherit
```

`sync-claude.yml` copies `claude/rules` and `claude/skills` into the caller's `.claude/` and opens one PR (`chore/sync-claude`) when anything changed. It deletes synced files that no longer exist here (files with the "Synced from" note) and leaves the repo's own files alone. It needs no secret. A PR opened with the built-in token does not start CI, so pass `ci-workflow` to dispatch the caller's CI on the sync branch. The caller's CI needs a `workflow_dispatch` trigger for that:

```yaml
name: Sync Claude files

on:
  schedule:
    - cron: "0 3 * * 1"
  workflow_dispatch:

jobs:
  sync:
    permissions:
      contents: write
      pull-requests: write
      actions: write
    uses: tyalau/.github/.github/workflows/sync-claude.yml@main
    with:
      ci-workflow: ci.yml
```

The repo must allow Actions to create pull requests (Settings, Actions, General). `source-ref` (default `main`) and `branch` (default `chore/sync-claude`) are optional inputs.

### Shared Claude files

`claude/rules` and `claude/skills` are the shared Claude Code rules and skills. A repo copies them into its own `.claude/` folder, because Claude and the review workflows only read files in the checked-out repo. Nothing is symlinked or fetched at run time.

| Folder | Contents |
| --- | --- |
| `claude/rules` | Path-scoped rules: `typescript`, `react-components`, `accessibility`, `testing`, `dependencies`, `security`, `comments` |
| `claude/skills` | `changeset` and `dependabot-triage` |

Sync them from the consuming repo and commit the result:

```bash
pnpm dlx degit tyalau/.github/claude/rules .claude/rules --force
pnpm dlx degit tyalau/.github/claude/skills .claude/skills --force
```

A convenient place is a `sync:claude` script in `package.json`. Add `#branch-name` after the path (for example `tyalau/.github/claude/rules#feat/my-change`) to try a branch before it is merged.

- Synced files are overwritten on every sync and start with a "Synced from" comment, so change them here, not in the consuming repo.
- A repo keeps its own rules and skills under other file names (for example a Tailwind `styling.md`), which a sync does not touch.
- The rules and skills are generic on purpose. Repo-specific facts (key files, commands, the changeset policy) belong in that repo's `CLAUDE.md`, which the skills point to.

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
