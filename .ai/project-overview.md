# Project overview: .github

## 1. What this repo is

1.1 The `polinom-io` organization's `.github` repository. It is public. GitHub applies its community health files to every repo in the organization that does not have its own.

1.2 It is not a product: no application code and no deployments. It releases with release-please (`README.md` section 3).

## 2. What it holds

2.1 Community health files: `CONTRIBUTING.md`, `SECURITY.md` and the pull request template `.github/pull_request_template.md`. The `pr-standard` check in every repo reads the template's sections and checklist.

2.2 The organization profile `profile/README.md`, shown on the organization page.

2.3 Workflow templates in `workflow-templates/` (today the `security` caller), offered to repos from GitHub's "New workflow" page.

2.4 The repo standard `standard/repo-standard.json`: one list of the files and shared workflow callers every polinom-io repo is expected to have, each element marked `required` or `report`. Tooling in other repos reads it; it has no effect on other repos by itself. `README.md` section 2 describes its fields.

2.5 The repo's own CI in `.github/workflows/`: `ci.yml` (the `gitignore` job and the final `ci / gate`), `pr-standard.yml`, `release.yml` and `security.yml`. Each only calls a shared reusable workflow from `px-workflows-public`, pinned by full commit SHA.

## 3. Users

3.1 Every Polinom.io repo and contributor, indirectly, through the inherited health files and the PR template.

3.2 The audit and setup tooling that reads `standard/repo-standard.json`, and the shared workflows that read the PR template.

## 4. How changes land

4.1 Changes go through a pull request with squash merge; the code owner reviews every change (`.github/CODEOWNERS`).

4.2 A change to the PR template or to `repo-standard.json` affects every repo, so check who reads the field before renaming or removing it.

4.3 Edits under `.github/workflows/` are pushed by the developer with the temporary `workflow` scope, never by an agent.

4.4 `.ai/` files other than this one are synced from the shared context and are never edited here.
