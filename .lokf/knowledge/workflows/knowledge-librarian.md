---
type: Service
id: https://w3id.org/lmodel/datatype/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge Librarian (knowledge-librarian.yaml)
description: "The Knowledge Librarian workflow, `.github/workflows/knowledge-librarian.yaml`: a daily schedule at 05:17 UTC that goes ahead only on the repository's own weekday (`KNOWLEDGE_LIBRARIAN_DAY`, else one the repository's numeric ID picks), and by hand. Once `KNOWLEDGE_LIBRARIAN_ENABLED` is true, it installs the ktl-librarian skill from the `ktl` package `.lokf/pyproject.toml` pins, runs an agent with it in a read-only job, and opens a review pull request from a separate job that runs no agent."
resource: .github/workflows/knowledge-librarian.yaml
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-01T13:54:38Z"
status: draft
---

# Knowledge Librarian (knowledge-librarian.yaml)

`.github/workflows/knowledge-librarian.yaml` is the workflow named "Knowledge Librarian". It is a copy of the ktl-sidecar template. Its schedule fires daily at 05:17 UTC, and a scheduled run goes ahead only on the repository's own weekday: `KNOWLEDGE_LIBRARIAN_DAY` when it names one, else the weekday the repository's numeric ID picks. It does nothing until the repository variable `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`. Its `earlier` job reads what became of the pull requests it opened before. Its `refresh` job, in the `knowledge-librarian` Environment and with a read-only checkout, installs the ktl-librarian skill from the `ktl` package that `.lokf/pyproject.toml` pins, held by hash in `.lokf/uv.lock`, runs the agent, and hands on a patch. Its `apply` job, on a runner the agent never shared, applies that patch with the default branch's pen and validates the result. Its `publish` job runs no agent: it checks the patch again and opens the review pull request.[^knowledge-librarian.yaml]

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment, the on key and the jobs
