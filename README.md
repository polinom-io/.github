# .github

## 1. Purpose

1.1 Polinom.io organization defaults: community health files and workflow templates.

## 2. Repo standard

2.1 `standard/repo-standard.json` lists the files and shared workflow callers every polinom-io repo is expected to have, each marked `required` or `report`.

2.2 Tooling reads it. GitHub does not treat the `standard/` folder as a community health location, so it has no effect on other repos by itself.

2.3 Each element has a `kind`: `file` (some path in `paths` exists), `calls` (some workflow calls the shared workflow `workflow`) or `concurrency` (the workflow that calls the shared `workflow` has a top-level `concurrency:` block that cancels in-progress runs only on `synchronize`).

2.4 A `calls` element can name a `bundle`: another shared workflow (`bundle.workflow`) that runs the same check. The element is also met when a job calls that workflow with the input `bundle.input` set to `true`. A repo with one short check calls its own workflow; with two or more it calls `repo-checks.yml`.

## 3. Releases

3.1 release-please keeps a release PR open with the next version and `CHANGELOG.md`. Merging it creates the tag `vX.Y.Z` and the GitHub release. Never edit `CHANGELOG.md`, `version.txt` or `.release-please-manifest.json` by hand.

3.2 GitHub always applies the community health files, the PR template and the workflow templates from `main`, not from a tag. Releases record what changed; they don't control when a change takes effect.
