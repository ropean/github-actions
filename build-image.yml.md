# Build Image GitHub Action

A reusable workflow that builds a project's Docker image, scans it with Trivy and pushes it to GitHub Container Registry as `ghcr.io/<owner>/<repo>:<commit>`. It is the build half of a deploy through [Project Hub](https://github.com/ropean/project-hub): the hub watches these runs, queues each finished build and starts [deploy-ssh.yml](deploy-ssh.yml.md) when the server has a free place.

## Features

### ✅ One Image per Commit

- Tagged with the full commit hash, never `latest`: a deploy names exactly what it runs
- `sha` builds any commit (the hub's "Build" button sends it); empty builds the run's own commit
- The Dockerfile gets the commit as the build argument `GIT_SHA`, so the app can say which one it runs (`ARG GIT_SHA`); one that does not ask for it is unaffected
- The registry is `ghcr.io`, or the one the variable `IMAGE_REGISTRY` names (deploy-ssh.yml reads it too): Project Hub's local simulation (`pnpm test:sim`) uses its own

### ✅ Scanned before Pushed

- Loaded locally, scanned with Trivy (HIGH and CRITICAL with a fix available fail the build), pushed only when clean
- A push the registry fails is tried again, up to 3 times
- The Trivy database is fetched once a day and kept in the GitHub Actions cache

### ✅ Fast Rebuilds

- Docker layers kept in the GitHub Actions cache (`type=gha`)

### ✅ Everything Pinned

- Actions by commit SHA, Trivy by version and digest, the runner by version (`ubuntu-24.04`)
- Nothing upgrades by itself: an upgrade is a commit here, and it reaches the callers when the tag `v1` moves to it

## Usage

### Basic Usage (what Project Hub gives you)

> The files Project Hub generates for a project are the reference: download them from the project's deploy API (`GET <deploy URL>/workflows/build?format=yaml` and `/workflows/deploy?format=yaml`, its overview's `setup` says the steps) or copy them from the project's GitHub card. The example below follows them; where they differ, the hub's file wins.

`.github/workflows/build.yml` in the project:

```yaml
name: Build
on:
  push:
    branches: [main]
    paths-ignore: ['docs/**', '**.md']
  workflow_dispatch:
    inputs:
      sha:
        description: Commit to build (empty: the newest of the branch)
        required: false
        type: string
jobs:
  build:
    uses: ropean/github-actions/.github/workflows/build-image.yml@v1
    with:
      sha: ${{ inputs.sha }}
    permissions:
      contents: read
      packages: write
    secrets: inherit
```

Project Hub gives this file filled in for each project. `v1` is the tested version: it moves once a project has deployed with a change (Project Hub, `docs/deployment.md`, Upgrading the workflows).

### Other Dockerfiles

```yaml
    with:
      dockerfile: Dockerfile
      context: .
      timeout_minutes: 45
```

## Inputs

| Input             | Required | Default                    | Description                                              |
| ----------------- | -------- | -------------------------- | -------------------------------------------------------- |
| `sha`             | No       | the run's commit           | The commit to build                                      |
| `dockerfile`      | No       | `deploy/docker/Dockerfile` | The Dockerfile, relative to the repository root          |
| `context`         | No       | `.`                        | The build context                                        |
| `timeout_minutes` | No       | `30`                       | How long the build may take                              |

## Outputs

| Output  | Description                                              |
| ------- | -------------------------------------------------------- |
| `image` | The image without its tag (`ghcr.io/<owner>/<repo>`, lowercase) |
| `tag`   | The image's tag (the full commit hash)                   |

## Permissions

The calling job needs `contents: read` and `packages: write` (the image is pushed with the run's own `GITHUB_TOKEN`). No secret is needed to build.

## Recommended Settings

- **Do not cancel builds** (`concurrency` with `cancel-in-progress`): Project Hub supersedes an older finished build itself when a newer one finishes, and a cancelled build is lost work.
- **`paths-ignore`** for docs, so a README change builds nothing.
- **Delete old images** in the package settings (or keep the last few): the deploy removes old images from the server, not from the registry.

## Notes

- Why no `actions/cache` or `docker/setup-buildx-action`: fewer third-party actions to pin. A builder is created with `docker buildx create`, and the Trivy database is cached through BuildKit's `type=gha` cache, keyed by the day.
- The run's summary shows the image and the result; the scan report is the scan step's log. No secret is shown.
