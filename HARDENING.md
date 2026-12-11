<!-- markdownlint-disable -->

# Hardening Report: somaz94--compress-decompress/v1.16.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **somaz94--compress-decompress/v1.16.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml runs.image points to a mutable tag, not an immutable SHA256 digest: `image: docker://ghcr.io/somaz94/compress-decompress:v1.16.0`. Anyone who can push to that tag can change the image that consumers run. Pin it with a digest, e.g. `docker://ghcr.io/somaz94/compress-decompress@sha256:<digest> # v1.16.0`.

Locations:

- `action.yml:94`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/somaz94/compress-decompress:v1.16.0@sha256:54ae3b97ae65e4fabd0c64f8a6a1d2e0b9e326aa7a896fd41fb2f83e43e10807 (digest resolved via registry), keeping the docker:// scheme and the tag inline.

