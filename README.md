# Github Actions

A collection of reusable GitHub Actions for automating common development workflows.

## Actions

### Build Image

**File:** `.github/workflows/build-image.yml`  
**Documentation:** [build-image.yml.md](build-image.yml.md)

Builds a project's Docker image, scans it with Trivy and pushes it to GitHub Container Registry, tagged with the commit. The build half of a deploy through Project Hub.

### Scan Image

**File:** `.github/workflows/scan-image.yml`  
**Documentation:** [scan-image.yml.md](scan-image.yml.md)

Scans an image Build Image pushed, for the vulnerabilities found since. Builds and deploys nothing.

### Deploy via SSH

**File:** `.github/workflows/deploy-ssh.yml`  
**Documentation:** [deploy-ssh.yml.md](deploy-ssh.yml.md)

Deploys a built image (or a build run's artifact) to a server over SSH: takes a place in the hub's queue, pulls the env files, runs the deploy, waits until healthy and removes older images. Started by Project Hub.

## Examples

Workflows of single projects, to copy into a project's own `.github/workflows/`. GitHub does not run them here.

- `examples/desktop/release-desktop-apps.yml`: builds a Windows app when a version tag is pushed, and publishes it as a release.
- `examples/desktop/release-apps.yml`: publishes files as a release, started by hand.
- `examples/server/deploy-backend-ssh.yml`: builds a Node.js backend and restarts it on a server over SSH (PM2).
- `examples/server/deploy-frontend-ftp.yml`: builds a frontend and uploads it over FTP.
- `examples/server/deploy-github-pages.yml`: publishes a static site to GitHub Pages.
- `examples/server/deploy-to-cloudflare.yml`: deploys to Cloudflare.

New projects deploy through Project Hub with the workflows above, not with the server examples.

## Scoop

The workflow that updates the Scoop bucket is in [ropean/scoop](https://github.com/ropean/scoop/blob/main/.github/workflows/update-scoop-call.yml.md).

## License

This project is provided as-is. Please ensure your applications and repositories comply with their respective licenses.
