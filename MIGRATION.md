# Incremental Migration Guide: Adding Zarf & Verification Evidence

This guide explains how maintainers of an existing open-source project can adopt Zarf packaging and Sigstore verification evidence **without rewriting or breaking their existing build jobs**.

## Why Incremental Adoption?

Many projects already have a working CI workflow that runs tests, builds a container image, and pushes it to a registry like `ghcr.io` or Docker Hub. Rewriting that entire pipeline slows down adoption and risks breaking current users.

With the **additive workflow pattern** shown in this repository:
1. Your existing workflow (`.github/workflows/existing-build.yml`) stays **100% untouched**.
2. A single new workflow (`.github/workflows/zarf-evidence-addon.yml`) runs after the existing build finishes.
3. The additive workflow reuses the exact immutable container image digest (`@sha256:...`) already pushed by CI, wraps it in a Zarf package with Kubernetes manifests and Syft SBOMs, signs it with Sigstore keyless OIDC, generates SLSA build provenance, and publishes the evidence.

---

## Step-by-Step Migration (1 Additive Workflow File)

### Step 1: Add Kubernetes Deployment Manifests and `zarf.yaml`

Place your Kubernetes manifests in `deploy/` and add a `zarf.yaml` using `apiVersion: zarf.dev/v1beta1`:

```yaml
apiVersion: zarf.dev/v1beta1
kind: ZarfPackageConfig
metadata:
  name: your-project-name
  version: 0.1.0
components:
  - name: app
    manifests:
      - name: app-manifests
        namespace: app
        files:
          - deploy/deployment.yaml
          - deploy/service.yaml
    images:
      - name: ghcr.io/your-org/your-repo:latest
```

Important `v1beta1` notes:
- Do **not** add `required: true` to components in `zarf.dev/v1beta1` (`zarf dev lint .` rejects it; components are required by default unless `optional: true` is set).
- In `v1beta1`, each entry under `images:` is an object with a `name:` field.

### Step 2: Add `.github/workflows/zarf-evidence-addon.yml`

Use `workflow_run` to listen for completion of your existing build workflow (for example, `"Existing CI Build"`):

```yaml
on:
  workflow_run:
    workflows: ["Existing CI Build"]
    types: [completed]
  workflow_dispatch:
```

Set minimal required permissions on the additive workflow:

```yaml
permissions:
  contents: write      # Create GitHub Releases and upload evidence assets
  packages: write      # Publish full and skeleton Zarf packages to GHCR
  id-token: write      # Mint GitHub OIDC token for Sigstore keyless signing & SLSA
  attestations: write  # Publish SLSA Build Provenance via actions/attest-build-provenance
```

### Step 3: Reuse the Existing Image Digest (No Rebuild)

Instead of rebuilding the container image, look up the immutable `@sha256:...` digest from the completed build job (via `build-metadata` artifact or `docker buildx imagetools inspect`) and pin it into `zarf.yaml` and `deploy/deployment.yaml` using `yq`:

```bash
yq -i '.metadata.version = strenv(PKG_VERSION) | .components[0].images[0].name = strenv(IMAGE_REF)' zarf.yaml
yq -i '.spec.template.spec.containers[0].image = strenv(IMAGE_REF)' deploy/deployment.yaml
zarf dev lint .
```

### Step 4: Package, Sign, Attest, and Publish

1. **Create the Zarf package** (bundles manifests, digest-pinned image, and Syft SBOMs):
   ```bash
   zarf package create . -o dist --confirm
   ```
2. **Sign with Sigstore keyless OIDC** (creates `zarf.bundle.sig` inside the package):
   ```bash
   zarf package sign "${PKG_FILE}" --keyless --overwrite --confirm
   ```
3. **Attach transient supply chain metadata**:
   - SLSA Build Provenance via `actions/attest-build-provenance@v2`
   - Offline Sigstore trust root via `zarf tools trusted-root create --with-default-services --out dist/trusted_root.json`
   - Extracted SBOMs via `zarf package inspect sbom "${PKG_FILE}" --output dist/sboms`
   - Package OCI digest via `zarf package inspect digest "${PKG_FILE}"`
4. **Publish to GHCR** (`zarf package publish` does not take `--confirm`):
   ```bash
   zarf package publish "${PKG_FILE}" "oci://ghcr.io/${OWNER}"
   ```
   *(Note: `zarf package publish .` skeleton packaging only supports legacy `v1alpha1`; in `zarf.dev/v1beta1`, reusable remote components use `kind: ZarfComponentConfig` via `zarf component publish`.)*
5. **Attach assets to GitHub Release** using `gh release create` / `gh release upload`.

---

## Alternative: Using `workflow_call`

If your team prefers a single parent workflow instead of `workflow_run`, convert `zarf-evidence-addon.yml` to `on: workflow_call` with an `image_ref` input and invoke it as a downstream job (`needs: build-and-push`) in your existing workflow. The Zarf packaging, signing, and attestation steps remain identical.
