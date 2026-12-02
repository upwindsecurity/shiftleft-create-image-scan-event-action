# Upwind Security ShiftLeft Create Image Scan Event Action

**Using Bitbucket Pipelines instead of GitHub Actions?** This repo also
ships the same image scan as a Bitbucket pipe - see
[bitbucket/README.md](bitbucket/README.md).

## Overview

The Upwind Security ShiftLeft Create Image Scan Event Action enables seamless integration of Docker image vulnerability scanning into your CI/CD workflows. This action notifies the Upwind Console of a built image, scans it for vulnerabilities, and can optionally block the workflow or post the results back to a pull request.

Under the hood it downloads the `shiftleft` binary from the Upwind release bucket (authenticating with your Upwind credentials) and runs its `image` subcommand against the supplied Docker image.

## Prerequisites
- Supported runner architectures: `linux/amd64` and `linux/arm64`.
- OCI client: Ensure the GitHub runner has access to an OCI client (`docker`, `podman`, or `skopeo`) to pull and inspect images. The selected client must be installed and available on the `PATH`.
- Upwind Credentials: Obtain your Upwind Client ID and Client Secret for authentication.

## Inputs

Define the following inputs in your workflow to configure the action:

Inputs are passed to the scan as plain values and are never run as shell code. In `docker_image`, `additional_registries`, `commit_sha`, `repository` and `branch`, environment-variable references written as `$NAME` or `${NAME}` (for example `docker_image: app:${GITHUB_SHA}`) are still expanded. Other shell syntax, such as `$(...)` or `${NAME:-default}`, is passed through as literal text. Prefer `${{ github.sha }}`-style expressions where you can.

| Input                                  | Required | Default         | Description                                                                                                                         |
|----------------------------------------|----------|-----------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `upwind_client_id`                     | Yes      | –               | Your Upwind Client ID.                                                                                                              |
| `upwind_client_secret`                 | Yes      | –               | Your Upwind Client Secret.                                                                                                          |
| `docker_image`                         | Yes      | –               | The already-built Docker image to scan, residing on the same runner or with the full name of the registry                           |
| `docker_user`                          | No       | –               | Username for authenticating to the Docker registry.                                                                                 |
| `docker_password`                      | No       | –               | Password for authenticating to the Docker registry.                                                                                 |
| `pull_image`                           | No       | `true`          | Whether to pull the image. Set to `false` if the image is already available locally.                                                |
| `oci_layout`                           | No       | –               | Directory holding an OCI image layout to scan instead of pulling the image. Every platform in the layout gets its own scan unless `perform_multiarchitecture_image_scan` is `false`. See [Scanning a multi-platform image built on the runner](#scanning-a-multi-platform-image-built-on-the-runner). |
| `oci_client`                           | No       | `docker`        | Client used to pull the image. One of `docker`, `podman`, or `skopeo`. The binary must be installed and on the `PATH`.              |
| `additional_registries`                | No       | –               | Comma-separated list of additional registries to associate with the scanned image.                                                  |
| `output_json`                          | No       | `output.json`   | File location to write the JSON scan results to.                                                                                    |
| `output_sarif`                         | No       | –               | File location to write the scan result to as SARIF 2.1.0, for GitHub code scanning. See [GitHub Code Scanning](#github-code-scanning). Not written when empty. |
| `sarif_dockerfile`                     | No       | `Dockerfile`    | Repository path of the Dockerfile that SARIF findings point at, since a CVE has no file location of its own. |
| `commit_sha`                           | No       | `${GITHUB_SHA}` | SHA to associate with the build. Defaults to the `GITHUB_SHA` environment variable.                                                 |
| `repository`                           | No       | current repo    | Repository to attribute the scan to, as a clone URL (`https://github.com/owner/repo`). Defaults to the repository running the workflow. Set this when the scan runs somewhere other than the repository that built the image. |
| `branch`                               | No       | `${GITHUB_REF}` | Branch to attribute the scan to. Defaults to the ref running the workflow. Set alongside `repository` when scanning on behalf of another repository. |
| `upwind_uri`                           | No       | `upwind.io`     | Public Upwind URI domain name.                                                                                                      |
| `use_sudo`                             | No       | `true`          | Whether to invoke the scan with `sudo` so it can connect to the OCI client.                                                         |
| `perform_multiarchitecture_image_scan` | No       | `true`          | Whether to perform a multi-architecture image scan.                                                                                 |
| `block_on`                             | No       | –               | Block the workflow based on the Upwind scan recommendation. One of `do_not_deploy` or `deploy_with_caution`.                        |
| `enforce_block_policy`             | No       | `false`         | When `true`, fail the workflow (block the merge) when the Upwind backend decides the scan violates the PR-block policy. The threshold and severities are owned by the backend (currently: at least one introduced critical vulnerability). |
| `add_comment`                          | No       | `false`         | Whether to post a summary comment to a pull request when the scan completes. Requires `github_token`, `pr_number`, and `repo_name`. |
| `github_token`                         | No       | –               | GitHub token used to authenticate when posting the PR comment. Required when `add_comment` is `true`.                               |
| `pr_number`                            | No       | –               | Pull request number to comment on. Required when `add_comment` is `true`.                                                           |
| `repo_name`                            | No       | –               | The GitHub repository in `owner/repo` format. Required when `add_comment` is `true`.                                                |
| `main_branch`                          | No       | –               | Base/target branch to diff against (typically `github.event.pull_request.base.ref`). When set, introduced/resolved CVEs are computed against the latest scanned image of this branch instead of the previous scan. Requires that branch to have been scanned. |
| `pr_id`                                | No       | –               | Pull request identifier to associate with the scan.                                                                                 |
| `pr_link`                              | No       | –               | Pull request URL to associate with the scan.                                                                                        |
| `fail_on_scan_error`                   | No       | `false`         | Fail the step when the scan could not be completed at all (image could not be unpacked, build event rejected, SBOM upload failed, results unfetchable) or its results were not ready within `result_wait_seconds`. By default the error is reported and the workflow continues. |
| `result_wait_seconds`                  | No       | `120`           | How long to wait, in seconds, for scan results after the scan completes. The default is the scanner's own wait.                     |

Sensitive values such as `upwind_client_id`, `upwind_client_secret`, and `docker_password` should be stored securely using GitHub Secrets.

## Usage

To integrate the ShiftLeft scanning action into your GitHub workflow, include the following step:

```yaml
- name: Upwind Security ShiftLeft Scanning
  uses: upwindsecurity/shiftleft-create-image-scan-event-action@main
  with:
    upwind_client_id: ${{ secrets.UPWIND_CLIENT_ID }}
    upwind_client_secret: ${{ secrets.UPWIND_CLIENT_SECRET }}
    docker_image: 'your-docker-image:tag'
    docker_user: ${{ secrets.DOCKER_USER }}
    docker_password: ${{ secrets.DOCKER_PASSWORD }}
    pull_image: false
```

### Commenting on a pull request

Set `add_comment: true` to have the action post a Markdown summary of the scan (image, per-architecture status, and introduced CVEs grouped by severity) as a comment on a pull request. When `add_comment` is enabled, `github_token`, `pr_number`, and `repo_name` are all required — the action validates this up front and fails if any are missing.

```yaml
- name: Upwind Security ShiftLeft Scanning
  uses: upwindsecurity/shiftleft-create-image-scan-event-action@main
  with:
    upwind_client_id: ${{ secrets.UPWIND_CLIENT_ID }}
    upwind_client_secret: ${{ secrets.UPWIND_CLIENT_SECRET }}
    docker_image: 'your-docker-image:tag'
    pull_image: false
    add_comment: true
    github_token: ${{ secrets.GITHUB_TOKEN }}
    pr_number: ${{ github.event.pull_request.number }}
    repo_name: ${{ github.repository }}
```

The job needs `pull-requests: write` permission for the token to post the comment.

### Diffing against the base branch

By default the comment compares the scan against the image's previous scan. Set `main_branch` to the pull request's base branch to instead compute introduced/resolved CVEs relative to the latest scanned image of that branch. Pass `pr_id` and `pr_link` to associate the scan with the originating pull request. These values are typically sourced from the `github.event.pull_request.*` context:

```yaml
- name: Upwind Security ShiftLeft Scanning
  uses: upwindsecurity/shiftleft-create-image-scan-event-action@main
  with:
    upwind_client_id: ${{ secrets.UPWIND_CLIENT_ID }}
    upwind_client_secret: ${{ secrets.UPWIND_CLIENT_SECRET }}
    docker_image: 'your-docker-image:tag'
    pull_image: false
    add_comment: true
    github_token: ${{ secrets.GITHUB_TOKEN }}
    pr_number: ${{ github.event.pull_request.number }}
    repo_name: ${{ github.repository }}
    main_branch: ${{ github.event.pull_request.base.ref }}
    pr_id: ${{ github.event.pull_request.number }}
    pr_link: ${{ github.event.pull_request.html_url }}
```

The base branch must already have been scanned for the diff to be meaningful; otherwise all CVEs will appear as newly introduced.

## Scanning On Behalf Of Another Repository

By default the scan is attributed to the repository running the workflow, via
`GITHUB_REPOSITORY`. When the image is built in one repository but scanned in
another - a central scanning repository, or a workflow dispatched from
elsewhere - that default attributes every scan to the scanning repository, and
the source repository is lost.

Pass `repository` (and optionally `branch`) to attribute the scan to the
repository that actually built the image:

```yaml
- name: Upwind Security ShiftLeft Scan
  uses: upwindsecurity/shiftleft-create-image-scan-event-action@main
  with:
    upwind_client_id: ${{ secrets.UPWIND_CLIENT_ID }}
    upwind_client_secret: ${{ secrets.UPWIND_CLIENT_SECRET }}
    docker_image: ${{ inputs.image_name }}
    pull_image: false
    repository: ${{ github.server_url }}/${{ github.repository_owner }}/${{ inputs.repo }}
```

The value must be the repository's clone URL, matching the form Upwind stores
for onboarded repositories (`https://github.com/owner/repo`). A URL that matches
an onboarded repository is resolved to that repository, so the scan appears
alongside its source scans; a URL with no match is recorded as-is.

## Failing On Scan Errors

By default the action reports a scan that produced no result and lets the
workflow continue, so an infrastructure problem does not block a merge. In that
case the step prints a GitHub warning annotation instead of "Image scan
completed".

Set `fail_on_scan_error: true` to fail the step instead, for example when the
image could not be unpacked by the scanner:

```yaml
- name: Upwind Security ShiftLeft Scan
  uses: upwindsecurity/shiftleft-create-image-scan-event-action@main
  with:
    upwind_client_id: ${{ secrets.UPWIND_CLIENT_ID }}
    upwind_client_secret: ${{ secrets.UPWIND_CLIENT_SECRET }}
    docker_image: 'your-docker-image:tag'
    pull_image: false
    fail_on_scan_error: true
```

With `fail_on_scan_error: true`, the step also fails when the scan finishes but
its results are not ready within the wait window (120 seconds by default). The
scan still completes in Upwind and appears in the console. If your results
occasionally arrive late, raise the wait with `result_wait_seconds`:

```yaml
    fail_on_scan_error: true
    result_wait_seconds: 300
```

This is independent of `enforce_block_policy`, which fails the step on the
scan's findings rather than on the scan not running.

## Scanning a multi-platform image built on the runner

With `pull_image: false` the scanner reads the image from the local Docker
daemon, which reports a single platform, so only that platform is scanned. To
scan every platform of an image that was built on the runner and not pushed,
export the build as an OCI image layout and pass the directory as `oci_layout`:

```yaml
- name: Set up QEMU
  uses: docker/setup-qemu-action@v3

- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3

- name: Build for every platform
  run: |
    docker buildx build \
      --platform linux/amd64,linux/arm64 \
      --output type=oci,dest=image-oci,tar=false \
      .

- name: Upwind Security ShiftLeft Scan
  uses: upwindsecurity/shiftleft-create-image-scan-event-action@main
  with:
    upwind_client_id: ${{ secrets.UPWIND_CLIENT_ID }}
    upwind_client_secret: ${{ secrets.UPWIND_CLIENT_SECRET }}
    docker_image: 'your-docker-image:tag'
    oci_layout: image-oci
```

The Buildx setup step is needed because Docker's default builder cannot export
an OCI layout or build for several platforms. QEMU is needed only when the
Dockerfile runs commands for a platform other than the runner's own.

`docker_image` is still required: it is the name the scan is recorded under.
`pull_image` is ignored, and `oci_client` must stay `docker`. With
`perform_multiarchitecture_image_scan: false` only one platform of the layout
is scanned.

## GitHub Code Scanning

To show the vulnerabilities in the repository's **Security** tab, write the
result as SARIF and upload it with GitHub's `upload-sarif` action. The job needs
the `security-events: write` permission.

```yaml
permissions:
  contents: read
  security-events: write

steps:
  - name: Upwind Security ShiftLeft Scan
    uses: upwindsecurity/shiftleft-create-image-scan-event-action@main
    with:
      upwind_client_id: ${{ secrets.UPWIND_CLIENT_ID }}
      upwind_client_secret: ${{ secrets.UPWIND_CLIENT_SECRET }}
      docker_image: 'your-docker-image:tag'
      output_sarif: upwind-image.sarif
      sarif_dockerfile: docker/Dockerfile # only when it is not ./Dockerfile

  - name: Upload to GitHub code scanning
    if: always()
    uses: github/codeql-action/upload-sarif@v4
    with:
      sarif_file: upwind-image.sarif
```

A CVE belongs to a package in the image, not to a line of your code, so every
finding points at the first line of the Dockerfile. The alert names the
vulnerable package, its version, and the version that fixes it. A
multi-platform image gives one alert per CVE and package, listing the
platforms it was found on.

## Versioning
It is recommended that you track the `main` branch rather than a specified tag. This will ensure that you always have the most up to date version of the action.

## Example Workflow

Below is a sample GitHub Actions workflow that builds a Docker image and scans it using the Upwind Security ShiftLeft image scanner:

```yaml
name: Docker Image Build and Scan

on:
  push:
    branches:
      - main

jobs:
  build-and-scan:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v6

      - name: Set Up Docker Buildx
        uses: docker/setup-buildx-action@v1

      - name: Build Docker Image
        run: |
          docker build . -t your-docker-image:${GITHUB_SHA}

      - name: Upwind Security ShiftLeft Scan
        uses: upwindsecurity/shiftleft-create-image-scan-event-action@main
        with:
          upwind_client_id: ${{ secrets.UPWIND_CLIENT_ID }}
          upwind_client_secret: ${{ secrets.UPWIND_CLIENT_SECRET }}
          docker_image: 'your-docker-image:${GITHUB_SHA}'
          pull_image: false
```

This workflow triggers on pushes to the `main` branch, builds the Docker image, and then scans it for vulnerabilities. The image does not need to be pulled because it is available locally via the Docker daemon.

## Troubleshooting
- Authentication Issues: Verify that your Upwind credentials are correct and have the necessary permissions.
- OCI Client Access: Ensure that the GitHub runner has the required permissions to access the selected OCI client (`docker`, `podman`, or `skopeo`). If the scan cannot reach the client, confirm whether `use_sudo` should be enabled for your runner.
- PR Comment Failures: When using `add_comment: true`, ensure `github_token`, `pr_number`, and `repo_name` are all provided and that the token has `pull-requests: write` permission.
