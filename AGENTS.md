# AGENTS.md

Helm charts for running [VibeXP](https://vibexp.io) on Kubernetes. Charts are published as cosign-signed OCI artifacts to `oci://ghcr.io/vibexp/charts`.

## Directory layout

- `charts/vibexp/` — VibeXP Helm chart (`Chart.yaml`, `values.yaml`, `values.schema.json`, `templates/`, `ci/*-values.yaml`, `README.md.gotmpl`, generated `README.md`).
- `ct.yaml` — `chart-testing` configuration (`target-branch: main`, `check-version-increment: true`).
- `.github/workflows/lint-test.yaml` — PR and `main` CI: Helm lint + template (Helm v3 & v4) + kubeconform, `helm-docs` drift check, `ct lint`, and `ct install` on kind.
- `.github/workflows/release.yaml` — On push to `main` (under `charts/**`), packages, pushes to `oci://ghcr.io/vibexp/charts`, signs with keyless `cosign`, and creates GitHub release `<chart>-<version>`.

## Local checks (matching CI)

```sh
# Lint and render every CI values case
for values in charts/vibexp/ci/*-values.yaml; do
  helm lint --strict charts/vibexp -f "$values"
  helm template vibexp charts/vibexp -n ci -f "$values" > "/tmp/vibexp-$(basename "$values")"
done

# Validate rendered manifests with kubeconform (v0.8.0, Kubernetes 1.30.0)
docker run --rm -v /tmp:/r ghcr.io/yannh/kubeconform:v0.8.0 \
  -strict -summary -kubernetes-version 1.30.0 \
  -schema-location default \
  -schema-location 'https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json' \
  /r/vibexp-default-values.yaml

# Regenerate chart README and verify no drift
docker run --rm -v "$PWD:/helm-docs" -u "$(id -u)" jnorwood/helm-docs:v1.14.2
git diff --exit-code -- '*.md'

# chart-testing lint and install (install requires a Kubernetes cluster, e.g. kind)
ct lint --config ct.yaml
ct install --config ct.yaml
```

## Git hooks

Install the local Git hooks once per clone:

```sh
pre-commit install --install-hooks
```

- **Commit stage (`pre-commit`)**: merge/case conflict checks, large file & private key checks, YAML/JSON validation (excluding Helm templates), `.env` file guard, `actionlint`, and branch protection on `main`.
- **Push stage (`pre-push`)**: `helm lint` + `helm template` + `kubeconform`, `helm-docs` README drift check, and `ct lint --config ct.yaml`.
- **Manual stage (`pre-commit run --hook-stage manual ct-install`)**: `ct install --config ct.yaml` against a local kind cluster.

Keep `.pre-commit-config.yaml` in sync whenever `.github/workflows/lint-test.yaml` changes.

## Conventions & gotchas

- **Always bump `version` in `Chart.yaml`** on any chart change (`ct lint` rejects changes without a SemVer bump). Bump `appVersion` when targeting a new VibeXP release.
- **Document values with `# --` comments** so `helm-docs` keeps `charts/vibexp/README.md` up to date; keep `values.schema.json` in sync with `values.yaml`.
- **Signature verification requires cosign v3+**: v2 cannot read the bundle format.
- **Never re-push an already released chart version**: `release.yaml` intentionally avoids overwriting an existing OCI digest.
