# Change Log

## 2026-12-31

* **Changed**: the adapt copy renames eight of OPA's keys, not seven; `.linkml/README.md` and `test_schema_rules.py` both list eight.
* **Changed**: the schema now models OPA v1.23.2, not v1.22.4; `.linkml/src/opa/schema/opa.yaml` and `.linkml/NOTICE` both pin the later release.
* **Changed**: the pinned OPA release moved to v1.23.2; `.linkml/NOTICE` and the schema's `upstream_tag` annotation both say so.
* **Changed**: the merged OPA release moved to v1.23.2 (commit 9ac2f8c92bde3bc3e5fce0d115c60351b5fc3568); `.linkml/NOTICE` no longer names v1.22.4.
* **Changed**: the source map names OPA's release v1.23.2, the tag `.linkml/NOTICE` now pins.
* **Changed**: `website/site.toml` redirects `about` to `.linkml/docs/about.md` and keeps `schema/*` as is; the `/elements/` to `/schema/` pairing was only ever the file's commented-out example, never an active redirect.
* **Changed**: the skill pin lives in `.lokf/pyproject.toml` (now `ktl==0.80.0`), not the workflow file; the workflow installs whatever that file pins, and the weekly sync moves the pin.
* **Changed**: the release playbook now references the semantic-release workflow that carries it out, as its own description already named.
* **Changed**: semantic-release now references the knowledge-release workflow it dispatches, as its own description already named.
* **Changed**: the security policy now references the upstream-watch workflow, the one its own text names as reading the GitHub API alone.
* **Changed**: the AI covenant now references where the model differs from OPA, the list its own text says is kept.
* **Changed**: upstream watch now names the OPA tree pin it checks every week.
* **Changed**: the playbook now references the weekly watch whose issue starts it, as its own body already said.
* **Changed**: the website workflow now names the documentation site it builds from `website/` and publishes.
* **Changed**: build and test now names the adapt copy its own body says it checks.
* **Changed**: the knowledge-release workflow now names the adapt copy its own description says it attaches to a release.
* **Changed**: lint and docs now names the security policy whose word budget it holds, SECURITY.md among the governance files it checks.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-07

* **Changed**: Licence and attribution says only the plan classes that match a type in `v1/ir/ir.go` take its doc comment, as NOTICE now does.
* **Changed**: Parity allowances says the test fails when a case the file does not list differs, as `parity/structural.yaml` now says.
* **Prose**: reworded 11 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Changed**: The OPA LinkML schema says it models eight of OPA's JSON formats, not all of them.
* **Changed**: The fork layout names the four paths under `.github/` that NOTICE gives this project.
* **Changed**: Licence and attribution says that only the authorization input's class description is OPA's, as NOTICE now does.
* **Changed**: the schema concept names the nine modules, with the decision log event and the status report.
* **Changed**: What the schema leaves out names only the configuration file and the discovery bundle, now that the decision log event and the status report are modelled.
* **Changed**: Where the model differs from OPA's JSON Schemas gives the fourth reason, the keys OPA's server leaves out of the authorization input.
* **Changed**: How the schema is written says how the authorization input, the decision log event and the status report are rendered.
* **Changed**: the adapt copy renames seven keys, `timestamp` among them.
* **Changed**: Example data covers the documents OPA's binary wrote, and the authorization input is no longer compared with OPA's schema.
* **Changed**: the upstream watch reports the Go files of the decision log event and the status report too.
* **Changed**: Take a new OPA release moves the capture script's image and captures OPA's documents again.
* **Changed**: Licence and attribution names the descriptions taken from OPA's JSON Schemas.
* **Changed**: The adapt copy says what `tests/test_schema_rules.py` compares, which imports nothing.
* **Changed**: What the schema leaves out names `v1/plugins/` and `v1/config/`, where the Go types are; `plugins/` and `config/` hold only aliases.
* **Prose**: reworded 9 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Changed**: the adapt copy renames the six keys LOKF defines with another meaning.
* **Changed**: the schema concept cites the umbrella for its imports.
* **Bootstrap**: the first concepts, derived from the schema project, its docs, tests and workflows.
* **Removal**: the dummy service the sidecar installs.
* **Initialization**: Scaffolded the LOKF bundle for opa with placeholder
  services. Real concepts to follow.
