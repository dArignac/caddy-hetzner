# Spec: Automated Dependency Updates & Version Pinning — V1

> Relates to [SPEC-ci-pipeline-and-readme](../SPEC-ci-pipeline-and-readme/spec.md) (promotes the deferred V2 item *"Automated Caddy upstream update checks"* and hardens action/image pinning).

## Objective
Ensure `Dockerfile` uses a pinned, recent Caddy base image (version tag + SHA256 digest) and all GitHub Actions in `.github/workflows/` are pinned to immutable full commit SHAs, with automated dependency updates via Dependabot:
- **Patch & Minor updates**: Automatically approved and merged via GitHub Actions once PR checks (`Build Docker Image (PR)`) pass.
- **Major updates**: Kept open for manual review, automatically assigned to `darignac`, with release notes / changelog summary outlined in the PR.

## Tech Stack
- **Dependency Updates**: GitHub Dependabot (`.github/dependabot.yml`)
  - `docker` ecosystem for `Dockerfile`
  - `github-actions` ecosystem for `.github/workflows/`
- **Automation Workflow**: GitHub Actions (`.github/workflows/dependabot-auto-merge.yml`)
  - `dependabot/fetch-metadata` (pinned to commit SHA) to classify semver update type (`semver-patch`, `semver-minor`, `semver-major`)
  - GitHub CLI (`gh`) for enabling auto-merge, approving minor/patch PRs, and assigning major PRs to `darignac`
- **Container Base Images**: `caddy:<version>-builder@sha256:<digest>` and `caddy:<version>@sha256:<digest>` (latest stable Caddy 2.x release at implementation time)

## Commands
Local validation commands:
```bash
# Validate YAML syntax for Dependabot config and GitHub Actions workflows
python3 -c "import yaml; [yaml.safe_load(open(f)) for f in ['.github/dependabot.yml', '.github/workflows/docker.yml', '.github/workflows/dependabot-auto-merge.yml']]"

# Build the Docker image locally with pinned base images
docker build -t caddy-hetzner:local .

# Verify Caddy includes the Hetzner DNS module
docker run --rm caddy-hetzner:local caddy list-modules | grep hetzner
```

## Project Structure
```text
.
├── .github/
│   ├── dependabot.yml                        # Dependabot config for docker & github-actions
│   └── workflows/
│       ├── docker.yml                        # Existing build/release workflow (actions pinned to commit SHAs)
│       └── dependabot-auto-merge.yml         # Auto-merge minor/patch PRs; assign major PRs to darignac
├── Dockerfile                                # Pinned Caddy builder & runtime images (tag + sha256 digest)
└── specs/
    ├── SPEC-ci-pipeline-and-readme/          # Existing V1 CI/CD & README spec
    └── SPEC-dependency-updates-and-pinning/
        └── spec.md                           # This specification
```

## Code Style
- **Dockerfile**: Pin both stages with explicit semver tag and immutable SHA256 digest:
  ```dockerfile
  FROM caddy:2.10.2-builder@sha256:<digest> AS builder
  ...
  FROM caddy:2.10.2@sha256:<digest>
  ```
- **GitHub Actions YAML**: 2-space indentation, every `uses:` pinned to a full 40-char commit SHA with a trailing version comment:
  ```yaml
  - name: Checkout repository
    uses: actions/checkout@<40-char-sha> # v7.0.0
    with:
      persist-credentials: false
  ```
- **Least-privilege permissions**: Explicit `permissions:` blocks at workflow and job level; `pull_request_target` restricted strictly to `github.actor == 'dependabot[bot]'`.

## Testing Strategy
- **YAML & Schema Validation**: Parse `.github/dependabot.yml` and all `.github/workflows/*.yml` with `python3 -c "import yaml; ..."` to ensure valid syntax.
- **Pinning Audit**: Verify zero unpinned tags (`:latest`, `:builder`, `@vN`) remain in `Dockerfile` and `.github/workflows/*.yml`.
- **Docker Build Verification**: Run `docker build -t caddy-hetzner:local .` and `caddy list-modules | grep hetzner` (if Docker daemon is available).
- **Workflow Logic Review**: Verify `dependabot-auto-merge.yml` handles `semver-patch`, `semver-minor`, and `semver-major` paths safely without exposing `GITHUB_TOKEN` to untrusted PR code.

## Boundaries
- **Always**:
  - Pin all Docker base images in `Dockerfile` to an explicit semver tag + `@sha256:<digest>`.
  - Pin all GitHub Actions in `.github/workflows/*.yml` to a full 40-char commit SHA with `# vX.Y.Z` comment.
  - Gate `dependabot-auto-merge.yml` strictly on `github.actor == 'dependabot[bot]'`.
  - Use `fix(deps)` commit prefix for `docker` updates (so Caddy base image updates trigger a new `caddy-hetzner` patch release on `main`) and `ci(deps)` prefix for `github-actions` updates (so CI-only updates do not publish a new Docker image).
  - Configure a supply-chain cooldown (e.g., `cooldown` in `dependabot.yml`) to avoid immediately pulling freshly published, potentially compromised releases.
- **Ask first**:
  - Changing the Caddy image variant (e.g., switching to `-alpine` if standard Debian/Ubuntu-based `caddy` is used, or vice versa).
  - Modifying repository settings (e.g., enabling "Allow auto-merge" or "Allow GitHub Actions to create and approve pull requests" in GitHub repo settings).
- **Never**:
  - Auto-merge `semver-major` updates.
  - Commit static PATs or secrets; use built-in `GITHUB_TOKEN`.
  - Check out untrusted PR head code inside a `pull_request_target` workflow.

## Success Criteria
1. `Dockerfile` uses pinned recent Caddy semver tags with `@sha256:` digests for both `builder` and runtime stages (no `:latest` or bare `:builder`).
2. All `uses:` entries in `.github/workflows/docker.yml` and `.github/workflows/dependabot-auto-merge.yml` are pinned to 40-character commit SHAs with version comments.
3. `.github/dependabot.yml` is configured for both `docker` and `github-actions` ecosystems on a regular schedule, with `fix` commit prefix for `docker` and `ci` commit prefix for `github-actions`, and supply-chain cooldown configured.
4. `.github/workflows/dependabot-auto-merge.yml` runs on Dependabot PRs:
   - For `version-update:semver-minor` and `version-update:semver-patch`: approves (if needed) and enables auto-merge (`squash`) so the PR merges once CI (`Build Docker Image (PR)`) passes.
   - For `version-update:semver-major`: assigns the PR to `darignac` and ensures the change summary / release notes are surfaced without auto-merging.
5. All YAML files parse cleanly and `Dockerfile` builds cleanly (when Docker is available).

## Out of Scope (Deferred)
- **Container vulnerability scanning (Trivy/Grype) & SBOM/Cosign signing** — remains deferred to a separate security-hardening spec.
- **Automated `xcaddy` Go module (`caddy-dns/hetzner/v2`) dependency updates** — `Dockerfile` installs it via `xcaddy build --with github.com/caddy-dns/hetzner/v2` without a `go.mod`; pinning/updating Go plugin versions is deferred unless a `go.mod` is introduced.

## Open Questions
1. **GitHub Repo Settings**: Auto-merge (`gh pr merge --auto`) requires **"Allow auto-merge"** to be enabled in GitHub Repository Settings → General → Pull Requests, and auto-approval requires **"Allow GitHub Actions to create and approve pull requests"** under Settings → Actions → General. Should we assume you will enable those in repo settings (or do you prefer direct `gh pr merge` after a workflow check if auto-merge is off)?
2. **Merge Strategy & Commit Prefix**: Are you happy with **squash merge** (`--squash`) for Dependabot PRs, using `fix(deps): ...` for `Dockerfile` updates (triggering a patch release of `caddy-hetzner`) and `ci(deps): ...` for `github-actions` updates (skipping a Docker release)?
3. **Cooldown Window**: Is a **3-day** (or **7-day**) Dependabot cooldown acceptable as a supply-chain security measure before PRs are opened?
