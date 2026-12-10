# acme-gha-workflows

Reusable GitHub Actions workflows for the Acme reference platform. Every Acme repo calls these
instead of copying pipeline YAML, so a fix lands everywhere with one tag bump.

| Workflow | Used by | What it does |
|---|---|---|
| `terraform-static.yml` | modules, infrastructure | `fmt` → `validate` → `tflint` → `checkov` per directory |
| `floci-integration.yml` | modules, infrastructure | starts the [Floci](https://github.com/floci-io/floci) AWS emulator in the runner, runs the caller's `make ci-apply / ci-verify / ci-destroy` |
| `go-ci.yml` | app | `golangci-lint`, `go test -race` (integration tests use Testcontainers) |
| `container-publish.yml` | app | native amd64 + arm64 builds → manifest list → Trivy gate → CycloneDX SBOM → cosign keyless sign + attest |
| `k8s-validate.yml` | platform, deployments | `kustomize build` → `kubeconform` (incl. CRD schemas) → `kyverno apply` with the cluster's own policies |

Composite action: `.github/actions/floci-up` starts Floci on a shared Docker network (`acme`) so
emulated RDS/MSK containers and a k3d cluster can reach each other.

## Conventions

- Callers pin a major tag: `uses: yashpatilofficial/acme-gha-workflows/.github/workflows/go-ci.yml@v1`.
- Third-party actions are pinned to full commit SHAs (tag in a trailing comment); Renovate bumps them.
- Least privilege: workflows default to `contents: read`; jobs opt in to `packages: write` / `id-token: write`.
- No long-lived cloud keys. Real-AWS jobs use GitHub OIDC (`aws-actions/configure-aws-credentials` with a per-repo role).

## Releasing

```bash
git tag -f v1 && git push -f origin v1   # move the major tag after a reviewed change
git tag v1.x.y && git push origin v1.x.y # immutable reference
```
