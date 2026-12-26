<div align="center">

<a href="https://github.com/ECLYRA/ECLYRA"><img src=".github/assets/eclyra-banner.png" alt="Eclyra, autonomous AI penetration testing" width="100%"></a>

# Eclyra Autonomous Pentest (GitHub Action)

### Part of [Eclyra, the open source autonomous AI penetration testing platform](https://github.com/ECLYRA/ECLYRA)

[![Star Eclyra](https://img.shields.io/github/stars/ECLYRA/ECLYRA?style=social)](https://github.com/ECLYRA/ECLYRA)

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-0A2472)](LICENSING.md) [![Eclyra license AGPL-3.0](https://img.shields.io/badge/Eclyra%20license-AGPL--3.0-0A2472)](https://github.com/ECLYRA/ECLYRA/blob/master/LICENSING.md) [![No license key required](https://img.shields.io/badge/open%20source-no%20license%20key-2667FF)](#no-license-required) [![Self-hosted runner](https://img.shields.io/badge/runs%20on-self--hosted%20CI-87BFFF)](#requirements-and-limitations) [![Website](https://img.shields.io/badge/site-eclyra.dev-0A2472)](https://eclyra.dev)

</div>

> [!IMPORTANT]
> **License change.** This action moved from the GNU GPL v3.0 (stated in this README, without a LICENSE file) to the GNU AGPL v3.0 on 20 November 2026; every commit up to `bd059e0`, including the current `v1` tag, stays under the GNU GPL v3.0. Eclyra Community is moving to the GNU AGPL v3.0 too (its commits up to `edfe9cb`, 27 October 2026, and earlier outside contributions stay GPL v3.0). Details: [LICENSING.md](LICENSING.md) · [Eclyra LICENSING.md](https://github.com/ECLYRA/ECLYRA/blob/master/LICENSING.md).

If Eclyra is useful, a star on the [main repo](https://github.com/ECLYRA/ECLYRA) helps others find it.

Run [Eclyra](https://github.com/ECLYRA/ECLYRA), the open source (AGPL-3.0) autonomous penetration testing platform, against an authorized target inside your CI, and upload the findings report as a build artifact.

<div align="center">

<sub>The open source Eclyra CLI, <code>eclyra.sh --log</code> streaming a run's live output, the same terminal engine this Action drives inside your CI.</sub>

<br>

<img src=".github/assets/pro-dashboard.png" alt="Pro web dashboard, Eclyra statistics, vulnerabilities by severity and a security posture table with a Cyber Score grade per project" width="90%">

<sub><b>Pro:</b> the paid Eclyra Pro web dashboard: projects, targets, campaigns and vulnerabilities by severity, with each project's Cyber Score grade, latest assessment and first treatment action. This Action uses the open source CLI and needs no license key.</sub>

<sub><b>Web dashboard and remediation are Eclyra Pro (paid) features; the open source edition is the CLI shown above.</b></sub>

</div>

Eclyra runs 50 specialist security agents over MCP orchestration, driving 50+ offensive tools across web, API, Active Directory, Kubernetes, cloud, CMS and network targets. Every finding ships with reproducible proof of exploitation. It is fully self hosted, and its Privacy Gateway tokenizes sensitive target values before any cloud model sees them, so real IPs, hostnames and credentials stay on your machine.

## No license required

This action uses the open source distribution. It does not require any Eclyra license key. You only provide your own LLM provider API key as a secret.

## Usage

```yaml
name: eclyra-scan
on:
  workflow_dispatch:
    inputs:
      target:
        description: 'Authorized target'
        required: true
        default: 'TARGET: https://juice-shop.local'

jobs:
  pentest:
    runs-on: self-hosted   # a runner with Docker and enough resources for the stack
    steps:
      - uses: ECLYRA/eclyra-scan-action@v1
        with:
          target: ${{ inputs.target }}
          provider: openrouter
          model: ${{ secrets.OPENCODE_MODEL }}
          api_key: ${{ secrets.OPENROUTER_API_KEY }}
```

## Inputs

| Input | Required | Description |
| --- | --- | --- |
| `target` | yes | Authorized target, for example `TARGET: https://example.test` or `TARGET: 10.0.4.12`. |
| `model` | yes | Model id for the reasoning engine. An Opus class model is recommended for full autonomous campaigns. |
| `api_key` | yes | LLM provider API key, provided as a repository secret. |
| `provider` | no | LLM provider (`openrouter`, `anthropic`, `openai`, or a local endpoint). Default `openrouter`. |
| `ref` | no | Eclyra git ref to check out. Default `main`. |

## CI/CD examples: autonomous penetration testing in CI/CD

Copy-paste workflows for **autonomous penetration testing in CI/CD** live in [`examples/`](examples). They run the open source Eclyra CLI against an authorized staging URL, on a schedule and on deploy, and upload the Markdown findings as build artifacts. This is an **automated pentest GitHub Action** for real **DAST in CI/CD** and **shift-left security AI**.

| Platform | File | What it shows |
| --- | --- | --- |
| **GitHub Actions security testing** | [`examples/github-actions-pentest.yml`](examples/github-actions-pentest.yml) | Autonomous pentest on a nightly schedule **and** after a successful deployment, using this action. |
| **GitLab CI DAST** | [`examples/gitlab-ci-pentest.yml`](examples/gitlab-ci-pentest.yml) | `.gitlab-ci.yml` dynamic application security testing (DAST) stage, on deploy and from a pipeline schedule, calling the open source CLI directly. |
| **Jenkins pipeline security scan** | [`examples/jenkins-pipeline.groovy`](examples/jenkins-pipeline.groovy) | Declarative `Jenkinsfile` stage with a nightly cron trigger, archiving the findings reports. |

All three drive the same open source Eclyra CLI: it finds, exploits and **proves** each issue against a target you are authorized to test, runs fully self hosted, and its Privacy Gateway tokenizes sensitive target values locally before any cloud model sees them. There is a matching walkthrough on the site, [autonomous penetration testing in your CI/CD pipeline](https://eclyra.dev/ci/).

> **Open source vs Pro.** The examples above use the open source CLI (find, prove, local, privacy). Scheduled orchestration at scale, the web dashboard, and finding-to-fix **remediation pull requests** are **Eclyra Pro** (paid) features. No license key is required for the CLI or this action.

## Requirements and limitations

* Docker and Docker Compose v2 on the runner.
* An LLM provider API key. A capable model is needed for a full campaign. Small local models will not finish an autonomous campaign.
* The stack is resource heavy. A self hosted runner or a large runner is recommended rather than a standard hosted runner.
* Only run this against targets you are explicitly authorized to test. You are responsible for authorization and scope.

## How it works

1. Clones the open source Eclyra repository.
2. Runs `install.sh` non interactively using the provider settings from your secrets, which pulls the public `eclyra/eclyra:latest` image and starts the Compose stack.
3. Runs `eclyra.sh run --agent pentest "<target>"`.
4. Collects the Markdown findings reports from the container and uploads them as an artifact.

## License

This action is licensed under the GNU AGPL v3.0 (AGPL-3.0-only), see [LICENSE](LICENSE) and [LICENSING.md](LICENSING.md). Earlier versions, up to commit `bd059e0` and the current `v1` tag, stay under the GNU GPL v3.0. Eclyra itself is AGPL-3.0, see [LICENSING.md](https://github.com/ECLYRA/ECLYRA/blob/master/LICENSING.md).
