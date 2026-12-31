---
type: Explanation
id: https://w3id.org/lmodel/opa/knowledge/explanations/fork-layout
genre: explanation
title: The fork layout
description: OPA's tree sits unchanged at the repository's root, and everything this project adds is listed in `.linkml/NOTICE`.
resource: .linkml/NOTICE
about:
  - https://w3id.org/lmodel/opa/knowledge/references/opa
sources:
  - id: notice
    resource: .linkml/NOTICE
  - id: contributing.md
    resource: .linkml/CONTRIBUTING.md
    title: What this project is
generated:
  by: process:ktl-librarian
  at: "2026-11-15T21:00:06Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2026-12-31T13:16:23Z"
---

# The fork layout

This project's parts of the tree are these:[^notice]

- the schema project, under `.linkml/`;
- the bundle, under `.lokf/`;
- the site, under `website/`;
- the doorways `knowledge_bundle` and `linkml_schema`;
- `llms.txt` and `.releaserc.json`;
- `.github/SECURITY.md`, `.github/PULL_REQUEST_TEMPLATE/`, `.github/scripts/` and `.release/`;
- the project's own workflows.

Everything else is OPA's.[^contributing.md]

[^notice]: .linkml/NOTICE
[^contributing.md]: .linkml/CONTRIBUTING.md, What this project is
