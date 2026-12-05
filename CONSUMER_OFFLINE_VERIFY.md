# Consumer & Offline Verification Guide

This guide shows what artifacts, verification evidence, and trust material must travel together from a release to an online or air-gapped consumer.

## 1. Required Handoff Bundle (for Air-Gap Transfer)
Carry these files across the boundary:
- `zarf-package-secure-handoff-demo-amd64-0.1.0.tar.zst` (contains `zarf.yaml`, SHA-256 checksums, `zarf.bundle.sig`, and embedded Syft SBOMs)
- `trusted-root.json` (optional; `zarf` embeds a Sigstore TrustedRoot, but bundling a release-time snapshot handles key rotations offline)
- `*.cdx.json` (optional CycloneDX SBOMs for external scanners before unpacking)

## 2. Verify Signature & Checksums Offline (Keyless GitHub OIDC)
```bash
zarf package verify zarf-package-secure-handoff-demo-amd64-0.1.0.tar.zst \
  --trusted-root trusted-root.json \
  --certificate-identity-regexp "^https://github.com/pbanakar/zarf-secure-handoff-poc/.github/workflows/release-standalone.yml@" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```
Expected output:
- `checksum verification status=PASSED`
- `signature verification status=PASSED`
- `verification complete status=SUCCESS`

## 3. Inspect & Convert Embedded SBOMs Offline
```bash
zarf package inspect sbom zarf-package-secure-handoff-demo-amd64-0.1.0.tar.zst --output ./sboms
```

## 4. Verify & Deploy to Kubernetes
```bash
zarf package deploy zarf-package-secure-handoff-demo-amd64-0.1.0.tar.zst \
  --verify \
  --trusted-root trusted-root.json \
  --certificate-identity-regexp "^https://github.com/pbanakar/zarf-secure-handoff-poc/.github/workflows/release-standalone.yml@" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  --confirm
```
