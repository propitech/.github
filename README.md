# .github

Organization-wide **default community health files** for the `propitech`
org. GitHub falls back to the files here for any repository that does not
provide its own.

> Default files only apply where the repo does not already ship its own.
> A repo's local `.github/pull_request_template.md` always wins.

## Contents

| File | Purpose |
| --- | --- |
| `.github/pull_request_template.md` | Default PR template (Summary / Solution / Documentation / Developer Notes; links the Linear issue). |

## Relationship to `medusa`

[`medusa`](https://github.com/propitech/medusa) is the org CI repo: it
ships **copy-to-consumer** starters under `templates/` (PR template,
CODEOWNERS, workflow callers) that a repo vendors into its own `.github/`.

This repo is the **fallback** layer: repos that do not vendor their own
template inherit the one here automatically. Keep the PR template text in
the two in sync — `medusa/templates/common/pull_request_template.md` is
the canonical source; this is its org-default mirror.
