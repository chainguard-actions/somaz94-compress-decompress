<!-- markdownlint-disable -->

# Hardening Report: somaz94--compress-decompress/v1.15.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **somaz94--compress-decompress/v1.15.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA256 digest: `image: docker://ghcr.io/somaz94/compress-decompress:v1.15.1`. Anyone who can push to that tag can change what the action runs. Pin it to a digest, e.g. `docker://ghcr.io/somaz94/compress-decompress@sha256:<digest> # v1.15.1`.

Locations:

- `action.yml:104`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/somaz94/compress-decompress:v1.15.1@sha256:427655bf4251fc79fd28e547d2ef492d48faea06f023a2276a7838e4d4f6cd7c (digest looked up from the registry). The docker:// scheme and the tag are kept inline.

