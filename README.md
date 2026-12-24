[![Publish Docker image](../../actions/workflows/docker.yml/badge.svg)](../../actions/workflows/docker.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-purple.svg)](https://opensource.org/licenses/MIT)

# :rocket: GitHub Actions Publish Docker Image

GitHub Actions builds and publishes Docker images.

This workflow automates Docker image builds and publishing using Buildx, with support for multi-platform builds, multiple container registries, build caching, Software Bill of Materials (SBOM) generation and provenance attestations.

# :package: Features

- :whale: **Automated builds and publishing** - Build and push Docker images automatically
- :flying_saucer: **Multi-platform** - Support for `linux/amd64`, `linux/arm64`, and other BuildKit-supported platforms.
- :closed_lock_with_key:  **Multiple registries** - Publish to Docker Hub, GitHub Container Registry (GHCR), custom registries.
- :bookmark:  **Automatic tagging** - Generate tags from branches, Git tags, commit SHAs, pull requests, and semantic versions.
- :zap: **Build cache** - Speed up builds with GitHub Actions cache support.
- :page_facing_up: **SBOM generation** - Generate a Software Bill of Materials for dependency tracking.
- :shield: **Provenance attestations** - Improve build traceability and supply chain security.
- :recycle: **Concurrency control** - Prevent conflicting or redundant builds.

## :rocket: Workflow Triggers

This workflow runs when:

- Pushes to main or master
- Pushes of Git tags
- Pull requests to `main` or `master`
- Manual execution through the GitHub Actions interface.
> **Note:** Triggers are defined by the calling workflow. See [`workflow_call` Configuration](#reusable-workflow) for more details.

## :bookmark: Automatic Tagging

The workflow automatically generates Docker image tags based on Git metadata and the triggering event.

- Commit SHA (`sha-abcdefg`)
- Branch name (`main`, `develop`, etc.)
- Git tag (`v1.0.0`)
- Pull request (`pr-1`)
- Latest tag (`latest`), only on the default branch
- Semantic versioning:
  - Major version (`1`)
  - Minor version (`1.2`)
  - Patch version (`1.2.3`)

# :wrench: Configuration

Configure the workflow using GitHub repository settings under **Settings → Secrets and variables → Actions**.

- **Variables**: For non-sensitive configuration values.
- **Secrets**: For sensitive values such as access tokens and credentials.

## :gear: Variables

| Variable                 | Description                      | Example                   |
| ------------------------ | -------------------------------- | ------------------------- |
| DOCKER_IMAGES            | List of Docker images to publish | `myorg/myapp`             |
| USE_GITHUB_REGISTRY      | Enable publishing to GHCR        | `true`                    |
| DOCKER_USERNAME          | Docker Hub username              | `myuser`                  |
| DOCKER_REGISTRY          | Custom registry URL              | `myregistry.com`          |
| DOCKER_REGISTRY_USERNAME | Custom registry username         | `myuser`                  |
|                          |  **build configuration**         |                           |
| DOCKER_PLATFORMS         | Comma-separated target platforms | `linux/amd64,linux/arm64` |
| BUILDX_CONFIG            | BuildKit configuration           |                           |

## :key: Secrets

| Secret                | Description                      |
| --------------------- | -------------------------------- |
| DOCKER_TOKEN          | Docker Hub token                 |
| DOCKER_REGISTRY_TOKEN | Custom registry token            |
| GITHUB_TOKEN          | Automatically provided by GitHub |

## :shield: Required workflow permissions

This workflow requires the following permissions to publish images and generate provenance attestations :

```yaml
permissions:
  contents: read
  packages: write # Required for push to GitHub Registry (GHCR)
  attestations: write # Required for provenance attestations
  id-token: write # Required for OIDC-based attestations
  artifact-metadata: write # Required to create the artifact storage record.
```

These permissions are already defined in the workflow and must be available in the repository and caller workflow.

<a id="reusable-workflow"></a>
## :repeat: Reusable workflow (`workflow_call`)

This workflow can be called from other GitHub Actions workflows using `workflow_call`.

Create a caller workflow in `.github/workflows/docker.yml` in your repository.
```yaml
name: Publish Docker Images

on:
  workflow_dispatch: # Manual trigger from GitHub Actions UI
  push:
    branches:
      - master
      - main
    tags:
      - '*'
    paths-ignore:
      - '.github/**'
  pull_request:
    types:
      - opened
      - synchronize
      - reopened
    branches:
      - main
      - master

permissions:
  contents: read
  packages: write # Required for push to GitHub Registry (GHCR)
  attestations: write # Required for provenance
  id-token: write # Required for modern attestations/provenances (OIDC)
  artifact-metadata: write # Required to create the artifact storage record.

jobs:
  publish:
    uses: your-org/github-actions-docker-push/.github/workflows/docker.yml@main
    with:
      DOCKER_IMAGES: ${{ vars.DOCKER_IMAGES }}
      USE_GITHUB_REGISTRY: ${{ vars.USE_GITHUB_REGISTRY == 'true' }}
      DOCKER_USERNAME: ${{ vars.DOCKER_USERNAME }}
      DOCKER_REGISTRY: ${{ vars.DOCKER_REGISTRY }}
      DOCKER_REGISTRY_USERNAME: ${{ vars.DOCKER_REGISTRY_USERNAME }}
      DOCKER_PLATFORMS: ${{ vars.DOCKER_PLATFORMS }}
      BUILDX_CONFIG: ${{ vars.BUILDX_CONFIG }}
    secrets:
      DOCKER_TOKEN: ${{ secrets.DOCKER_TOKEN }}
      DOCKER_REGISTRY_TOKEN: ${{ secrets.DOCKER_REGISTRY_TOKEN }}
      #GITHUB_TOKEN: # GitHub automatically creates it for every workflow run
```

Replace your-org/github-actions-docker-push with the actual repository containing the reusable workflow.

> **Important**: The called workflow must declare its supported inputs and secrets under `on.workflow_call`. Repository variables and secrets from the caller are not automatically passed to the reusable workflow; pass them explicitly.

> **Security**: For production use, consider pinning the reusable workflow to a release tag or commit SHA instead of a mutable branch.

## :closed_lock_with_key: Registry Publishing Configuration

### :whale: Docker Hub

Docker Hub publishing is enabled when the following variables and secrets are configured:
- `DOCKER_USERNAME` - Docker Hub username.
- `DOCKER_TOKEN` - Docker Hub access token.
- `DOCKER_IMAGES` - List of images to publish, including the Docker Hub image (e.g., `myorg/myapp`, `my_docker_hub_username/myapp`).

### :octocat: GitHub Container Registry (GHCR)

Enable GHCR publishing by setting:
- `USE_GITHUB_REGISTRY: true`

> The workflow publishes images using the GHCR naming convention: `ghcr.io/repository_owner/repository_name`

### :space_invader: Custom registry

Custom registry publishing requires the following configuration:
- `DOCKER_REGISTRY` - Registry hostname (e.g., `myregistry.com`).
- `DOCKER_REGISTRY_USERNAME` - Registry username.
- `DOCKER_REGISTRY_TOKEN` - Registry access token.
- `DOCKER_IMAGES` - List of images to publish, including the private registry image (e.g., `myregistry.com/myapp`).

## :flying_saucer: Multi-platform builds

Enable multi-platform builds by setting the `DOCKER_PLATFORMS` variable.

This variable specifies the comma-separated list of target platforms used during the build process.

Example:
```bash
DOCKER_PLATFORMS=linux/amd64,linux/arm64
```

Other possible targets include:
| Platform        | Architecture                  |
|-----------------|-------------------------------|
| `linux/amd64`   | 64-bit x86                    |
| `linux/arm64`   | 64-bit ARM                    |
| `linux/arm/v7`  | 32-bit ARM v7                 |
| `linux/ppc64le` | 64-bit PowerPC, little-endian |
| `linux/s390x`   | IBM Z                         |
| `linux/riscv64` | 64-bit RISC-V                 |

> Actual platform support depends on the Docker Buildx builder, the base images, and any cross-compilation requirements.

## :hammer: BuildKit configuration (optional)

Set `BUILDX_CONFIG` variable to the contents of a BuildKit configuration file. The workflow passes this configuration to Buildx through `buildkitd-config-inline`.

This allows you to configure registry access and build behavior, including enabling plain HTTP or insecure TLS connections. These options can be useful for private or local registries.

`BUILDX_CONFIG` example for registries using plain HTTP or untrusted TLS certificates:
```toml
[registry."myregistry.com:5000"]
  http = true
  insecure = true
```

> **Security**: Use these options only for registries you trust. Plain HTTP and insecure TLS connections do not provide the same security guarantees as properly configured TLS.

# :test_tube: Example Configurations

## :whale: Docker Hub only

:gear: Configure the following repository **variables** and **secret**.
```dotenv
DOCKER_IMAGES=myorg/myapp
DOCKER_USERNAME=myuser
# secrets
DOCKER_TOKEN=your_docker_hub_token
```

:bar_chart: Published Docker Images
```text
docker.io/myorg/myapp
```

## :whale: Docker Hub + :octocat: GitHub Container Registry (GHCR) + :space_invader: Private registry

:gear: Configure the following repository **variables** and **secrets**.
```dotenv
DOCKER_IMAGES=
  myorg/myapp
  myregistry.com/myapp
USE_GITHUB_REGISTRY=true
DOCKER_USERNAME=myuser
DOCKER_REGISTRY=myregistry.com
DOCKER_REGISTRY_USERNAME=myuser
# secrets
DOCKER_TOKEN=your_docker_hub_token
DOCKER_REGISTRY_TOKEN=your_private_registry_token
```

:bar_chart: Published Docker Images
```text
docker.io/myorg/myapp
myregistry.com/myapp
ghcr.io/repository_owner/repository_name
```

# :hearts: Show your support

Give this project a :star: if it helped you !

# :paperclip: Contribute

Your contribution is always welcome!
Please read [contribution guidelines](CONTRIBUTING.md) for details on our code of conduct, and the process for submitting pull requests to us.

<!--
## Acknowledgments
- [contributors](url)
- [contributors](url)
-->

# :closed_book: License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
