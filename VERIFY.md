# Consumer Verification Guide

This guide explains how downstream operators and users can retrieve a published release, verify its cryptographic evidence, inspect its SBOM, and deploy it in either a connected or offline (air-gapped) environment.

## 1. Retrieve the Release Assets

Replace `<TAG>` (for example, `v0.1.0`) and `<VERSION>` (for example, `0.1.0`) with the release you want to verify.

### Option A: Download from GitHub Releases (Recommended for Offline Transfer)

Download these assets from the GitHub Release page (or via `gh release download`):
- `zarf-package-zarf-incremental-pipeline-poc-amd64-<VERSION>.tar.zst` (contains manifests, digest-pinned image, Syft SBOMs, `checksums.txt`, and `zarf.bundle.sig`)
- `trusted_root.json` (Sigstore TrustedRoot for offline keyless verification)
- `package-digest.txt` (SHA-256 OCI digest of the Zarf package)
- `sboms.tar.gz` (extracted Syft SBOM files for standalone vulnerability scanning)

```bash
gh release download <TAG> --repo Amankumar-10012004/zarf-incremental-pipeline-poc
```

### Option B: Pull from GHCR OCI Registry

```bash
zarf package pull oci://ghcr.io/amankumar-10012004/zarf-incremental-pipeline-poc:<VERSION> -o .
```

To inspect or reuse only the manifests and metadata without downloading image blobs (Skeleton OCI Package):

```bash
zarf package pull oci://ghcr.io/amankumar-10012004/zarf-incremental-pipeline-poc:<VERSION>-skeleton -o ./skeleton
```

---

## 2. Verify the Zarf Package Sigstore Signature

Verify both the internal file checksums (`checksums.txt`) and the keyless Sigstore signature bundle (`zarf.bundle.sig`) pinned to this repository's additive CI workflow:

```bash
PKG_FILE="zarf-package-zarf-incremental-pipeline-poc-amd64-<VERSION>.tar.zst"

zarf package verify "${PKG_FILE}" \
  --trusted-root trusted_root.json \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  --certificate-identity-regexp "https://github.com/Amankumar-10012004/zarf-incremental-pipeline-poc/.github/workflows/zarf-evidence-addon.yml@refs/.*"
```

Expected result:
- `checksum verification status=PASSED`
- `signature verification status=PASSED`
- `verification complete status=SUCCESS`

---

## 3. Verify SLSA Build Provenance

Verify that the `.tar.zst` package was built by the official GitHub Actions workflow using `gh attestation verify`:

```bash
gh attestation verify "${PKG_FILE}" \
  --owner Amankumar-10012004
```

To enforce the exact source repository as well:

```bash
gh attestation verify "${PKG_FILE}" \
  --repo Amankumar-10012004/zarf-incremental-pipeline-poc
```

---

## 4. Inspect the Bundled SBOM and Digest

Extract the Syft JSON SBOMs directly from the Zarf package:

```bash
zarf package inspect sbom "${PKG_FILE}" --output ./sbom-out
```

Verify the deterministic OCI manifest digest of the local tarball against `package-digest.txt`:

```bash
zarf package inspect digest "${PKG_FILE}"
cat package-digest.txt
```

---

## 5. Offline (Air-Gapped) Deployment Checklist

When moving this release into a disconnected Kubernetes cluster, carry these exact files together across the air gap:
1. `zarf` CLI binary (`v1.0.1`)
2. `zarf-init-amd64-v1.0.1.tar.zst` (to initialize the target cluster if not already initialized)
3. `zarf-package-zarf-incremental-pipeline-poc-amd64-<VERSION>.tar.zst` (already bundles `zarf.yaml`, `checksums.txt`, `zarf.bundle.sig`, images, manifests, and SBOMs)
4. `trusted_root.json` (generated at release time via `zarf tools trusted-root create`)

Inside the air-gapped environment, verify and deploy without any internet connection:

```bash
zarf package verify "${PKG_FILE}" \
  --trusted-root trusted_root.json \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  --certificate-identity-regexp "https://github.com/Amankumar-10012004/zarf-incremental-pipeline-poc/.github/workflows/zarf-evidence-addon.yml@refs/.*"

zarf package deploy "${PKG_FILE}" \
  --verify=always \
  --trusted-root trusted_root.json \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  --certificate-identity-regexp "https://github.com/Amankumar-10012004/zarf-incremental-pipeline-poc/.github/workflows/zarf-evidence-addon.yml@refs/.*" \
  --confirm
```
