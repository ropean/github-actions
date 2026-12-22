# Scan Image GitHub Action

A reusable workflow that scans an image [build-image.yml](build-image.yml.md) pushed, for the vulnerabilities found since it was built. It builds and deploys nothing. [Project Hub](https://github.com/ropean/project-hub) starts it with the Scan button of a project's live version.

- The same Trivy, database (at most a day old) and rules as the build's scan: HIGH and CRITICAL vulnerabilities that have a fix fail it
- The report is the log of the step "Scan the image (trivy)". When there are any, the step "Vulnerabilities found" fails; any other failing step means the scan did not work. Project Hub tells them apart by that step's name: do not rename it

## Usage

Project Hub gives this file filled in (`GET <deploy URL>/workflows/scan?format=yaml`). It belongs on the repository's **default branch**: GitHub starts a workflow by hand only from there.

```yaml
name: Scan
run-name: 'Scan ${{ inputs.image_tag }}'
on:
  workflow_dispatch:
    inputs:
      image_tag:
        description: 'Commit whose image is scanned'
        required: true
        type: string
jobs:
  scan:
    uses: ropean/github-actions/.github/workflows/scan-image.yml@v1
    with:
      image_tag: ${{ inputs.image_tag }}
    permissions:
      contents: read
      packages: read
```

## Inputs

| Input       | Required | Description                                      |
| ----------- | -------- | ------------------------------------------------ |
| `image_tag` | Yes      | The image's tag: the full hash of its commit     |

No secret is needed: the image is pulled with the run's own `GITHUB_TOKEN`.
