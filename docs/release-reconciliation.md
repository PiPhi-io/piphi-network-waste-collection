# Release reconciliation

The authoritative release remains this repository's **v0.2.0 prerelease**,
commit `75f097f42514f1bd624151a6e8af0e11be1f431f`, published 2026-11-29.
Its existing tag and assets must not be replaced with later source bytes.
The Apps monorepo explicitly records this package's publishing mode as
`external`; a missing monorepo release tag does not mean the source release
is missing.

On inspection, the existing `0.2.0` OCI tag resolved to index
`sha256:d885d1f91f81c178c8f28a83187bcbd913c132b6554f21df0f1bd80760d248fd`,
with Linux amd64 and arm64 manifests and separate attestation manifests.
Index inspection alone is not signature/provenance verification or proof of
later fixes. Preserve this exact old reference for comparison and rollback.

## Source differences

The Apps snapshot `212cc259ac615949f2368a6346d10b1378a29288`
contains the following later work:

- Inactive saved-schedule deletion, from Apps commit
  `7608eede7348ece4c5738c3199bf34d596c2269f`.
- Persistent-volume and private inbound-token setup documentation.
- Separate experimental native pull-only code, routes, build tooling and tests.
- Monorepo-only deployment-review and package/build metadata.

This backport includes **deletion behavior, its regression tests,
Docker persistence/setup documentation and the runtime-volume/configuration-identity contract fixes below**.
It intentionally does not port native
pull-only delivery, monorepo metadata or support/admission changes.

Deletion first commits the selected durable row removal, then removes its
in-memory entry. An inactive saved configuration is removable; other saved
configurations are preserved; repeated removal returns false. Failed durable
deletion leaves the active configuration intact.

## Core mount contract

Real Linux Core HTTP acceptance rejected the released manifest before install:
its volume used `source`/`target`, but Core's typed `VolumeMappingModel` requires
`host`/`container`. The local JSON schema did not constrain `volumes`, so package
validation missed the mismatch.

The candidate manifest now uses `host`/`container`, and its local schema checks
these keys. The named volume remains `piphi-network-waste-collection-data` and
the mount target remains `/app/data`. No data is moved/deleted, no new mount
authority is granted, and Core's parser/security checks are not relaxed.
The old tag/manifest remain immutable; operators must use the reviewed new
source/release for this correction, not assume v0.2.0 was repaired in place.

## Configuration identity contract

After the mount correction, real Core import/install/start passed, but
configuration returned HTTP 400: `streams[].id` is an unsupported array selector,
not a top-level identity field. Core checks literal keys before persisting a
configuration.

The candidate now declares the stable root `id` in both `identity.fields`
and `config.identity_fields`, with a regression checking equality.
Stream membership is editable, not part of household configuration identity.
Runtime entities still use configuration ID plus stream ID, so adding a stream
does not rename an existing stream entity. No Core identity parser/hash behavior,
database schema or persisted data is rewritten by this correction.

The released manifest is unchanged. Normal Core configuration with that
manifest was rejected before persistence in this exercise; manually provisioned
or nonstandard existing records were not audited or migrated. Review such
records before adopting new source; do not silently recalculate stored hashes.

## Review and test-count correction

Independent technical review found no blocking correctness defect and identified
the conflicting `config.identity_fields` metadata, corrected above. This is not
formal GitHub approval.

The previously reported local 80-pass/10-skip result included tests from the
PEP 582 dependency directory `__pypackages__`. The package-owned suite contains
35 tests; the ten skips belonged to dependency TTY tests, not this app.
Pytest collection is now restricted to `tests`, so default CI/local invocation
cannot accidentally count dependency tests. No dependency versions or coverage
thresholds are changed by this collection setting.

## Publication boundary

The source fix was reviewed and merged without changing the released version.
The subsequent version-only candidate aligns metadata for **0.2.1**; it is not
published or qualified as a release. After separate approval, use the
repository's existing release workflow against a new immutable tag.
Do not overwrite v0.2.0 or create a duplicate Apps release.

Requalify that exact image digest for both declared architectures,
SBOM/provenance, authenticated runtime behavior, private persistence, restart
and deletion. Update the registry only from that approved artifact.
Local fixture tests or a monorepo development image are not proof that the
existing prerelease contains this fix.

Live municipality/provider support is not introduced: schedules remain
manually maintained. Publication, registry promotion and merges are separate
approval gates.
