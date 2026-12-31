---
type: Service
id: https://w3id.org/lmodel/opa/knowledge/workflows/main
genre: reference
title: Build and test (main.yaml)
description: Builds the project, lints the schema, runs the tests on five Python versions and checks the adapt copy.
resource: .github/workflows/main.yaml
sources:
  - id: main.yaml
    resource: .github/workflows/main.yaml
generated:
  by: process:ktl-librarian
  at: "2026-12-31T13:16:23Z"
status: draft
about:
  - https://w3id.org/lmodel/opa/knowledge/datasets/adapt-copy
---

# Build and test (main.yaml)

The workflow runs in `.linkml/`. It lints, and checks the adapt copy, on Python 3.13 only.[^main.yaml]

[^main.yaml]: .github/workflows/main.yaml
