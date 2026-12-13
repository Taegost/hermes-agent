# hermes-agent

A thin Docker wrapper image built on the upstream Hermes Agent base image. It carries only deployment-specific additions (PATH symlinks, global CLIs, the image-wide default editor) — behavior changes belong upstream or in runtime configuration, not baked into the image.

## Agent role boundary

The agent's job in this repository is to research, report, and make requested changes. How the deployment implements those changes is not the agent's concern: when a change can affect implementation, note it in the accompanying report — that is all. Plans and reviews do not prescribe deployment orchestration (network exposure, TLS, port-mapping timing, plugin trust posture); those surface as report notes only.

## Key documents

- **[CONCEPTS.md](CONCEPTS.md)** — shared domain vocabulary (wrapper image, PM, sealed venv, plugin catalog, s6 bootstrap, env passthrough). Read when a plan or solution doc uses a project-specific term, and before writing new docs so terms land in the glossary instead of inline.
- **[docs/solutions/](docs/solutions/)** — documented solutions to past problems, organized by category with YAML frontmatter. Read before debugging or planning any base-image, package-management, or sandbox-integration work; check here first to avoid re-solving a known failure mode.
  - [SSH env passthrough to sandbox: three silent failures](docs/solutions/integration-issues/ssh-env-passthrough-to-sandbox-three-silent-failures.md) — read when sandbox SSH sessions are missing environment variables or credentials.
  - [Hermes post-upgrade report contract](docs/solutions/workflow-issues/hermes-upgrade-report-contract.md) — read before writing any post-upgrade report; defines the required HERMES UPGRADE SUMMARY block.
  - [Migrating the image to v0.22.5 (PM rework)](docs/solutions/workflow-issues/migrate-hermes-agent-image-to-v0-22-5-pm-rework.md) — read before bumping the base image version; the migration learning ledger for tag transitions and package-manager caveats.
- **[docs/hermes-upgrade-ledger.md](docs/hermes-upgrade-ledger.md)** — the LOG LINE ledger, one line per base-image transition. Append on every bump; format and rules live in the [report contract](docs/solutions/workflow-issues/hermes-upgrade-report-contract.md).
- **[docs/plans/](docs/plans/)** — implementation plans for multi-step work. Read when executing or resuming planned work.
- **[docs/pull_requests/](docs/pull_requests/)** — PR remediation plans and verification notes. Read when handling PR review findings.
