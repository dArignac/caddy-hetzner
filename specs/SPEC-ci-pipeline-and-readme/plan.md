# Implementation Plan: CI/CD Pipeline & Documentation

## 1. Major Components & Dependencies
1. **GitHub Actions Workflow (`.github/workflows/docker.yml`)**
   - Depends on: existing `Dockerfile`, `specs/SPEC-ci-pipeline-and-readme.md`
   - Contains two mutually exclusive jobs:
     - `build-pr` (`if: github.event_name == 'pull_request'`): `permissions: { contents: read }`. Checks out code, sets up QEMU and Docker Buildx, and builds `linux/amd64,linux/arm64` with `push: false` and GHA layer caching.
     - `release` (`if: github.event_name == 'push' && github.ref == 'refs/heads/main'`): `permissions: { contents: write, packages: write }`. Checks out full history (`fetch-depth: 0`), computes semver bump with `mathieudutour/github-tag-action@v6.2` (`dry_run: true`, `default_bump: false`, `commit_analyzer_preset: conventionalcommits`). If `new_tag != ''`: sets up QEMU & Buildx, logs in to `ghcr.io` with `GITHUB_TOKEN`, generates OCI metadata & semver tags (`X.Y.Z`, `X.Y`, `X`, `latest`) via `docker/metadata-action@v5`, builds and pushes multi-arch images via `docker/build-push-action@v6`, and creates the Git tag + GitHub Release via `softprops/action-gh-release@v2`.
2. **Project Documentation (`README.md`)**
   - Depends on: `Dockerfile`, `.github/workflows/docker.yml`
   - Documents:
     - Overview of the Caddy + `github.com/caddy-dns/hetzner/v2` Docker image.
     - Usage examples (`docker run`, `docker compose`, and `Caddyfile` snippet).
     - Exposed ports (`80/tcp`, `443/tcp`, `443/udp`) and persistent volumes (`/data`, `/config`, `/etc/caddy/Caddyfile`).
     - Environment variables (`HETZNER_API_TOKEN`, `LIBDNS_HETZNER_TOKEN`) and Hetzner Cloud DNS API (`v2`) requirement.
     - CI/CD pipeline behavior, required `GITHUB_TOKEN` permissions (`contents: write`, `packages: write`), GitHub Actions used, and note on GHCR package visibility.

## 2. Implementation Order
1. Create `.github/workflows/docker.yml` (can be created in parallel with `README.md`, but `README.md` references the exact workflow filename and action versions).
2. Create `README.md` aligned with `.github/workflows/docker.yml` and `Dockerfile`.
3. Validate YAML syntax, verify local Docker build (if Docker daemon is available), and cross-check all spec success criteria.

## 3. Risks & Mitigations
- **Risk**: `github-tag-action` pushing a tag before Docker build finishes, leaving an orphaned tag if the build fails.
  - **Mitigation**: Run `github-tag-action` with `dry_run: true` to compute `new_tag` and `changelog`, then push the Docker image, and finally let `softprops/action-gh-release@v2` create the Git tag + Release only after the push succeeds.
- **Risk**: Non-bumping commits (`docs:`, `chore:`, `ci:`) triggering unwanted patch releases.
  - **Mitigation**: Set `default_bump: false` and `commit_analyzer_preset: conventionalcommits` on `github-tag-action`.
- **Risk**: Multi-arch build (`linux/arm64`) failing or running slowly without QEMU/Buildx.
  - **Mitigation**: Include `docker/setup-qemu-action@v3` and `docker/setup-buildx-action@v3` with GHA build cache (`cache-from: type=gha`, `cache-to: type=gha,mode=max`).

## 4. Parallel vs. Sequential
- `.github/workflows/docker.yml` and `README.md` can be drafted in parallel once action versions and filenames are fixed.
- Verification (YAML check + Docker build check) runs sequentially after file creation.

## 5. Verification Checkpoints
- **Checkpoint 1**: `.github/workflows/docker.yml` passes YAML parsing and satisfies all trigger, permission, and conditional gating rules.
- **Checkpoint 2**: `README.md` covers all required sections (overview, ports, volumes, env vars, `Caddyfile`, CI/CD tokens & actions).
- **Checkpoint 3**: Local `docker build` succeeds and `caddy list-modules` shows `dns.providers.hetzner` (if Docker is available in this environment).
