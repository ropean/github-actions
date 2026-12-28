# Deploy via SSH GitHub Action

A reusable workflow that deploys a built image (or a build run's artifact) to a server over SSH. It is the deploy half of a deploy through [Project Hub](https://github.com/ropean/project-hub): the hub starts it with `workflow_dispatch` when the server has a free place, and the run takes that place, pulls the project's env files from the hub, runs the deploy, waits until it is healthy and reports the result.

## Features

### ✅ A Queue per Server

- The first step on the server takes a place from the hub (a lease, `POST /leases`), renewed every 30 seconds, given back with the result at the end
- When the hub cannot be reached, a local lock (`flock`) lets one deploy run at a time, and the log says so
- The files copied (the compose file, the artifact) land in the run's own folder (`.incoming/<run>` under the deploy path) and are put in place only once the place is held: a deploy still running is never changed under it

### ✅ Makes its own Folder

- The deploy path is created when it is missing, and made writable for the SSH user (the folder itself, not what is in it), through `sudo` when that user may use it without a password; otherwise the deploy fails and says what to do once on the server

### ✅ Env Files from the Hub

- Every env file of the project, pulled with `format=dotenv` into temporary files (mode 600) and put in place only when all of them arrived
- A missing required value fails the deploy and keeps the old files; values are never printed
- One that did not change is left alone. A container that mounts one that did (`./app.env:/app/.env:ro`) and was not made again is restarted, so the application reads it; other containers are not touched
- A mounted env file belongs to the user the image runs as (`USER`, best a number), mode `0400` (`0440` when the SSH user is not root)

### ✅ Exactly this Commit

- Write `image: ${APP_IMAGE:-<name>:local}` on the services that run the project's image: the deploy puts `APP_IMAGE=ghcr.io/<owner>/<repo>:<commit>` into `.env`, so a plain `docker compose up` on the server means this deploy. Any number of compose files (`include:`), and other images (a database) stay as they are
- Compose files that do not use `APP_IMAGE`: every `image:` line of `compose_file` is set to that image instead
- `COMPOSE_FILE` in `.env` chooses which compose files run
- After a successful deploy, this project's older images are removed (`docker rmi`; images still in use are kept, and with the variable `KEEP_NEWEST_IMAGE` set to `true` the one made last too, so deploying it again downloads nothing)

### ✅ Several Instances of One Image

- Each instance is an environment of its own: its folder, `.env`, `app.env` and key. `NAME_SUFFIX` in its `.env` (empty, or a hyphen and lower-case letters or digits: `-staging`) keeps it apart, when the compose file's `name:`, `container_name`, network and volume names end in `${NAME_SUFFIX:-}`; another form of suffix fails the deploy
- A compose project of the same name that belongs to another folder fails the deploy (`<name> already runs from <folder>: set another NAME_SUFFIX`), instead of taking over its containers and volumes. A folder moved on purpose: `docker compose down` in the old one first (named volumes stay)

### ✅ Checks the Settings First

- A service with the label `project-hub.check-config: <command>` runs that command once with the new image and the new env files (`docker compose run --rm --no-deps -T <service> <command>`, 120 seconds at most) before the deploy command starts. Not 0: the deploy fails and the container that runs is not touched
- The command is what comes after the image's `ENTRYPOINT`: `check-config` when that is the application, `dist/server/index.js check-config` when it is `node`. The deploy prints no value of an env file; what the command prints is in the log, so it must not either
- Without the label nothing is checked

### ✅ Puts the Files Back

- A failure before the deploy command starts (an image that cannot be pulled, an env file refused, settings refused, the run stopped) puts back the compose files, `.env` and the other env files, with their owner and mode, and removes those that were not there before
- With an artifact, its own files are not put back (they can be large), only the compose file and the env files
- Once the deploy command has started, the new files stay

### ✅ Says Why it Failed

- The image is pulled before anything changes: one that is gone (deleted, never pushed, no access) fails the deploy with that reason
- The reason (an image that cannot be pulled, an env file refused, not healthy in time) is sent with the lease (`DELETE /leases/{id}?result=failed&reason=...`), and the hub shows it on the deploy
- An artifact past its retention days: the hub checks before it starts the deploy and fails it with that reason; a run that fails before the server is reached is named by its failed step

### ✅ Healthy or Failed

- Waits until every compose container is healthy (or running, without a health check), checking every 2 seconds, then prints `docker compose ps`; on timeout it prints the logs and fails

- Warns, without failing, when a container keeps data in a volume without a name (64 hex digits): it is left behind when the container is made again

### ✅ Nothing Private in Public

- Hosts, user names, ports and paths live in the GitHub environment's secrets and variables, which Project Hub writes; the summary shows no host

## Usage

### Docker (what Project Hub gives you)

> The files Project Hub generates for a project are the reference: download them from the project's deploy API (`GET <deploy URL>/workflows/build?format=yaml` and `/workflows/deploy?format=yaml`, its overview's `setup` says the steps) or copy them from the project's GitHub card. The example below follows them; where they differ, the hub's file wins.

`.github/workflows/deploy.yml` in the project:

```yaml
name: Deploy
on:
  workflow_dispatch:
    inputs:
      image_tag:
        required: true
        type: string
      build_run_id:
        required: true
        type: string
      hub_deployment:
        required: true
        type: string
jobs:
  deploy:
    uses: ropean/github-actions/.github/workflows/deploy-ssh.yml@v1
    with:
      environment: US-West
      image_tag: ${{ inputs.image_tag }}
      ref: ${{ inputs.image_tag }}
      build_run_id: ${{ inputs.build_run_id }}
      hub_deployment: ${{ inputs.hub_deployment }}
    permissions:
      contents: read
      actions: read
    secrets: inherit
```

Do not start it by hand or on push: Project Hub sends the dispatch, with the deploy number that holds the place.

### Without Docker (an artifact)

The build uploads an artifact (keep it short: `retention-days: 1` to `3`); the deploy copies it to the deploy path and runs a command:

```yaml
jobs:
  deploy:
    uses: ropean/github-actions/.github/workflows/deploy-ssh.yml@v1
    with:
      environment: US-West
      build_run_id: ${{ inputs.build_run_id }}
      artifact_name: site
      hub_deployment: ${{ inputs.hub_deployment }}
      files: ''
      command: sudo systemctl restart my-app
      health: none
    permissions:
      contents: read
      actions: read
    secrets: inherit
```

Name the artifact in the project's GitHub settings on the hub (Artifact): the hub then gives you this file, checks the artifact is still there before each deploy, and fails it with the reason when it has expired: build again. The artifact is fetched with `gh run download` (the run's own token, `actions: read`), which does what `actions/download-artifact` with `run-id` does without another action to pin.

## Inputs

| Input                    | Required | Default                                                     | Description                                                  |
| ------------------------ | -------- | ----------------------------------------------------------- | ------------------------------------------------------------ |
| `environment`            | No       | `US-West`                                                   | The GitHub environment holding the secrets and variables     |
| `image_tag`              | No       | `''`                                                        | The image tag to deploy (the commit); empty with an artifact |
| `ref`                    | No       | `image_tag`, else the run's commit                          | The commit the files to copy come from                       |
| `build_run_id`           | No       | `''`                                                        | The build run whose artifact is deployed                     |
| `artifact_name`          | No       | `''`                                                        | The artifact of `build_run_id` to copy to the server         |
| `hub_deployment`         | No       | `''`                                                        | The hub's deploy number; empty: take a free place            |
| `files`                  | No       | `deploy/docker/docker-compose*.yml`                         | Files to copy to the deploy path (patterns, comma separated) |
| `strip_components`       | No       | `2`                                                         | Leading folders removed from the copied files' paths         |
| `compose_file`           | No       | `docker-compose.yml`                                        | The compose file that runs, unless `.env` has `COMPOSE_FILE` |
| `command`                | No       | `docker compose pull && docker compose up -d --remove-orphans` | The deploy command, run in the deploy path               |
| `health`                 | No       | `compose`                                                   | `compose`: wait until healthy; `none`: do not wait           |
| `health_timeout_seconds` | No       | `120`                                                       | How long to wait for healthy                                 |
| `queue_timeout_seconds`  | No       | `600`                                                       | How long to wait for a free place without `hub_deployment`   |
| `command_timeout`        | No       | `15m`                                                       | How long the whole server script may run                     |

## Secrets and Variables (written by Project Hub)

Project Hub writes these into the project's GitHub environment when the project is set up or the server's settings change (Settings → Deploy targets → the server):

| Name               | Kind     | Description                                                    |
| ------------------ | -------- | -------------------------------------------------------------- |
| `SSH_HOST`         | Secret   | The server                                                     |
| `SSH_USERNAME`     | Secret   | The user the deploy logs in as                                 |
| `SSH_PRIVATE_KEY`  | Secret   | Its private key                                                |
| `SSH_PORT`         | Secret   | Optional, `22` without it                                      |
| `GHCR_PAT`         | Secret   | Optional: a token with `read:packages`, for private images     |
| `HUB_DEPLOY_KEY`   | Secret   | The project's server deploy key (permissions `read`, `env`, `queue`) |
| `SSH_DEPLOY_PATH`  | Variable | The deploy folder on the server                                |
| `HUB_DEPLOY_URL`   | Variable | The project's deploy URL on the hub                            |
| `KEEP_NEWEST_IMAGE` | Variable | Optional: `true` keeps the project's newest image after a deploy, in use or not |

## Recommended Settings

- **No `concurrency` with `cancel-in-progress`** on the deploy: the hub's queue decides what runs; a cancelled deploy would hold its place until the lease expires.
- **Short artifact retention** (1 to 3 days) for non-Docker builds.
- The server user needs Docker (or the rights the `command` needs), `curl`, `sed`, `awk`, `flock` and `timeout` (coreutils).

## Notes

- Every action is pinned by commit SHA, and drone-ssh (the binary `appleboy/ssh-action` runs) by version.
- The lease is given back in a `trap`, so a failing step still reports `failed`; a run that dies without it loses its place when the lease expires (120 seconds).
