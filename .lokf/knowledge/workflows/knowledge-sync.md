---
type: Service
id: https://w3id.org/lmodel/datatype/knowledge/workflows/knowledge-sync
genre: reference
title: Knowledge sync (knowledge-sync.yaml)
description: "The Knowledge sync workflow, `.github/workflows/knowledge-sync.yaml`: daily at 04:10 UTC and by hand, it moves the sidecar's copies and the skills pin to the newest Knowledge Trust Ladder release through one pull request, opened with the `KNOWLEDGE_SYNC_TOKEN` secret, and holds a workflow change the release brings as an attachment for a person to apply by hand."
resource: .github/workflows/knowledge-sync.yaml
sources:
  - id: knowledge-sync.yaml
    resource: .github/workflows/knowledge-sync.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-01T13:54:38Z"
status: draft
---

# Knowledge sync (knowledge-sync.yaml)

`.github/workflows/knowledge-sync.yaml` is the workflow named "Knowledge sync". It is a copy of the ktl-sidecar template. It runs daily at 04:10 UTC and by hand, with an optional `tag`.[^knowledge-sync.yaml] Its `earlier` job reads the pin, the newest release and the last pull request. Its `sync` job, read-only, writes the copies that differ from that release's templates and hands the change on as a patch artifact. Its `lock` job checks that patch against the package index and has uv resolve its lock again.[^knowledge-sync.yaml] Its `publish` job, in the `knowledge-sync` Environment, takes the patch by its digest, applies it with the default branch's copy of the script, and pushes and opens or refreshes one pull request with the `KNOWLEDGE_SYNC_TOKEN` secret. A workflow change the release brings is held, not pushed: it is attached to the run as `knowledge-sync-workflows` and shown in the pull request for a person to apply by hand.[^knowledge-sync.yaml]

[^knowledge-sync.yaml]: .github/workflows/knowledge-sync.yaml, the header comment, the on key and the jobs
