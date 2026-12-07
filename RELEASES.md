# Release projection

This repository retains historical release verification records and public specification snapshots. New executable binary releases are no longer published here. Existing tags and historical artifacts are not changed by this policy.

## Release identity

One authoritative version/revision must bind all public release material:

- canonical source revision;
- release tag/version;
- `testule --version`;
- artifact names;
- man-page version/date metadata where applicable;
- SHA-256 checksums;
- provenance/attestation metadata;
- SBOM identity;
- Nix package metadata.

A projection is rejected when these disagree.

## Historical public release contents

The historical runtime archive contains at minimum:

```text
bin/testule
share/man/man1/testule.1
```

The historical release also publishes:

- SHA-256 checksum manifest;
- provenance/attestation binding the artifact to the canonical source revision and build workflow;
- SBOM where deterministic tooling supports it;
- release notes and compatibility/migration notes when required;
- the public specification snapshot applicable to the release.

## Post-package inspection

Release validation occurs against the constructed artifact, not only the source tree. The release fails if the public artifact includes unintended material such as:

- implementation source not explicitly classified public;
- credentials or secret material;
- private corpora or protected verifier fixtures;
- repository `.git` state;
- local caches/state;
- development-only tests and fixtures not needed at runtime;
- host-specific configuration or private paths.

## Historical artifact verification

To verify an already-built historical release bundle locally:

```sh
python3 scripts/verify-canonical-release.py \
  /path/to/canonical-release-payload \
  <version> \
  <canonical-40-char-commit>
```

The verifier is intentionally **artifact-only**. It never fetches the private
canonical repository. It requires exactly the canonical runtime archive,
public-contract archive, `SHA256SUMS`, `provenance.json`, and
`buildinfo.txt`; rejects unexpected archive members, links, traversal, and
extra payload files; verifies both archive digests; validates the exact
provenance identity; checks the projected contract manifest; and requires the
runtime and public-contract copies of `testule(1)` to be byte-identical.

The first successful canonical payload is `0.1.0-alpha.2`, built from canonical
commit `879e6f7a0a74ece2c12fcc4a7b16d05387b832ea`. Its runtime SHA-256 is
`a5cabc19d233e84fbd880cdcdbcdc682f51141c31e39f0677ac1a144cdf02cec`.
The historical community release is retained; the proposed public binary flake is no longer a delivery objective.

## Security

Repository visibility does not protect any source that was previously public. Historical Testule implementation source is treated as disclosed. The private-canonical topology is a forward-looking exposure boundary, not retroactive secrecy.

Signing/attestation keys or credentials are never copied into this repository. Prefer managed/keyless provenance when the release pipeline adds signing.


## First artifact projection: 0.1.0-alpha.2

The checked-in records under `release/v0.1.0-alpha.2/` document the historical projection. `scripts/verify-public-release-assets.sh` checks the existing published payload; the former promotion helper is removed from the current source tree. No new public executable upload is part of this contract. Historical refs retain the old helper; do not invoke it. This change does not revoke authenticated publication authority. Verify live tag/release identities and repository permissions separately before treating operational publication as disabled.
