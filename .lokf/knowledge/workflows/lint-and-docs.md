---
type: Service
id: https://w3id.org/lmodel/opa/knowledge/workflows/lint-and-docs
genre: reference
title: Lint and docs (lint-and-docs.yaml)
description: Runs ShellCheck, actionlint, markdownlint, lychee and codespell over this project's files, never OPA's, and holds the governance files to word budgets.
resource: .github/workflows/lint-and-docs.yaml
sources:
  - id: lint-and-docs.yaml
    resource: .github/workflows/lint-and-docs.yaml
generated:
  by: process:ktl-librarian
  at: "2026-12-31T13:16:23Z"
status: draft
about:
  - https://w3id.org/lmodel/opa/knowledge/policies/security-policy
---

# Lint and docs (lint-and-docs.yaml)

Each job reads only this project's paths. The word budgets are 1,000 for CONTRIBUTING.md and 900 for SECURITY.md.[^lint-and-docs.yaml]

[^lint-and-docs.yaml]: .github/workflows/lint-and-docs.yaml
