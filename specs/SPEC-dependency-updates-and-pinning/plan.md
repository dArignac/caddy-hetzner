# Implementation Plan: Automated Dependency Updates & Version Pinning

## Major Components & Dependencies
1. **Docker Base Image Pinning (`Dockerfile`)**
   - Resolve the latest stable `caddy` 2.x tag (e.g., `2.x.y` and `2.x.y-builder`) and its multi-arch manifest list SHA256 digest from Docker Hub.
   - Update both `FROM` instructions in `Dockerfile` to `<image>:<tag>@sha256:<digest>`.
2. **GitHub Actions SHA Pinning (`.github/workflows/docker.yml`)**
   - Resolve the full 40-character commit SHA for each action currently used in `docker.yml` (`actions/checkout@v7`, `docker/setup-qemu-action@v4`, `docker/setup-buildx-action@v4`, `docker/login-action@v4`, `docker/metadata-action@v6`, `docker/build-push-action@v7`, `mathieudutour/github-tag-action@v7`, `softprops/action-gh-release@v3`) and annotate with `# vX.Y.Z`.
   - Add `persist-credentials: false` to `actions/checkout` in `build-pr` (least privilege).
3. **Dependabot Configuration (`.github/dependabot.yml`)**
   - Configure `docker` ecosystem (`/`) with `fix` commit prefix and 3-day cooldown.
   - Configure `github-actions` ecosystem (`/`) with `ci` commit prefix and 3-day cooldown.
   - Note: Dependabot automatically includes release notes / changelogs in PR descriptions.
4. **Dependabot Auto-Merge & Major Triage Workflow (`.github/workflows/dependabot-auto-merge.yml`)**
   - Trigger on `pull_request_target` (`opened`, `synchronize`, `reopened`) restricted to `github.actor == 'dependabot[bot]'`.
   - Never check out untrusted PR code.
   - Pin `dependabot/fetch-metadata` to its full 40-char commit SHA.
   - For `version-update:semver-minor` or `version-update:semver-patch`: approve PR (`gh pr review --approve`) and enable squash auto-merge (`gh pr merge --auto --squash`).
   - For `version-update:semver-major`: assign PR to `darignac` (`gh pr edit --add-assignee darignac`) and post a clear notice/comment highlighting that manual review & approval are required.
5. **Documentation Update (`README.md`)**
   - Briefly document the Dependabot + auto-merge setup and required GitHub repository settings ("Allow auto-merge" and "Allow GitHub Actions to create and approve pull requests").

## Implementation Order
1. Resolve exact Caddy tags/digests and GitHub Action commit SHAs (read-only lookup).
2. Update `Dockerfile` and `.github/workflows/docker.yml` (can be done in parallel).
3. Create `.github/dependabot.yml` and `.github/workflows/dependabot-auto-merge.yml` (can be done in parallel).
4. Update `README.md` with repo setting prerequisites & dependency update behavior.
5. Run verification suite (YAML syntax, pinning audit, `docker build` + `caddy list-modules`).

## Risks & Mitigations
- **Multi-arch digest mismatch**: Using a single-arch digest instead of the OCI/Docker manifest list digest would break `linux/arm64` or `linux/amd64` builds in `docker/build-push-action`. *Mitigation*: Use `docker buildx imagetools inspect` or Docker Hub v2 API to obtain the top-level multi-arch manifest list `sha256` digest.
- **Repository settings for auto-merge**: `gh pr merge --auto` and `gh pr review --approve` fail if "Allow auto-merge" or "Allow GitHub Actions to create and approve pull requests" are disabled in GitHub Settings. *Mitigation*: Document both settings clearly in `README.md` and the final summary.
- **`pull_request_target` security**: Runs with write token in base repo context. *Mitigation*: Gate strictly on `github.actor == 'dependabot[bot]'`, do not check out PR code, and use least-privilege permissions (`pull-requests: write`, `contents: write`).
