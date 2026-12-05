# Zarf Secure Software Delivery Handoff (PoC)

Proof-of-concept demonstrating verifiable release handoff using **Zarf `v1.1.0` (`zarf.dev/v1beta1`)**, **digest-pinned OCI images**, **Sigstore keyless signing**, and **SBOM extraction/conversion**.

## Included Reference Workflows
1. **Standalone Release** ([`.github/workflows/release-standalone.yml`](.github/workflows/release-standalone.yml)):
   Uses `zarf-dev/setup-zarf` to create a digest-pinned `v1beta1` package (`zarf.yaml`), signs it keyless via GitHub OIDC + Rekor, verifies the signature in CI, extracts/converts SBOMs to CycloneDX, snapshots `trusted-root.json`, and publishes to GHCR + GitHub Releases on `v*` tags.
2. **Incremental Pipeline Extension** ([`.github/workflows/release-incremental.yml`](.github/workflows/release-incremental.yml)):
   Leaves an existing `existing-build-publish` job untouched, consumes its output version and `@sha256:...` digest via `zarf dev template` (`zarf.tpl.yaml`), and layers Zarf packaging, keyless signing, and SBOM export as a downstream job.

## Consumer Verification
See [`CONSUMER_OFFLINE_VERIFY.md`](CONSUMER_OFFLINE_VERIFY.md) for online and air-gapped verification, SBOM inspection, and deployment steps.
