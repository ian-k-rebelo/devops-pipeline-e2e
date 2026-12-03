# devops-pipeline-e2e

A minimal web application (Flask, served by gunicorn) delivered through a secure, end-to-end
pipeline: Git, GitHub Actions, Docker and Kubernetes. The application is deliberately small (`/`
and `/health`): the work is the pipeline around it, built as a company would build it, and
documented with the reason for each decision.

> Personal portfolio project by Ian Rebelo. The CI and supply chain security stage is complete;
> see [Status](#status).

## What the pipeline guarantees

- **Nothing reaches `main` without a pull request** whose required checks pass: the tests, the
  image (built once, smoke-tested and scanned), the tool images, the lint and the title of the
  pull request; code scanning (CodeQL) blocks new alerts of high severity.
- **Every dependency is pinned:** GitHub Actions by commit, images by digest, Python libraries by
  version and hash (pip-compile), Go modules by `go.sum`, checked against the Go checksum
  database. Dependabot proposes the updates after a cooldown of 7 days.
- **The tools are verified before they are trusted:** each tool image of the CI and the Lint is
  compared with the official release of the tool.
- **Two scanners, Trivy and Grype,** check the image on every pull request, and every day the
  images of `main` and of the latest release, with a written policy for exceptions (OpenVEX, at
  most 30 days). Trivy also looks for secrets, and a failed daily scan opens an issue.
- **The published image is the one that was tested,** pushed by digest and signed: build
  provenance and SBOM attestations (Sigstore).
- **No stored secrets, least privilege:** the workflows only use the short-lived token that GitHub
  creates for each run, read-only by default (a job gets more only when it needs it), and sign
  without keys, with the identity of the workflow.
- **The final image only runs the application:** built in two stages, it has the libraries and
  the code, no pip, and runs as an unprivileged user.

How and why, with the runbook for a failed scan: [docs/ci-security.md](docs/ci-security.md).

## The published image

`ghcr.io/ian-k-rebelo/devops-pipeline-e2e`, tagged `X.Y.Z` and `X.Y` for each release, and
`sha-<commit>` and `main` for each commit on `main` (never `latest`). Releases are immutable: their
tag and assets cannot change. Verify the image before you use it:
[docs/ci-security.md, section 5](docs/ci-security.md#5-verifying-the-published-image).

The image contains third-party software (Debian, Python and the Python libraries) under their own
licenses, listed in its SBOM.

## Run locally (kind)

Runs the whole stack on a local Kubernetes cluster ([kind](https://kind.sigs.k8s.io/)): the Flask
application behind an Envoy Gateway, over HTTPS only, with a certificate issued by an internal CA
(cert-manager).

### Prerequisites

| Tool | Tested version |
|---|---|
| Docker | 29.9.0 |
| kind | v0.33.0 |
| kubectl | v1.37.1 |
| Kubernetes (kind node image) | v1.37.0 |
| Helm | v4.3.1 |
| [cloud-provider-kind](https://github.com/kubernetes-sigs/cloud-provider-kind) | v0.12.0 |

No `sudo` is needed: your user only needs to be able to run Docker. kustomize does not need to be
installed: `deploy-local.sh` builds, in a container, the pinned version of `tools/go/go.mod`, the
one the Lint validates the manifests with.

### Get the code

```bash
git clone https://github.com/ian-k-rebelo/devops-pipeline-e2e.git
cd devops-pipeline-e2e
```

All the commands below are run from the repository root.

`cloud-provider-kind` gives the Gateway an external IP. Keep it running in a separate terminal:

```bash
cloud-provider-kind --gateway-channel disabled --enable-default-ingress=false --enable-lb-tunnel=false
```

### 1. Create the cluster

```bash
kind create cluster --config kind/cluster.yaml
```

Creates the `devops-pipeline-e2e` cluster (1 control-plane and the worker nodes defined in
`kind/cluster.yaml`) and switches kubectl to the `kind-devops-pipeline-e2e` context.

### 2. Install the platform

```bash
./scripts/install-platform.sh
```

Installs, with pinned versions, the CRDs and the controllers of Envoy Gateway and cert-manager
(Helm). Safe to run more than once. Refuses to run against any context other than
`kind-devops-pipeline-e2e`.

### 3. Deploy

```bash
./scripts/deploy-local.sh
```

Builds the application image, loads it into the kind nodes, applies the platform resources
(`platform/`: Gateway, internal CA, gateway certificate) and the application
(`k8s/overlays/local`), rendered with the pinned kustomize, and waits until everything is ready.

### Test it

```bash
IP=$(kubectl get gateway public -n gateway -o jsonpath='{.status.addresses[0].value}')
HOST=app.devops-pipeline-e2e.internal
kubectl get secret internal-root-ca -n cert-manager -o jsonpath='{.data.ca\.crt}' | base64 -d > /tmp/internal-root-ca.crt
curl --resolve "$HOST:443:$IP" --cacert /tmp/internal-root-ca.crt "https://$HOST/"
```

- `--resolve` sends the request to the Gateway's IP without editing `/etc/hosts`.
- `--cacert` trusts the internal root CA, so the certificate is verified (no `-k`/`--insecure`).
- Only HTTPS (port 443) is exposed; plain HTTP is not served.

### Notes and troubleshooting

- **Each build has its own image tag:** `local-<commit>-<image ID>`, with `-dirty` when `app/` has
  changes that are not committed. A code change gets a new tag, so the Pods are replaced; older
  images are removed from the kind nodes.
- **`gateway … configured` and `httproute … configured` on every deploy:** this changes nothing.
  `kubectl apply` sends again the lists to which the API server adds default values; the objects
  stay the same (`metadata.generation` does not change, and `kubectl diff -k platform` shows no
  difference).
- **The Gateway has no IP / `curl: (7)`:** `cloud-provider-kind` is not running.
- **`curl: (60)` certificate error after recreating the cluster:** each new cluster has a new root
  CA. Run the `kubectl get secret … > /tmp/internal-root-ca.crt` command again.
- **The scripts refuse to run:** kubectl is pointing to another cluster. Check with
  `kubectl config current-context`.

### Clean up

```bash
kind delete cluster --name devops-pipeline-e2e
```

Deletes the cluster and everything in it. Then stop `cloud-provider-kind` (Ctrl+C).

## Repository layout

| Folder | Contents |
|---|---|
| `app/` | The Flask application, its tests and Dockerfile, and its requirements (`.in` edited by hand, `.txt` written by pip-compile) |
| `k8s/` | The Kubernetes manifests of the application (kustomize: `base` and `overlays/local`) |
| `platform/` | The cluster platform: the Gateway, the internal CA and the gateway certificate (Envoy Gateway, cert-manager) |
| `kind/` | The configuration of the local cluster |
| `scripts/` | Install the platform and deploy to kind |
| `tools/` | The pinned tools of the CI and of the local checks, one folder per tool |
| `.github/workflows/` | CI, Lint, CodeQL, PR title, Tool images and Scheduled scan |
| `.github/scripts/` | The scripts the workflows run, which also run locally |
| `docs/` | CI and supply chain security: how it works, why, and the runbook |

## Status

| Stage | Status |
|---|---|
| The application, its container image, and a local Kubernetes cluster (kind, Envoy Gateway, cert-manager) | Done |
| CI and supply chain security | Done |
| Deployment to a cloud provider with infrastructure as code (Terraform) and configuration management (Ansible) | Planned |

## Security

Report vulnerabilities privately: see [SECURITY.md](SECURITY.md).

## License

Copyright 2026 Ian Rebelo. Licensed under the [Apache License, Version 2.0](LICENSE).
