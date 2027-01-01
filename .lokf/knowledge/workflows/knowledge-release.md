---
type: Service
id: https://w3id.org/lmodel/datatype/knowledge/workflows/knowledge-release
genre: reference
title: Knowledge Release (knowledge-release.yaml)
description: "The Knowledge Release workflow, `.github/workflows/knowledge-release.yaml`: dispatched with a release's tag, or started by a published release once `KNOWLEDGE_RELEASE_ENABLED` is true, it attaches the bundle zip, the domain schema as `schema-<tag>-datatype.yaml` with its checksum, and an evidence table to the release when the bundle or the schema changed or `force` is set; once `KNOWLEDGE_M365_ENABLED` is true it also attaches one Copilot skill zip per `.lokf/m365/` instructions file, and on a public repository each asset carries a signed build-provenance attestation."
resource: .github/workflows/knowledge-release.yaml
sources:
  - id: knowledge-release.yaml
    resource: .github/workflows/knowledge-release.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-01T13:54:38Z"
status: draft
---

# Knowledge Release (knowledge-release.yaml)

`.github/workflows/knowledge-release.yaml` is the workflow named "Knowledge Release". It is a copy of the ktl-sidecar template. It runs when dispatched by hand with a `tag`, and on each published release once the repository variable `KNOWLEDGE_RELEASE_ENABLED` is `true`.[^knowledge-release.yaml] Its `pack` job, under a read-only token, validates and packs the bundle zip, the schema copy as `schema-<tag>-datatype.yaml` with its `.sha256`, and an evidence table as `evidence-<tag>-datatype.tsv` with its `.sha256`, one row per concept's `generated` record and `verified` event. Once the repository variable `KNOWLEDGE_M365_ENABLED` is `true` and the host has installed `.lokf/m365/`, it also packs one Microsoft 365 Copilot skill zip per instructions file there.[^knowledge-release.yaml] It skips a release whose bundle and schema match the last one, unless `force` is set. Its `attach` job alone can write: it attaches the assets to the release, and on a public repository also attaches each asset's signed build-provenance attestation as `provenance-<tag>-datatype.intoto.jsonl`.[^knowledge-release.yaml]

[^knowledge-release.yaml]: .github/workflows/knowledge-release.yaml, the header comment, the on key and the jobs
