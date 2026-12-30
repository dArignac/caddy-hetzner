# caddy-hetzner

A multi-architecture (`linux/amd64`, `linux/arm64`) **Caddy** Docker image built with the [Hetzner DNS (`v2`)](https://github.com/caddy-dns/hetzner) plugin (`github.com/caddy-dns/hetzner/v2`) for automated ACME DNS-01 TLS certificate challenges via the Hetzner Cloud DNS API.

## Image

```bash
docker pull ghcr.io/darignac/caddy-hetzner:latest
```

## Usage

### 1. Configure your `Caddyfile`

Reference your Hetzner Cloud API token in your `Caddyfile` using `{env.HETZNER_API_TOKEN}`:

```caddyfile
example.com {
    respond "Hello from Caddy with Hetzner DNS!"

    tls {
        dns hetzner {env.HETZNER_API_TOKEN}
    }
}
```

Or configure it globally for all sites:

```caddyfile
{
    acme_dns hetzner {env.HETZNER_API_TOKEN}
}

example.com {
    respond "Hello from Caddy with Hetzner DNS!"
}
```

> **Note:** `github.com/caddy-dns/hetzner/v2` uses the **Hetzner Cloud DNS API** (Hetzner Console), not the legacy `dns.hetzner.com` panel. Ensure your API token is created in the Hetzner Cloud Console.

### 2. Run with `docker run`

```bash
docker run -d \
  --name caddy \
  --restart unless-stopped \
  -p 80:80 \
  -p 443:443 \
  -p 443:443/udp \
  -e HETZNER_API_TOKEN="your_hetzner_cloud_api_token" \
  -v ./Caddyfile:/etc/caddy/Caddyfile:ro \
  -v caddy_data:/data \
  -v caddy_config:/config \
  ghcr.io/darignac/caddy-hetzner:latest
```

### 3. Run with Docker Compose

```yaml
services:
  caddy:
    image: ghcr.io/darignac/caddy-hetzner:latest
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    environment:
      - HETZNER_API_TOKEN=your_hetzner_cloud_api_token
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config

volumes:
  caddy_data:
  caddy_config:
```

## Ports

| Port | Protocol | Purpose |
| --- | --- | --- |
| `80` | TCP | HTTP (and ACME HTTP-01 / automatic HTTPS redirects) |
| `443` | TCP | HTTPS (TLS) |
| `443` | UDP | HTTP/3 (QUIC) |

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `HETZNER_API_TOKEN` | Yes (when using `{env.HETZNER_API_TOKEN}`) | Hetzner Cloud API token passed to `dns hetzner {env.HETZNER_API_TOKEN}` in the `Caddyfile`. |
| `LIBDNS_HETZNER_TOKEN` | Optional | Implicit fallback environment variable read by `libdns/hetzner/v2` if `dns hetzner` is configured without an explicit token argument. |

## Volumes

| Path | Purpose |
| --- | --- |
| `/etc/caddy/Caddyfile` | Caddy configuration file |
| `/data` | Persistent storage for TLS certificates and ACME state |
| `/config` | Persistent storage for Caddy's autosaved JSON config |

## CI/CD Pipeline & Releases

The GitHub Actions workflow in [`.github/workflows/docker.yml`](.github/workflows/docker.yml) automates verification, versioning, and publishing:

- **Pull Requests targeting `main`**: Builds the multi-arch Docker image (`linux/amd64`, `linux/arm64`) with `push: false` to verify the `Dockerfile` compiles without errors.
- **Pushes to `main`**:
  - Evaluates [Conventional Commits](https://www.conventionalcommits.org/) since the last tag.
  - When a semantic version bump is triggered (`fix:` → patch, `feat:` → minor, `BREAKING CHANGE` / `!` → major), it builds and pushes the multi-arch image to `ghcr.io/darignac/caddy-hetzner` with tags `X.Y.Z`, `X.Y`, `X`, and `latest`, then creates the Git tag and GitHub Release.
  - Commits that do not trigger a version bump (such as `docs:`, `chore:`, `ci:`) skip publishing and release creation.

### Required Tokens & Permissions

No custom Personal Access Token (PAT) or repository secrets are required. The workflow uses the built-in `GITHUB_TOKEN` with explicit least-privilege permissions:

| Job | `GITHUB_TOKEN` Permissions | Purpose |
| --- | --- | --- |
| `build-pr` | `contents: read` | Check out repository code on pull requests |
| `release` | `contents: write`, `packages: write` | Create Git tags & GitHub Releases (`contents: write`) and push images to `ghcr.io` (`packages: write`) |

> **Package Visibility:** On the first push to `main`, GitHub Container Registry may default the new package to private. In the repository's **Packages** settings on GitHub, set `caddy-hetzner` visibility to **Public** so users can pull the image without authentication.

### GitHub Actions Used

| Action | Purpose |
| --- | --- |
| [`actions/checkout`](https://github.com/actions/checkout) (`v4`) | Checks out the repository (`fetch-depth: 0` on `main` for tag history) |
| [`mathieudutour/github-tag-action`](https://github.com/mathieudutour/github-tag-action) (`v6.2`) | Computes the next semantic version from conventional commits |
| [`docker/setup-qemu-action`](https://github.com/docker/setup-qemu-action) (`v3`) | Enables QEMU emulation for multi-arch (`linux/arm64`) builds |
| [`docker/setup-buildx-action`](https://github.com/docker/setup-buildx-action) (`v3`) | Configures Docker Buildx for multi-platform builds and GHA caching |
| [`docker/login-action`](https://github.com/docker/login-action) (`v3`) | Authenticates to `ghcr.io` using `GITHUB_TOKEN` |
| [`docker/metadata-action`](https://github.com/docker/metadata-action) (`v5`) | Generates OCI labels and semantic version image tags |
| [`docker/build-push-action`](https://github.com/docker/build-push-action) (`v6`) | Builds (and on `main` releases, pushes) the Docker image |
| [`softprops/action-gh-release`](https://github.com/softprops/action-gh-release) (`v2`) | Creates the Git tag and GitHub Release with generated changelog |

### Automated Dependency Updates & Pinning

- **Version Pinning**: Both stages in [`Dockerfile`](Dockerfile) are pinned to explicit Caddy semver tags with immutable `@sha256:` digests, and all GitHub Actions in [`.github/workflows/`](.github/workflows/) are pinned to full 40-character commit SHAs.
- **Dependabot ([`.github/dependabot.yml`](.github/dependabot.yml))**: Checks weekly for `docker` and `github-actions` updates with a 3-day supply-chain cooldown. `Dockerfile` updates use `fix(deps)` commits (triggering a new patch release of `caddy-hetzner`), while `github-actions` updates use `ci(deps)` commits (skipping unnecessary image releases).
- **Auto-Merge & Triage ([`.github/workflows/dependabot-auto-merge.yml`](.github/workflows/dependabot-auto-merge.yml))**:
  - **Patch & Minor updates**: Automatically approved and queued for squash auto-merge once `Build Docker Image (PR)` passes.
  - **Major updates**: Assigned to `@darignac` with a change summary for manual review and approval.

> **Required GitHub Repository Settings:** For auto-merge and auto-approval to work, enable **Allow auto-merge** under **Settings → General → Pull Requests**, and **Allow GitHub Actions to create and approve pull requests** under **Settings → Actions → General**.
