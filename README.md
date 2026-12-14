# Zarf Incremental Pipeline POC (Workflow B)

This repository is a Proof of Concept (POC) for the **OpenSSF / Zarf Winter 2027 Mentorship Program** (*"Secure software delivery for OpenSSF projects"*).

It simulates an **already-existing open-source Go microservice** with an existing Docker build-and-push CI pipeline, and shows how maintainers can layer **Zarf packaging, Sigstore keyless signing, SLSA provenance, SBOM extraction, and Skeleton OCI packaging** on top **without rewriting or breaking their existing build jobs**.

---

## Architecture Overview

```mermaid
flowchart LR
    subgraph W1["1. Existing Build Job (Untouched)"]
        A1["Go Service + Dockerfile\n(cmd/server/main.go)"] --> A2["go test ./...\ndocker build-push-action"]
        A2 --> A3["Push Image to GHCR\nOutput @sha256 Digest"]
    end

    subgraph W2["2. Additive Zarf & Evidence Job (zarf-evidence-addon.yml)"]
        B1["Triggered by workflow_run\nFetch @sha256 Digest"] --> B2["Pin Digest in zarf.yaml & deploy/\nRun zarf dev lint ."]
        B2 --> B3["zarf package create\n(Manifests + Image + Syft SBOM)"]
        B3 --> B4["zarf package sign --keyless\n+ SLSA Provenance + trusted_root.json"]
        B4 --> B5["Publish Full & Skeleton OCI to GHCR\n+ GitHub Release Assets"]
    end

    subgraph C["3. Consumer Verification (Online or Offline)"]
        C1["Download Release / Pull OCI"] --> C2["zarf package verify\n(--trusted-root + OIDC Identity)"]
        C2 --> C3["gh attestation verify\n+ zarf package inspect sbom"]
        C3 --> C4["zarf package deploy\n(Connected or Air-Gapped K8s)"]
    end

    A3 --> B1
    B5 --> C1
```

---

## Repository Structure

| Path | Purpose |
| :--- | :--- |
| `cmd/server/main.go` | Tiny Go HTTP service exposing `/healthz` and `/` |
| `cmd/server/main_test.go` | Unit test for the `/healthz` endpoint |
| `Dockerfile` | Multi-stage distroless container build |
| `deploy/deployment.yaml`, `deploy/service.yaml` | Kubernetes Deployment and ClusterIP Service |
| `zarf.yaml` | Zarf package config (`zarf.dev/v1beta1`, no `required: true`) |
| `.github/workflows/existing-build.yml` | Simulates untouched legacy CI (builds and pushes Docker image to GHCR) |
| `.github/workflows/zarf-evidence-addon.yml` | Incremental Zarf + Sigstore + SLSA + SBOM + OCI + Release layer |
| `MIGRATION.md` | Step-by-step maintainer guide for incremental adoption |
| `VERIFY.md` | Consumer verification commands (Sigstore, SLSA, SBOM, offline air-gap) |

---

## Key Supply Chain Features Demonstrated

1. **Zero disruption to existing CI:** `existing-build.yml` has zero references to Zarf.
2. **Immutable digest pinning:** `zarf-evidence-addon.yml` resolves the exact `ghcr.io/<owner>/<repo>@sha256:...` digest without rebuilding the container image.
3. **Sigstore keyless signing (`zarf.bundle.sig`):** Uses GitHub Actions OIDC (`id-token: write`) and generates `trusted_root.json` for offline verification.
4. **Transient supply chain metadata:** Attaches SLSA Build Provenance (`actions/attest-build-provenance`), Syft SBOMs (`zarf package inspect sbom`), and OCI manifest digests (`zarf package inspect digest`).
5. **Full + Skeleton OCI packaging:** Publishes both the self-contained airgap package and a lightweight `<version>-skeleton` OCI package to GHCR.

---

## Local Validation

Run unit tests:

```bash
go test -v ./...
```

Lint the Zarf package definition (requires Zarf `v1.0.1` or newer):

```bash
zarf dev lint .
```

See [MIGRATION.md](./MIGRATION.md) for adoption instructions and [VERIFY.md](./VERIFY.md) for consumer verification steps.
