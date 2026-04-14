# GitHub Actions CI/CD Pipelines

[![Ansible Lint](https://github.com/thomas/github-actions-cicd-pipelines/actions/workflows/ansible-lint.yml/badge.svg)](https://github.com/thomas/github-actions-cicd-pipelines/actions/workflows/ansible-lint.yml)
[![Terraform Plan](https://github.com/thomas/github-actions-cicd-pipelines/actions/workflows/terraform-plan.yml/badge.svg)](https://github.com/thomas/github-actions-cicd-pipelines/actions/workflows/terraform-plan.yml)
[![Docker Build & Push](https://github.com/thomas/github-actions-cicd-pipelines/actions/workflows/docker-build-push.yml/badge.svg)](https://github.com/thomas/github-actions-cicd-pipelines/actions/workflows/docker-build-push.yml)
[![Security Scan](https://github.com/thomas/github-actions-cicd-pipelines/actions/workflows/security-scan.yml/badge.svg)](https://github.com/thomas/github-actions-cicd-pipelines/actions/workflows/security-scan.yml)
[![Release](https://github.com/thomas/github-actions-cicd-pipelines/actions/workflows/release.yml/badge.svg)](https://github.com/thomas/github-actions-cicd-pipelines/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A collection of production-ready, reusable GitHub Actions workflows for DevOps automation. These workflows cover the full DevOps lifecycle: linting, infrastructure validation, container builds, security scanning, and automated releases.

## Workflows

### Ansible Lint (`ansible-lint.yml`)

Validates Ansible playbooks and roles with yamllint and ansible-lint. Includes pip caching for fast execution.

**Triggers:** Push/PR on `*.yml` and `*.yaml` files in Ansible directories.

**Features:**
- yamllint syntax validation
- ansible-lint best practices enforcement
- pip dependency caching for faster runs
- Configurable lint rules via `.yamllint` and `.ansible-lint`

**Usage:**
```yaml
uses: thomas/github-actions-cicd-pipelines/.github/workflows/ansible-lint.yml@main
with:
  ansible_directory: "./ansible"
```

### Terraform Plan (`terraform-plan.yml`)

Runs `terraform fmt`, `validate`, and `plan` with artifact upload. Posts cost estimation as a comment on pull requests using Infracost.

**Triggers:** Push/PR on `*.tf` files.

**Features:**
- Format check with `terraform fmt -check`
- Configuration validation with `terraform validate`
- Plan generation with artifact upload
- Cost estimation comment on PRs via Infracost
- Support for multiple Terraform workspaces

**Usage:**
```yaml
uses: thomas/github-actions-cicd-pipelines/.github/workflows/terraform-plan.yml@main
with:
  terraform_directory: "./terraform"
  terraform_version: "1.7.0"
secrets:
  INFRACOST_API_KEY: ${{ secrets.INFRACOST_API_KEY }}
  ARM_CLIENT_ID: ${{ secrets.ARM_CLIENT_ID }}
  ARM_CLIENT_SECRET: ${{ secrets.ARM_CLIENT_SECRET }}
  ARM_SUBSCRIPTION_ID: ${{ secrets.ARM_SUBSCRIPTION_ID }}
  ARM_TENANT_ID: ${{ secrets.ARM_TENANT_ID }}
```

### Docker Build & Push (`docker-build-push.yml`)

Multi-platform Docker builds (amd64/arm64) with push to GitHub Container Registry (GHCR). Supports semantic versioning based on git tags.

**Triggers:** Push tags matching `v*`, PR to main.

**Features:**
- Multi-platform builds via Docker Buildx (linux/amd64, linux/arm64)
- Push to GitHub Container Registry (GHCR)
- Semantic version tagging from git tags
- Layer caching for faster builds
- Build attestation and SBOM generation

**Usage:**
```yaml
uses: thomas/github-actions-cicd-pipelines/.github/workflows/docker-build-push.yml@main
with:
  image_name: "my-app"
  dockerfile: "./Dockerfile"
  context: "."
  platforms: "linux/amd64,linux/arm64"
```

### Security Scan (`security-scan.yml`)

Multi-layer vulnerability analysis: Trivy for containers, tfsec for Terraform, and ansible-lint security rules.

**Triggers:** Push/PR to main, scheduled weekly.

**Features:**
- Trivy container image scanning (CVE detection)
- tfsec static analysis for Terraform misconfigurations
- ansible-lint security rule enforcement
- SARIF report upload to GitHub Security tab
- Configurable severity thresholds

**Usage:**
```yaml
uses: thomas/github-actions-cicd-pipelines/.github/workflows/security-scan.yml@main
with:
  scan_type: "all"
  trivy_image: "ghcr.io/thomas/my-app:latest"
  terraform_directory: "./terraform"
  ansible_directory: "./ansible"
```

### Release (`release.yml`)

Automated semantic releases with changelog generation based on Conventional Commits.

**Triggers:** Push to main.

**Features:**
- Semantic version bumping from commit messages
- Automatic changelog generation
- GitHub Release creation with release notes
- Git tag creation

**Usage:**
```yaml
uses: thomas/github-actions-cicd-pipelines/.github/workflows/release.yml@main
```

## Composite Action

### Setup Tools (`actions/setup-tools`)

Reusable composite action to install and configure common DevOps tools (Ansible, Terraform, Docker Buildx, Trivy, tfsec).

**Usage:**
```yaml
- uses: thomas/github-actions-cicd-pipelines/actions/setup-tools@main
  with:
    install_ansible: "true"
    install_terraform: "true"
    terraform_version: "1.7.0"
    install_trivy: "true"
    install_tfsec: "true"
```

## Examples

The `examples/` directory contains real-world workflow examples:

| File | Description |
|------|-------------|
| `ansible-deployment.yml` | Full Ansible deployment pipeline with inventory management |
| `terraform-apply.yml` | Terraform plan + manual approval + apply workflow |
| `docker-multistage.yml` | Multi-stage Docker build with test and deploy stages |

## Repository Structure

```
.
├── .github/
│   └── workflows/
│       ├── ansible-lint.yml         # Ansible linting workflow
│       ├── terraform-plan.yml       # Terraform validation & plan
│       ├── docker-build-push.yml    # Multi-platform Docker build
│       ├── security-scan.yml        # Security scanning (Trivy, tfsec)
│       └── release.yml              # Semantic release & changelog
├── actions/
│   └── setup-tools/
│       └── action.yml               # Composite action for tool setup
├── examples/
│   ├── ansible-deployment.yml       # Ansible deployment example
│   ├── terraform-apply.yml          # Terraform apply example
│   └── docker-multistage.yml        # Docker multistage example
├── README.md
├── LICENSE
└── .gitignore
```

## Getting Started

1. **Use a workflow directly** by referencing it in your repository:
   ```yaml
   jobs:
     lint:
       uses: thomas/github-actions-cicd-pipelines/.github/workflows/ansible-lint.yml@main
   ```

2. **Copy a workflow** to your `.github/workflows/` directory and customize it.

3. **Use the composite action** for consistent tool installation across your pipelines.

## Requirements

- GitHub repository with Actions enabled
- Appropriate secrets configured (see each workflow for required secrets)
- For Docker workflows: GHCR access via `GITHUB_TOKEN`
- For Terraform workflows: Cloud provider credentials
- For cost estimation: Infracost API key

## Author

**Thomas** - DevOps Engineer

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
