# Release contract

Candidate `v0.2.1` is prepared for an immutable tag and the default-branch
workflow. It runs locked tests, lint, validation and package builds; publishes
`linux/amd64` and `linux/arm64`; emits checksums; enables BuildKit SBOM and
maximum provenance; adds a GitHub OCI attestation; and qualifies the exact
`image@sha256:digest` before creating the GitHub release.

The qualifier checks platforms, OCI labels, SBOM/provenance attestations,
non-root image user, healthcheck, read-only execution, healthy `/health`, denied
unauthenticated runtime routes, and accepted authenticated routes.

These checks are executable evidence. Governance remains draft, 0% rollout,
active, unrated, and qualification unverified.

This version-only preparation does not authorize creating the tag, dispatching
the release workflow or updating mutable OCI aliases. Existing `v0.2.0` remains
unchanged. Source fixes are merged, but 0.2.1 artifact/provenance and managed
acceptance evidence must be collected for the newly published bytes after
separate approval. Publishing through the existing workflow also moves `0.2`
and `latest`; registry catalog promotion remains a separate gate.
