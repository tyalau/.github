# Claude Code Instructions for tyalau/.github

Shared GitHub Actions workflows, a composite action and the label rules used by all `tyalau/*` repositories. There is no application code, no `package.json` and no Node toolchain; keep it that way. The README documents each shared piece and how to call it.

## Callers use `@main`

Other repos reference these files as `tyalau/.github/<path>@main`, so a merged change reaches every caller on its next run, and this repo has no CI that can catch a runtime break. Treat every edit as a change to a public API.

- **Keep inputs backward compatible.** New inputs are optional with a default that preserves current behavior. Do not rename or remove an input, job or file without migrating the callers first.
- **Find callers before renaming or deleting.** Run `gh search code "tyalau/.github" --owner tyalau` and check each hit. It also finds repos that only check out the shared labeler config. Code search can lag behind recent pushes, so check open PRs of the consumer repos too.
- **Permissions are set by the caller.** A reusable workflow cannot exceed the permissions its caller grants, so document the permissions a caller must set (see the README snippets) and keep job-level `permissions` as small as possible.
- **Nothing here may need a secret** unless the README says callers must pass it. Do not add repo secrets to this repo.

## Shared Claude files

`claude/rules` and `claude/skills` are copied into other repos with `degit` (see the README), so treat them like the workflows: keep them generic, with no repo-specific paths or package names, and do not rename or delete a file without checking the repos that sync it. A sync overwrites same-named files, and the consuming repo's `CLAUDE.md` holds the repo-specific facts the rules and skills refer to. Test a change from a consumer with `degit ...#<branch>` before merging.

## Testing a change

Actions cannot run these workflows from here alone. Push the branch, point a caller on a draft PR at `@<branch>`, and check its run, as described in the README ("Testing a change"). Do this before merging any change to `triage.yml`, `validate-changeset.yml` or `.github/actions/setup`. `lint.yml` (actionlint) only catches syntax and expression mistakes.

## Conventions

- **Pin action versions** with the major tag (for example `actions/checkout@v7`). Dependabot bumps them quarterly, including `.github/actions/setup`.
- **Labels**: `.github/labeler.yml` is the shared config and labels are synced (`sync-labels: true`), so a label that stops matching a rule is removed from the PR. Branch prefixes (`feat/`, `fix/`, `docs/`, `refactor/`) drive the type labels.
- **Commits** follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `ci:`). Branch names use the same prefixes.
- **`labeler.yml`** is the older reusable workflow. `triage.yml` replaces it (labels plus assignee). Delete `labeler.yml` only after no caller references it.
- Update the README table and the usage snippet whenever a shared file is added, renamed or changes its inputs.
