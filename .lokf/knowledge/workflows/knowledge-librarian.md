---
type: Service
id: https://w3id.org/lmodel/opa/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge librarian (knowledge-librarian.yaml)
description: Runs the KTL librarian agent on a schedule and opens a pull request with its changes to the bundle.
resource: .github/workflows/knowledge-librarian.yaml
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    excerpt: Install ktl-librarian fresh on every run, from the ktl package that
  - id: pyproject.toml
    resource: .lokf/pyproject.toml
    excerpt: '"ktl==0.80.0",'
generated:
  by: process:ktl-librarian
  at: "2026-12-31T13:16:23Z"
status: draft
---

# Knowledge librarian (knowledge-librarian.yaml)

The workflow installs the ktl-librarian skill fresh on every run, from the ktl package `.lokf/pyproject.toml` pins.[^knowledge-librarian.yaml] That pin is currently `ktl==0.80.0`.[^pyproject.toml]

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml
[^pyproject.toml]: .lokf/pyproject.toml
