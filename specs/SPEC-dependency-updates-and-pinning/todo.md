# Tasks: Automated Dependency Updates & Version Pinning

- [x] **Task 1: Resolve latest Caddy 2.x tags, multi-arch digests, and GitHub Action commit SHAs**
  - Acceptance: Exact semver tag + multi-arch `@sha256:` digest obtained for `caddy:<version>-builder` and `caddy:<version>`, plus 40-char commit SHAs and exact version tags for all actions in `docker.yml` and `dependabot/fetch-metadata`.
  - Verify: All resolved SHAs/digests verified via `docker buildx imagetools inspect` / `git ls-remote` / GitHub API.
  - Files: (read-only lookup)

- [x] **Task 2: Pin `Dockerfile` base images**
  - Acceptance: `Dockerfile` uses `FROM caddy:<version>-builder@sha256:<digest> AS builder` and `FROM caddy:<version>@sha256:<digest>`. No `:latest` or bare `:builder`.
  - Verify: `docker build -t caddy-hetzner:local .` and `docker run --rm caddy-hetzner:local caddy list-modules | grep hetzner`.
  - Files: `Dockerfile`

- [x] **Task 3: Pin all GitHub Actions in `.github/workflows/docker.yml` to commit SHAs**
  - Acceptance: Every `uses:` in `docker.yml` is pinned to a 40-char commit SHA with `# vX.Y.Z` comment; `build-pr` checkout sets `persist-credentials: false`.
  - Verify: `python3 -c "import yaml; yaml.safe_load(open('.github/workflows/docker.yml'))"` and grep confirms no `@v` unpinned references.
  - Files: `.github/workflows/docker.yml`

- [x] **Task 4: Create `.github/dependabot.yml`**
  - Acceptance: Configures `docker` (`/`) with `fix` commit prefix and 3-day cooldown, and `github-actions` (`/`) with `ci` commit prefix and 3-day cooldown.
  - Verify: `python3 -c "import yaml; yaml.safe_load(open('.github/dependabot.yml'))"`.
  - Files: `.github/dependabot.yml`

- [x] **Task 5: Create `.github/workflows/dependabot-auto-merge.yml`**
  - Acceptance: Triggers on `pull_request_target` gated to `github.actor == 'dependabot[bot]'`; uses SHA-pinned `dependabot/fetch-metadata`; approves and enables `--auto --squash` merge for `semver-minor` and `semver-patch`; assigns major PRs to `darignac` without auto-merging.
  - Verify: `python3 -c "import yaml; yaml.safe_load(open('.github/workflows/dependabot-auto-merge.yml'))"` and grep confirms all `uses:` are SHA-pinned.
  - Files: `.github/workflows/dependabot-auto-merge.yml`

- [x] **Task 6: Document dependency automation & repo prerequisites in `README.md`**
  - Acceptance: `README.md` documents Dependabot updates, auto-merge for minor/patch, manual approval for major (`darignac`), and required GitHub repository settings.
  - Verify: Visual inspection of `README.md` links and formatting.
  - Files: `README.md`
