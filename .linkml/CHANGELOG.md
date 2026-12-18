# Changelog

All notable changes to this project are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The `v0.0.0` tag is a baseline, not a release: it marks where versioning starts so the first real release is `0.1.0` rather than `1.0.0`. The schema stays below 1.0.0 until its shape settles, so a breaking change is a minor release.

## [Unreleased]

### Changed

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.78.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.77.0...v0.78.0).**

## [0.4.0] - 2026-12-16

### Added

- **`OpaManifest` has the optional boolean `generated`, which OPA v1.23.0 added to the bundle manifest, and the adapt copy renames it `openpolicyagent_generated`, since LOKF defines `generated` with another meaning.**

### Changed

- **OPA's tree is at release [v1.23.2](https://github.com/open-policy-agent/opa/releases/tag/v1.23.2) (commit `9ac2f8c`), merged unchanged, and the schema, its pins and the captured documents name it.**
- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.73.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.71.0...v0.73.0), which mends the failing daily sync and brings the new website style.**
- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.75.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.73.0...v0.75.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-sync.yaml`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-sync.sh`, `.lokf/justfile`, `website/assets/css/site.css`, `website/assets/js/site.js`, `website/content/browse/_content.gotmpl`, `website/hugo.toml`, `website/layouts/_partials/icon.html`, `website/layouts/_partials/nav-key.html`, `website/layouts/_partials/pager.html`, `website/layouts/_partials/sidebar.html`, `website/layouts/_partials/vendor.html`, `website/layouts/baseof.html`, `website/layouts/browse/section.html`, `website/layouts/home.html`, `website/layouts/home.llms.txt`, `website/pyproject.toml`, `website/scripts/prepare.sh`, `website/scripts/vendor.sh`, `website/uv.lock`, `.github/workflows/knowledge-website.yaml`, `website/assets/js/browse-worker.js`, `website/assets/js/browse.js`, `website/layouts/_partials/browse-classes.html`, `website/layouts/_partials/browse-named.html`, `website/layouts/_partials/quick-start.html`, `website/layouts/browse/page.html` and `website/scripts/data-db.py` here.
- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.76.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.75.0...v0.76.0).** The release changed `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-sync.sh`, `website/.gitignore`, `website/hugo.toml`, `website/layouts/_markup/render-codeblock-mermaid.html`, `website/layouts/_partials/vendor.html`, `website/scripts/build.sh`, `website/scripts/prepare.sh`, `website/scripts/vendor.sh` and `.github/workflows/knowledge-website.yaml` here.
- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.77.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.76.0...v0.77.0).** The release changed `.github/workflows/knowledge-librarian.yaml`, `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md`, `.lokf/scripts/knowledge-preflight.sh` and `.lokf/scripts/knowledge-sync.sh` here. The sync also wrote the template over a local edit of `.github/workflows/knowledge-website.yaml`.

## [0.3.3] - 2026-11-30

### Fixed

- **An upstream-watch report too long for an issue is cut below GitHub's limit, and the whole report goes on the run's summary page.**

### Changed

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.71.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.66.0...v0.71.0).** The sync also brings the release's workflows, which a scheduled sync holds for a person.

## [0.3.2] - 2026-11-16

### Changed

- **OPA's tree is at release [v1.22.4](https://github.com/open-policy-agent/opa/releases/tag/v1.22.4)** (commit `ba39415`), merged unchanged, and the schema, its pins and the knowledge bundle name it. None of the eight formats the schema renders changed between v1.22.2 and v1.22.4.

## [0.3.1] - 2026-11-16

### Fixed

- **Each GitHub release carries its changelog section as its body**: semantic-release asks for the notes again after the changelog commit, and `changelog-release.mjs notes` now answers with the promoted section instead of the empty Unreleased one.

### Changed

- **The release tools are in `.release/`**, outside `.github/`, where Dependabot's pull requests for them were refused.

## [0.3.0] - 2026-11-15

### Changed

- **The knowledge website is built with Hugo from the ktl-website templates**, set by `website/site.toml`, in place of the Astro site.
- **The bundle's sidecar and the website's tools require Python 3.11 or later**, as KTL's templates do.

### Security

- **The sidecar copies are at Knowledge Trust Ladder [v0.66.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/blob/v0.66.0/CHANGELOG.md), and `.lokf/pyproject.toml` pins `ktl==0.66.0`**, which the librarian installs its skill from.

## [0.2.0] - 2026-11-07

### Added

- **The schema as RDF Turtle and the merged schema**, in `project/rdf/` and `project/linkml/`, from `just gen-rdf` and `just gen-merged-schema`.

## [0.1.0] - 2026-11-07

### Added

- **The first release: a LinkML schema of eight of the JSON formats OPA v1.22.2 defines.** It renders the IR plan, the bundle manifest and the authorization input from OPA's JSON Schemas; the capabilities, built-in function metadata and version index from OPA's data files and Go types; and the decision log event and status report from OPA's Go structs. `scripts/opa_to_linkml.py` writes every module. Tests compare the schema's verdicts with OPA's JSON Schemas, and validate documents OPA's binary wrote.
- **A KTL v0.62.0 sidecar** with a knowledge bundle, the adapt copy `.lokf/schema/opa.yaml`, the knowledge website and a weekly watch of OPA's releases.

### Changed

- **The LinkML project moved from `linkml/` to `.linkml/`**, and OPA's README and workflows are as OPA v1.22.2 has them.

### Removed

- **The five SSSOM sets** to D3FEND, DPV, ISO 27001, OSCAL and SLSA, which a language model matched, with the script that copied them into the schema.

## [0.0.0] - 2026-11-07

### Added

- **The baseline**: this fork's merge of OPA v1.22.2, which the `v0.0.0` tag marks.
