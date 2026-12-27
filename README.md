# GitHub Actions

Reusable GitHub Actions workflows that build, scan and deploy Docker projects to a server over SSH, and examples to copy for other kinds of projects.

## Reusable workflows

Called from other repositories at the tag `v1`.

| Workflow | What it does | Documentation |
|----------|--------------|---------------|
| `build-image.yml` | Builds a Docker image, scans it with Trivy and pushes it to GitHub Container Registry, tagged with the commit | [Build image](build-image.yml.md) |
| `scan-image.yml` | Scans an image that was pushed earlier for vulnerabilities found since; builds and deploys nothing | [Scan image](scan-image.yml.md) |
| `deploy-ssh.yml` | Deploys an image, or the artifact of a build, to a server over SSH and waits until it is healthy | [Deploy via SSH](deploy-ssh.yml.md) |

### How they work together

1. A push to the project's release branch starts `build-image.yml`. An image with a HIGH or CRITICAL vulnerability that has a fix is not pushed.
2. Project Hub, the owner's private deployment center, queues the finished build and starts `deploy-ssh.yml` when the server has a free place.
3. The deploy fetches the env files, checks the settings with the new image, starts it and waits until it is healthy. A failure before the start leaves the running container as it was.
4. `scan-image.yml` can check the live image again at any time.

`build-image.yml` and `scan-image.yml` work without Project Hub. `deploy-ssh.yml` is made for it.

### Usage

Build an image on every push to `release`:

```yaml
name: Build

on:
  push:
    branches: [release]

jobs:
  build:
    uses: ropean/github-actions/.github/workflows/build-image.yml@v1
    permissions:
      contents: read
      packages: write
```

The Dockerfile is expected at `deploy/docker/Dockerfile`; the input `dockerfile` names another. A project in Project Hub does not write these files itself: it takes the ones the hub generates.

## Examples

Workflows of single projects, to copy into a project's own `.github/workflows/`. GitHub does not run them here. They are older and not maintained: check the triggers, the names and the versions of the actions before using one.

| Example | What it does |
|---------|--------------|
| [`server/deploy-backend-ssh.yml`](examples/server/deploy-backend-ssh.yml) | Builds a Node.js backend and restarts it on a server over SSH (PM2) |
| [`server/deploy-frontend-ftp.yml`](examples/server/deploy-frontend-ftp.yml) | Builds a frontend and uploads it over FTP |
| [`server/deploy-github-pages.yml`](examples/server/deploy-github-pages.yml) | Publishes a static site to GitHub Pages |
| [`server/deploy-to-cloudflare.yml`](examples/server/deploy-to-cloudflare.yml) | Builds a site and deploys it to Cloudflare Pages |
| [`desktop/release-desktop-apps.yml`](examples/desktop/release-desktop-apps.yml) | Builds a Windows app when a version tag is pushed and publishes it as a release |
| [`desktop/release-apps.yml`](examples/desktop/release-apps.yml) | Publishes files as a release, started by hand |

## Related: Scoop

[ropean/scoop](https://github.com/ropean/scoop) is the Scoop bucket for the Windows apps, and also holds the reusable workflow that updates it after a release: [update-scoop-call.yml](https://github.com/ropean/scoop/blob/main/.github/workflows/update-scoop-call.yml.md).

## Versions

Callers use the tag `v1`, so a change on `main` reaches them only when that tag is moved. Move it after the change has been tested, because every caller gets it with its next run. A change that callers have to adapt to gets a new tag (`v2`).

## Rules for changes

- GitHub finds workflows only directly in `.github/workflows/`, not in subfolders. Only reusable ones (`workflow_call`) belong there; workflows of a single project go to `examples/`.
- Do not rename a reusable workflow: other repositories call it by its file name.
- Pin every action, tool and image to an exact version (commit SHA or digest).
- This repository is public: no hosts, paths or secrets in it. The caller's secrets and variables hold them.
- The Trivy scan is the same in `build-image.yml` and `scan-image.yml`: change it in both.

## License

This project is provided as is. There is no license file; please respect the licenses of the actions it uses.
