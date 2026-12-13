---
title: "Migrating the hermes-agent wrapper image across a major Hermes overhaul (v2026.8.3 → v0.22.5)"
date: 2026-10-31
last_updated: 2026-12-13
category: workflow-issues
module: docker-image
problem_type: workflow_issue
component: tooling
severity: high
applies_when:
  - "Bumping the hermes-agent base image version in this repo"
  - "Moving from date-versioned tags (v2026.8.3) to semver tags (v0.22.5)"
  - "Restoring uv or global npm tools on PATH in v0.22.x-derived images"
  - "Adding third-party Python tools (such as honcho-ai) to a Hermes deployment"
  - "Installing honcho on Hermes v0.23.x+ (catalog pin works; the --ref workaround is v0.22.5-era history)"
  - "Choosing the final USER in a Dockerfile derived from hermes-agent v0.22.x"
symptoms:
  - "uv resolves nowhere on PATH in v0.22.x images (pm-pinned at /opt/hermes/tools/uv-*/uv)"
  - "npm 12 global installs land in a pm-managed prefix that is not on PATH"
  - "npm 12 blocks claude-code postinstall, which fetches the platform-native binary"
  - "Container fails s6 bootstrap when the final USER is hermes"
  - "honcho-ai no longer ships inside the sealed /opt/hermes/.venv"
root_cause: incomplete_setup
resolution_type: migration
related_components:
  - development_workflow
  - documentation
tags:
  - docker
  - hermes-agent
  - version-bump
  - uv
  - npm
  - s6-overlay
  - honcho
  - plugin-catalog
  - smoke-test
  - migration
---

# Migrating the hermes-agent wrapper image across a major Hermes overhaul (v2026.8.3 → v0.22.5)

> **No bump is routine.** Whenever the Hermes version is bumped in this repo, it requires a FULL review of all code and documentation changes — Hermes is known for shipping breaking changes in almost every update. Treat every version bump as a migration, never a one-line tag edit. This rule appears again under "Why This Matters" and "When to Apply" because it is the single most important takeaway from this migration.

## Context

This repository (`/home/taegost/_ws/hermes-agent`) maintains a thin Docker image that wraps the upstream `nousresearch/hermes-agent` base image for a long-running deployment. The image was pinned to hermes-agent v2026.8.3, which used date-versioned tags (for example `v2026.8.3`). Upstream moved to semver versioning with a major overhaul — the "PM" (package-management) rework — culminating in v0.22.5. The migration was merged as PR #1 (squash commit `1d51fa4` on `main`).

The bump looked like a tag swap. It was not. Upstream changed the versioning scheme, rebuilt the image around a multi-stage package-manager layout, replaced the toolchain (node 26 / npm 12), sealed the Python virtualenv, removed Honcho from the baked-in environment, and restructured process supervision. Each of these required a deliberate, verified change in the wrapper image. The migration only completed because every assumption was checked against BOTH the Hermes source AND the Hermes + Honcho documentation.

## Guidance

Process for any Hermes version bump in this repo, in order:

1. **Full review, every time.** Read all upstream code and documentation changes for the new version before touching the Dockerfile. Do not assume any prior behavior carries over. Hermes ships breaking changes in almost every update; treat no change as routine. Verify every fix against BOTH the Hermes source and the official Hermes + Honcho documentation. Where the two disagree or the docs admit doubt, trust the verified running install over the safest-looking reading of the docs. On one point in this migration (whether honcho had to be baked into the image), the safe reading of the documentation suggested baking it in, but the running install proved that runtime admission via `hermes plugins install` is the supported path.

2. **Check the version tag paradigm.** v2026.8.3 used date tags; v0.22.5 uses semver tags. The `FROM` line changes from a date tag to `nousresearch/hermes-agent:v0.22.5`. Confirm the tag scheme before assuming a newer tag of the old shape exists.

3. **Re-expose pm-pinned tools on PATH.** v0.22.x uses a multi-stage build. `uv` is no longer on PATH; the pm-pinned binary lives at `/opt/hermes/tools/uv-*/uv`. Fix with a symlink in the image:

   ```dockerfile
   RUN ln -s /opt/hermes/tools/uv-*/uv /usr/local/bin/uv
   ```

4. **Re-verify npm global installs under npm 12.** The base now ships node 26 with npm 12, which changed two behaviors that silently break global installs:
   - The default global prefix moved to the pm-managed node directory, which is not on PATH. Pass `--prefix /usr/local` to restore installs into `/usr/local/bin`.
   - npm 12 blocks postinstall scripts by default. Claude Code's postinstall fetches the platform-native binary, so the install fails without an explicit allowlist. Pass `--allow-scripts=@anthropic-ai/claude-code`.

   ```dockerfile
   RUN npm install -g --prefix /usr/local --allow-scripts=@anthropic-ai/claude-code @anthropic-ai/claude-code
   ```

5. **Do not bake third-party Python tools into the base venv.** v0.22.x seals `/opt/hermes/.venv`. Never mutate it with raw `pip` or `uv` — `hermes pm repair` reverts any such change. Third-party tools such as `honcho-ai` are admitted at runtime instead: `hermes plugins install honcho` installs into `/opt/data/installs`, which sits on the persistent volume. The install survives container recreation and image updates.

6. **Keep the final `USER` as root.** The base image's s6 PID 1 bootstrap must run as root to chown and repair `/opt/data` ownership (via the scripts in `/etc/cont-init.d/` — not the s6-overlay v3 documented path `/etc/s6-overlay/cont-init.d/`, which is empty on hermes-agent images); the supervised services then drop to the `hermes` user themselves. A trailing `USER hermes` broke the bootstrap — this was caught in PR review, not by the first smoke test. Add no `USER hermes` line at the end of the Dockerfile.

7. **Confirm tool-pinning decisions with the owner.** Claude Code stays UNPINNED by deliberate owner decision: `npm install -g @anthropic-ai/claude-code` pulls the latest version at each build. The owner rejected restoring the version pin despite repo history of pinning (auto memory [claude]: repo owner Mike must be consulted before design decisions such as install locations, version pinning, and paradigm choices; both `uv` and `claude` must resolve on PATH in the final image, and `@anthropic-ai/claude-code` stays unpinned). Do not silently change pinning policy during a bump.

8. **Smoke test the real entrypoint.** Boot the container through the actual entrypoint so s6 runs. Testing with `--entrypoint bash` bypasses s6 entirely and cannot see bootstrap failures such as the `/opt/data` ownership problem. This blind spot is why the `USER hermes` regression survived the first smoke test and was only caught in PR review. Detached smoke runs need a TTY — `docker run -d -t` — or the booted gateway exits cleanly on stdin EOF (see the v0.23.4 update below).

9. **Deploy in three steps after the image swap.** Back up `/opt/data`, swap the image, then install the honcho plugin once (see the catalog caveat below). The plugin install is a one-time step per deployment because `/opt/data/installs` persists.

   **Catalog caveat (v0.22.5-era condition; FIXED by v0.23.4 — verified 2026-11-24):** at Hermes v0.22.5 the built-in plugin catalog pinned a honcho commit (`2108daf4`) that failed to install standalone — uv lock resolution exited 1 because the pinned commit's dependency groups reference `hermes-agent` as a workspace member. Upstream then re-pinned the catalog (and v0.23.1 raised the catalog size cap so the live catalog is honored again); on v0.23.4 the plain catalog install works clean — verified: honcho 1.2.0, enabled, persisted in `/opt/data/installs`. Use the plain install on v0.23.x+:

   ```bash
   # v0.23.4+: catalog pin works — no --ref.
   docker exec <container> hermes plugins install honcho --yes-deps --enable
   ```

   The earlier `--ref 6f91136b4e8d4b41de75f05d0cea822a1520b3a4` bypass is retained as v0.22.5-era history and as the fallback shape if a future catalog pin breaks again. A ref-pinned install does not track the catalog pin — it stays on that commit until explicitly changed — so deployments still carrying it should move to the catalog pin. v0.23.4 also ships a `hermes plugins update` subcommand for moving installed plugins forward.

## v0.23.4 Update (2026-11-24)

Second bump executed under this checklist: v0.22.5 → v0.23.4, plus nano as image-wide editor (commit `7706af3` on `feat/nano-editor-base-bump-v0.23.4`). Every wrapper assumption above held unchanged — same uv glob symlink (`uv-0.13.5`), sealed venv, identical `/etc/cont-init.d/` script set, node 26 / npm 12 flags, `USER root`, unpinned claude (2.1.331). The checklist re-run cost minutes and caught no regressions — which is the checklist working, not a reason to skip it. New findings from this bump:

1. **Catalog caveat retired** — see step 9; plain catalog install verified working on v0.23.4.
2. **`cont-init.d` lives at `/etc/cont-init.d/`** on hermes-agent images, not the s6-overlay v3 documented path (`/etc/s6-overlay/cont-init.d/` — empty here). If the layout moves again: `find /etc -maxdepth 3 -name 'cont-init.d' -type d`.
3. **Detached smoke containers need a TTY**: `docker run -d -t`. Without `-t`, the gateway boots fully (welcome banner, all s6 services up) then the container exits cleanly on stdin EOF — it looks like a boot crash but is a clean shutdown. Read the `docker logs` tail for services-up before diagnosing a "boot failure".
4. **Interrupted plugin installs leave orphans** in `/opt/data/installs` on the persistent volume with the plugin unregistered. Fix: `hermes plugins uninstall honcho` (safe no-op when unregistered), then reinstall.
5. **New cosmetic warning on v0.23.4**: every hermes CLI invocation prints `install out of sync (pnpm: not installed or outdated) — this docker-managed install must rebuild the artifact to fix`. pnpm is absent in both v0.22.5 (no warning) and v0.23.4 (warning); CLI and s6 boot are fully functional. Do not chase it, do not add pnpm to the image to silence it.
6. **Image grew 3.01GB → 3.23GB** (v0.23.0 shipped the Webapp bundle, tmux, and Office/PDF libraries in-image). Budget deployment-host disk accordingly.

## v1.0.2 Update (2026-12-13)

Third bump under this checklist: v0.23.4 → v1.0.2, crossing the 1.0 line. v1.0.0 "Olympus" curated the v0.23.1–v0.23.6 window the never-shipped v0.24.0 notes were owed for; v1.0.1 rolled up ~311 PRs undocumented until v1.1.0; v1.0.2 added desktop builds and waived a Webapp paging CI flake. Every wrapper assumption held again — re-verification cost minutes: Debian 13 (trixie)/apt; `uv-0.13.5-linux-x64` (glob symlink valid); sealed venv python 3.14.9; node v26.12.1 / npm 12.2.2 (both npm flags still required); same three `/etc/cont-init.d/` scripts; `USER root` + `entrypoint-dispatch.sh` identical; no EXPOSE; `HERMES_HOME=/opt/data`. New findings from this bump:

1. **Webapp adoption is runtime-only.** `hermes webapp` ships in-image with `--host`/`--port`/`--no-open`, `password`, and `--status`; `hermes gateway migrate` exists for legacy dashboard/serve backends. All config lands in `config.yaml` on the persistent volume — nothing changes in the Dockerfile. Sign-in before exposure; port mapping is a create-time concern of the deployment's run config.
2. **Dashboard/serve deprecated, not removed.** Both print deprecation notices; `dashboard.sessions` defaults to `gateway`. s6 still supervises a `dashboard` service on a fresh volume — expected, not chased.
3. **Fresh-volume smoke: `hermes gateway status` says "not running".** With no profile enrolled on a throwaway volume there is no gateway to report on — not a boot failure. Judge the smoke by s6 supervision (`dashboard`, `main-hermes`, `profile-gateways` supervised; main hermes process alive) and exec responsiveness, not by gateway status.
4. **Smoke logs are sparse on v1.0.x.** `docker logs` shows only s6 preinit lines; service output rides the TTY. Different from v0.23.4's welcome banner in logs — absence of a banner is not a failure signal.
5. **pnpm cosmetic warning persists** (`install out of sync (pnpm: not installed or outdated)` on CLI invocations). Still do-not-chase; CLI, boot, and plugins fully functional.
6. **Fresh volumes ship default catalog plugins enabled** (browser-browse et al.) — `hermes plugins list` is populated out of the box. New entries after a swap are expected; keep-or-disable is a deployment decision recorded in the report.
7. **Image grew 3.23GB → 3.28GB** (+50MB). Trivial; budget deployment-host disk.

## Why This Matters

- **No bump is routine.** Hermes is known for shipping breaking changes in almost every update. This migration changed versioning scheme, build layout, toolchain, venv policy, plugin policy, and process supervision at once. A bump treated as a tag edit would have produced an image where `uv` and `claude` are missing from PATH, global npm installs vanish, the venv mutates and gets reverted, and the container fails to boot.
- **Documentation can lag reality.** The Honcho point is the cautionary example: the safest reading of the Hermes + Honcho docs suggested baking honcho into the image, but the running install proved `hermes plugins install` (runtime admission into the persistent volume) is the supported path. Source verification plus a real install beat doc inference. Repeating the full review against both sources on every bump is the only reliable defense.
- **Entry-point-bypassing tests hide bootstrap bugs.** The `USER hermes` regression was invisible to a `--entrypoint bash` smoke test because s6 never ran. A passing smoke test that never booted PID 1 gave false confidence; only PR review caught it. Smoke tests must exercise the same startup path as production.
- **Version-pinned workarounds rot faster than setups.** The `--ref` catalog bypass — the most specific advice in this doc — was dead one release later; upstream re-pinned and the plain install worked again. Re-validate every documented workaround at each bump and retire it loudly when obsolete, or the next migration inherits a stale command that silently pins honcho to an old commit.

## When to Apply

- **Every Hermes version bump in this repo requires a FULL review of all code and documentation changes.** No bump is routine — Hermes ships breaking changes in almost every update. Apply this entire checklist each time, even for minor version increments.
- Whenever the base image's node/npm major version changes (prefix behavior, postinstall script blocking).
- Whenever adding third-party Python tooling to the environment — install at runtime via `hermes plugins install`, never into `/opt/hermes/.venv`.
- Whenever container boot fails after an image update — check the final `USER` directive and verify the smoke test actually ran s6, not `--entrypoint bash`.
- Whenever pinning policy (Claude Code, uv location) is in question — consult the owner before changing it (auto memory [claude]).
- On Hermes v0.23.x+: install honcho from the catalog pin (no `--ref`); if a deployment still carries the v0.22.5-era ref-pinned install, move it to the catalog pin.
- Detached smoke tests always: `docker run -d -t`.

## Examples

Final merged Dockerfile (entire file, as merged in PR #1):

```dockerfile
FROM nousresearch/hermes-agent:v0.22.5
USER root

# Expose the pm-pinned uv on PATH.
RUN ln -s /opt/hermes/tools/uv-*/uv /usr/local/bin/uv

# Claude Code CLI, latest at build time.
RUN npm install -g --prefix /usr/local --allow-scripts=@anthropic-ai/claude-code @anthropic-ai/claude-code
```

Deploy sequence after the image swap:

```bash
# 1. Back up the persistent volume.
# 2. Swap the image (recreate the container on the new tag).
# 3. Install honcho once into the persistent volume.
#    v0.23.4+: plain catalog install, verified 2026-11-24. The --ref bypass
#    in Guidance step 9 is v0.22.5-era history — use it only if a future
#    catalog pin breaks again.
docker exec <container> hermes plugins install honcho --yes-deps --enable
```

Wrong versus right on the three easy-to-miss points:

```dockerfile
# WRONG: drops privileges before s6 bootstrap; bootstrap cannot chown/repair /opt/data.
USER hermes

# WRONG: prefix defaults to the pm-managed node dir (not on PATH); postinstall
# scripts are blocked, so the claude binary never fetches its native binary.
RUN npm install -g @anthropic-ai/claude-code

# WRONG: mutates the sealed venv; `hermes pm repair` reverts it.
RUN uv pip install --python /opt/hermes/.venv/bin/python honcho-ai
```

Smoke test shape — boot the real entrypoint and verify both tools resolve:

```bash
# Boots s6 PID 1 as production does; a `--entrypoint bash` run proves nothing
# about bootstrap ownership. The -t matters: without a TTY the booted gateway
# exits cleanly on stdin EOF and looks like a boot failure.
docker run -d -t --name smoke <image>
docker exec smoke which uv
docker exec smoke which claude
docker exec smoke claude --version
```

## Related

- [PR #1 — Bump Hermes Agent to v0.22.5, adapt image for new PM layout](https://github.com/Taegost/hermes-agent/pull/1) — the change this document describes (merged 2026-10-31).
- [Hermes Agent v0.22.5 release notes](https://github.com/NousResearch/hermes-agent/releases/tag/v0.22.5) — authoritative source for the package-management layout this migration adapts to.
- [NousResearch/hermes-agent#130715](https://github.com/NousResearch/hermes-agent/issues/130715) — s6-overlay lifecycle in the official Docker image; same s6 bootstrap contract that keeps derived images on USER root.
- Branch `feat/nano-editor-base-bump-v0.23.4`, commit `7706af3` — the v0.23.4 bump + nano editor recorded in the update section above; [v0.23.4 release notes](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.4).
