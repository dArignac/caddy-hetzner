# Tasks: CI/CD Pipeline & Documentation

- [x] Task: Create GitHub Actions workflow `.github/workflows/docker.yml`
  - Acceptance: Triggers only on `push` to `main` and `pull_request` to `main`. PRs build `linux/amd64,linux/arm64` with `push: false` and `contents: read`. `main` pushes compute semver via `mathieudutour/github-tag-action@v6.2` (`dry_run: true`, `default_bump: false`, `commit_analyzer_preset: conventionalcommits`), and when `new_tag != ''`, log in to `ghcr.io`, build and push multi-arch images with tags `X.Y.Z`, `X.Y`, `X`, `latest`, and create the Git tag + GitHub Release via `softprops/action-gh-release@v2`.
  - Verify: `python3 -c "import yaml; yaml.safe_load(open('.github/workflows/docker.yml'))"` exits 0; inspect triggers, permissions, and conditions.
  - Files: `.github/workflows/docker.yml`

- [x] Task: Create `README.md`
  - Acceptance: Outlines that this is a Caddy Docker image with `github.com/caddy-dns/hetzner/v2`; documents `docker run`, `docker compose`, and `Caddyfile` usage; lists ports (`80/tcp`, `443/tcp`, `443/udp`), volumes (`/data`, `/config`, `/etc/caddy/Caddyfile`), and environment variables (`HETZNER_API_TOKEN`, `LIBDNS_HETZNER_TOKEN`); documents CI/CD pipeline behavior, required `GITHUB_TOKEN` permissions (`contents: write`, `packages: write`), and all GitHub Actions used.
  - Verify: Review `README.md` against all spec success criteria and verify accuracy against `Dockerfile` and `.github/workflows/docker.yml`.
  - Files: `README.md`

- [x] Task: Verify Docker build and workflow configuration
  - Acceptance: Workflow YAML is valid; local `docker build -t caddy-hetzner:local .` succeeds and `caddy list-modules` includes `dns.providers.hetzner` (if Docker daemon is running).
  - Verify: Run YAML validation and `docker build` / `caddy list-modules` commands.
  - Files: `Dockerfile`, `.github/workflows/docker.yml`, `README.md`
