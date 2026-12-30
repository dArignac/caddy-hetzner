# Spec: CI/CD Pipeline & Documentation — V1

## Objective
Automate building, versioning, and publishing of the `caddy-hetzner` Docker image to GitHub Container Registry (`ghcr.io/darignac/caddy-hetzner`) using GitHub Actions, and provide clear user and maintainer documentation in `README.md`.

### Goals
- Verify that the `Dockerfile` builds cleanly on every pull request targeting `main` without publishing.
- Automatically determine the next semantic version from conventional commits on `main`, create a corresponding Git tag and GitHub Release, and publish a multi-arch (`linux/amd64`, `linux/arm64`) Docker image to `ghcr.io/darignac/caddy-hetzner` when a version bump occurs.
- Provide a comprehensive `README.md` explaining what the image is (Caddy with `github.com/caddy-dns/hetzner/v2`), how to run it (ports, volumes, environment variables, `Caddyfile` example), and how the CI/CD pipeline works (required `GITHUB_TOKEN` permissions and GitHub Actions used).

## Tech Stack
- **Container**: Docker (`Dockerfile` using `caddy:builder` with `xcaddy` and `caddy:latest`)
- **CI/CD**: GitHub Actions
  - `actions/checkout` (v4)
  - `docker/setup-qemu-action` (v3) & `docker/setup-buildx-action` (v3) for multi-arch builds
  - `docker/login-action` (v3) for `ghcr.io` authentication
  - `docker/metadata-action` (v5) for OCI labels and semver tag generation
  - `docker/build-push-action` (v6) for building and pushing images
  - `mathieudutour/github-tag-action` (v6.2) for conventional-commit-based semantic versioning and Git tagging
  - `softprops/action-gh-release` (v2) for creating GitHub Releases on new tags
- **Registry**: GitHub Container Registry (`ghcr.io/darignac/caddy-hetzner`, public package)
- **Authentication**: Built-in `GITHUB_TOKEN` (no custom PAT required)

## Commands
Local verification commands:
```bash
# Build the Docker image locally
docker build -t caddy-hetzner:local .

# Verify Caddy includes the Hetzner DNS module
docker run --rm caddy-hetzner:local caddy list-modules | grep hetzner

# Validate YAML syntax of the GitHub Actions workflow (if yamllint or python3+yaml is available)
python3 -c "import yaml; yaml.safe_load(open('.github/workflows/docker.yml'))"
```

## Project Structure
```text
.
├── .dockerignore
├── .github/
│   └── workflows/
│       └── docker.yml          # CI/CD workflow for PR builds and main releases
├── Dockerfile                  # Existing multi-stage Caddy + Hetzner plugin build
├── LICENSE
├── README.md                   # User & maintainer documentation
└── specs/
    └── SPEC-ci-pipeline-and-readme.md  # This specification
```

## Code Style
- **GitHub Actions YAML**: 2-space indentation, pinned major action versions (e.g., `@v4`, `@v6`), explicit `permissions` block at workflow/job level following least privilege (`contents: write`, `packages: write` only on `main`; `contents: read` on PRs).
- **Workflow example snippet**:
```yaml
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

permissions:
  contents: read
```
- **Markdown (`README.md`)**: Clear headings, fenced code blocks with language identifiers (`bash`, `yaml`, `caddyfile`), tables for ports and environment variables.

## Testing Strategy
- **Local Docker Build**: Run `docker build -t caddy-hetzner:local .` and verify `caddy list-modules` includes `dns.providers.hetzner`.
- **Workflow Validation**: Validate `.github/workflows/docker.yml` YAML syntax and verify triggers, permissions, conditional push logic (`github.event_name == 'push' && github.ref == 'refs/heads/main'`), and conventional-commit bump gating (`new_tag != ''`).
- **PR Verification (CI)**: On pull requests to `main`, `docker/build-push-action` builds the image (`push: false`) to ensure the `Dockerfile` compiles cleanly without pushing to `ghcr.io`.

## Boundaries
- **Always**:
  - Restrict workflow triggers strictly to `main` branch pushes and pull requests targeting `main`.
  - Use `GITHUB_TOKEN` with minimal required permissions rather than storing static secrets.
  - Skip Docker publishing and GitHub Release creation on `main` when a commit does not trigger a semantic version bump (e.g., `docs:`, `chore:`, `ci:`).
  - Document all required `GITHUB_TOKEN` permissions, third-party GitHub Actions, ports (`80/tcp`, `443/tcp`, `443/udp`), volumes (`/data`, `/config`, `/etc/caddy/Caddyfile`), and environment variables (`HETZNER_API_TOKEN`, `LIBDNS_HETZNER_TOKEN`).
- **Ask first**:
  - Modifying the existing `Dockerfile` or `.dockerignore`.
  - Adding additional Caddy plugins or changing the base image.
- **Never**:
  - Commit secrets, API tokens, or personal access tokens.
  - Push images to `ghcr.io` on pull requests.

## Success Criteria
1. `.github/workflows/docker.yml` exists, is valid YAML, and triggers only on `push` to `main` and `pull_request` targeting `main`.
2. On pull requests, the workflow builds the Docker image for `linux/amd64,linux/arm64` with `push: false` and does not log in to or push to `ghcr.io`.
3. On `main` pushes, the workflow evaluates conventional commits since the last tag:
   - If a version bump (`feat`, `fix`, `BREAKING CHANGE` / `!`) is detected, it creates the semver Git tag, creates a GitHub Release, and builds + pushes `ghcr.io/darignac/caddy-hetzner` with semver tags (`X.Y.Z`, `X.Y`, `X`, `latest`) for `linux/amd64` and `linux/arm64`.
   - If no version bump is detected, it skips tagging, releasing, and pushing.
4. `README.md` exists and clearly documents:
   - Overview of the Caddy + Hetzner DNS (`v2`) Docker image.
   - Usage instructions (`docker run` and `docker compose`), including ports (`80/tcp`, `443/tcp`, `443/udp`), volumes, and environment variables (`HETZNER_API_TOKEN`, `LIBDNS_HETZNER_TOKEN`).
   - CI/CD pipeline behavior, required `GITHUB_TOKEN` permissions (`contents: write`, `packages: write`), and GitHub Actions used.
5. Local `docker build` and `caddy list-modules` verification pass (if Docker daemon is available in the environment).

## Out of Scope (Deferred)
- **Automated Caddy upstream update checks** (e.g., Dependabot or scheduled rebuilds when `caddy:latest` updates) — deferred to V2 to keep V1 focused on commit-driven releases.
- **Container image vulnerability scanning / SBOM / cosign signing** — deferred to V2.
- **Pre-release / beta tagging from non-main branches** — explicitly excluded as pipeline only runs on `main` and PRs.

## Open Questions
None — all requirements clarified.
