# Business rules: .github

## 1. Public content

1.1 This repo is public: nothing internal (accounts, people, infrastructure, risks, data rules) goes into any file, issue or PR here.

1.2 Examples and fixtures use synthetic data only.

## 2. Pull request template

2.1 `.github/pull_request_template.md` is read by every repo's `pr-standard / check`, which matches the sections and each checklist item by keyword. Rename, reorder or reword a section or item only together with the matching rule in `px-workflows-public` (`schemas/pr-standard.json`).

## 3. Repo standard list

3.1 `standard/repo-standard.json` is read by tooling in other repos, and each consumer pins a commit of it. A change to a field name, a `kind` or an `applies` value needs the consumer changed first or in step.

3.2 Elements are sorted by path (a file element by its first `paths` entry); `calls` elements follow, sorted by workflow, and the `concurrency` element comes last. Keep that order when adding one.

3.3 `scope: org-defaults` marks an element checked only in this repo (community health files every repo inherits).

## 4. Workflows

4.1 Every workflow here only calls a shared reusable workflow from `px-workflows-public`, pinned by full commit SHA with a `# vX.Y.Z` comment. Logic that is not repo-specific goes to the shared repo first.

4.2 `ci.yml` ends with the `ci` job calling the shared `gate.yml`, with `needs` on every quality job and no `paths` filter on the workflow. When a job is added or renamed, update `needs` in the same PR.
