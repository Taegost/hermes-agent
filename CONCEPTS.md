# Concepts

Shared domain vocabulary for this project — entities, named processes, and status concepts with project-specific meaning. Seeded with core domain vocabulary, then accretes as ts-compound and ts-compound-refresh process learnings; direct edits are fine. Glossary only, not a spec or catch-all.

## Hermes Wrapper Image

### Wrapper image
The thin Docker image this repository builds on top of the upstream Hermes Agent base image. It carries deployment-specific additions (PATH symlinks, global CLIs) and nothing else; behavior changes belong upstream or in runtime configuration, not baked into it. One owner-approved exception: the image-wide default editor environment (EDITOR/VISUAL) is baked in, because a container with no editor breaks interactive tooling at the base image and no runtime hook covers it.

### PM (package management)
Hermes's subsystem that owns installation of runtimes and third-party tooling. It treats the shipped Python environment as sealed, reverts manual mutations on repair, and admits third-party tools as runtime plugins that install into the persistent data volume rather than the image.

### Sealed venv
The Python environment Hermes ships inside its image, treated as immutable by the package manager — direct modification is reverted at repair time. Third-party Python tools are never installed into it; they are admitted as runtime plugins instead.

### s6 bootstrap
The container's first startup phase, in which the PID 1 supervisor runs as root to repair ownership of the persistent data directory before starting services, which then drop to the unprivileged service user themselves. Derived images must not drop the runtime user before this phase completes.

### Persistent data volume
The storage mounted into the Hermes container that carries state and plugin installs across container recreation and image updates. Anything written here survives upgrades, which is what makes one-time post-deploy steps sufficient.

### Plugin catalog
Hermes's built-in directory of installable runtime plugins, each entry pinning a specific upstream commit that plain plugin installs resolve against.

A broken pin blocks plain installs with no local cause — dependency resolution against the pinned commit can fail even when a fixed commit exists upstream. The bypass is an explicit commit override, which then stops tracking the catalog entirely: the install stays on that overridden commit until deliberately moved back to the pin. Pins are re-verified at every base-image bump, and retired bypasses are recorded in the migration learning rather than silently dropped.

## Web surfaces

### Dashboard
The legacy web UI Hermes serves on port 9119 via `hermes dashboard`. Deprecated as of v1.0.0 — the command works but prints a deprecation notice, and `dashboard.sessions` defaults to `gateway`. In this deployment it was ever only a fallback when Desktop lacked a capability; adopting the Webapp retires that fallback.

### Webapp
The Desktop-parity web workspace the Hermes gateway serves when `webapp.enabled` is true (default port 9120; `webapp.host` must be set beyond 127.0.0.1 for container-external reach, and such access requires sign-in). This deployment's intended primary web surface, configured on the persistent volume — never in the wrapper image.

## Repository workflow

### Split landing
A plan's deliverables landing in two places at once, per the repo's commit convention: doc-only changes go straight to main without a PR, while code changes ride a feature branch and its PR.

A split landing is the correct shape, not an accident to fix. Its rule: any verification scoped to the feature branch's diff is structurally blind to the main-side doc deliverables — and to the plan document itself when it landed on main after the branch point — so verifying a split landing means explicitly including the main-side commits, never collapsing the split onto one branch.

## Agent–sandbox integration

### Env passthrough
The owner-approved, per-variable forwarding of environment variables from the agent pod into sandbox sessions over SSH, so tools running in the sandbox receive credentials and settings.

Three conditions must all hold or nothing transfers, and each fails silently on its own: the client must instruct sending (explicit per-variable list), the server must permit receiving, and the client's config block must match the hostname form the application actually dials — alias and FQDN are different match keys. Every forwarded variable is readable by code running in the sandbox, so the forwarding list is owner policy decided per variable, never a wildcard.
