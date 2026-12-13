---
title: "feat: Bump base image to hermes-agent v1.0.2 and adopt the Webapp"
type: feat
date: 2026-12-12
status: completed
---

# feat: Bump base image to hermes-agent v1.0.2 and adopt the Webapp

## Summary

Bump the wrapper's base image from `nousresearch/hermes-agent:v0.23.4` to `v1.0.2`, executed as a full migration review per the repo's standing rule — plan-time verification (2026-12-12) found every wrapper assumption unchanged, so the Dockerfile change is the `FROM` line only. Separately, adopt the Webapp as the deployment's primary web surface (runtime config, feasibility-gated retirement of the deprecated dashboard), and close out with the contract-mandated upgrade report and a migration-learning update.

---

## Problem Frame

The base pin (v0.23.4, pinned 2026-11-24) is behind the 1.0 line: upstream shipped v1.0.0 "Olympus" on 2026-12-08 — the curated release that also documents the v0.23.1–v0.23.6 window — then v1.0.1 and v1.0.2 (2026-12-11). The promised v0.24.0 curated notes never shipped; v1.0.0 carries them.

The window matters to this repo for three reasons. First, the standing rule in `docs/solutions/workflow-issues/migrate-hermes-agent-image-to-v0-22-5-pm-rework.md`: Hermes ships breaking changes in almost every update, so no bump is a tag edit. Second, the Web Dashboard and `hermes serve` are now deprecated — both print deprecation notices, and `dashboard.sessions` defaults to `gateway`. The owner used the dashboard only as a fallback when Desktop lacked a capability, and intends to switch to the Webapp (now at feature parity with Desktop via the Olympus redesign) if feasible. Third, v1.0.0 fixes the Honcho memory-plugin load failure class (#157478, #157837), directly relevant to this deployment's memory plugin.

The owner chose v1.0.2 over v1.0.3 (published 2026-12-12, hours old) for field exposure — a deliberate change from the v0.23.4 release-day precedent.

---

## Requirements

**Version bump**

- R1. Base image is `nousresearch/hermes-agent:v1.0.2`, as an explicit version tag.
- R2. Migration-checklist verifications pass on the new base before merge: `uv`, `claude`, and `nano` resolve on PATH; `claude --version` prints; `EDITOR=nano`/`VISUAL=nano` intact; s6 boot completes through the real entrypoint.
- R3. Smoke testing boots the real entrypoint (s6 as PID 1, detached with TTY), not an `--entrypoint bash` bypass.

**Webapp adoption**

- R4. After deployment, the gateway serves the Webapp (`webapp.enabled: true`) on a host and port reachable from outside the container, with sign-in enforced for beyond-localhost access.
- R5. Dashboard fallback usage is retired only after the Webapp is verified to cover the capabilities that previously sent the owner to the dashboard (feasibility gate).
- R6. No dashboard or webapp configuration ships in the Dockerfile — adoption config lands in the container's persistent-volume `config.yaml` and the deployment's run config.

**Reporting and docs**

- R7. The post-upgrade report ends with the HERMES UPGRADE SUMMARY block, every line filled from the reporter's own checks (`UNKNOWN` where unverified, never guesses).
- R8. The migration learning doc gains a v1.0.2 entry recording what held, what changed, and new findings. The LOG LINE ledger — its own document, `docs/hermes-upgrade-ledger.md` — establishes the v0.23.4 → v1.0.2 transition, with the two prior transitions backfilled.

#### Requirements.D1. Honcho out of merge-gating verification
**Decision:** R2 (checklist verifications) no longer requires the honcho plugin present-and-enabled check; honcho surfaces only in U3 (post-upgrade report) notes when upstream changes how it works with Hermes.
**Why:** Honcho is not part of this image and its implementation is outside this repo's remit; the v1.0.0 memory-plugin load fixes are report material, nothing more.
**Source:** user, 2026-12-12 "Honcho is not included in this image and its implementation is not a concern of yours unless there is a change to the way it works with Hermes"

#### Requirements.D2. LOG LINE ledger lives in its own document
**Decision:** The LOG LINE ledger is a standalone document, `docs/hermes-upgrade-ledger.md`, established with the v0.23.4 → v1.0.2 transition and the two prior transitions backfilled; R8 reworded accordingly.
**Why:** The ledger is additive and would bloat documents carrying important information; the owner is still iterating on the mechanism after its establishment.
**Source:** user, 2026-12-12 "The Ledger itself should exist in its own document, since it's additive, it can add a lot of unnecessary context bloat"

---

## Key Technical Decisions

### KTD1. Bump target is v1.0.2, not v1.0.3
v1.0.3 was published hours before planning; v1.0.2 has ~36 hours of field exposure and carries the same Olympus baseline. Owner decision (2026-12-12 scoping gate): "Let's bump to 1.0.2 instead" — reversing the v0.23.4 release-day precedent in favor of exposure. The explicit-pin convention (Hermes pinned, Claude Code unpinned) is unchanged.

### KTD2. The bump is executed as a full migration review, and plan-time verification is the baseline
Per the standing learning, the checklist runs even though nothing in the release notes suggests an image-layout change. Plan-time empirical verification against the pulled v1.0.2 image (2026-12-12; see Sources) found every wrapper assumption unchanged; execution re-confirms the same checks against the image before editing `FROM`, then builds and smoke-tests.

### KTD3. The Dockerfile change is the `FROM` line only
Every assumption the wrapper bakes in held on inspection: Debian 13 with apt (nano layer valid), `/opt/hermes/tools/uv-*` glob (symlink valid), sealed venv at `/opt/hermes/.venv`, node 26 / npm 12 (install flags unchanged), identical `/etc/cont-init.d/` set, identical `USER root` + `entrypoint-dispatch.sh`. No other edit is planned; anything else that surfaces is a finding to record, not a silent fix.

### KTD4. Webapp adoption is runtime configuration, not image content
Honors the wrapper-scope rule in CONCEPTS.md: the image carries deployment additions only. `webapp.enabled`/`webapp.host`/`webapp.port` live in `config.yaml` on the persistent volume (`HERMES_HOME=/opt/data`), set via `hermes webapp`; port exposure lives in the deployment's run config.

### KTD5. Webapp listen and sign-in configuration
`webapp.host` must be set beyond the `127.0.0.1` default for container-external reach (binding plus deployment port mapping on the webapp port, default 9120 — the dashboard used 9119). Beyond-localhost access requires sign-in: set username/password via `hermes webapp password` before opening the host; `hermes webapp --no-open` prints a one-use link from inside the container. The image declares no EXPOSE ports, so nothing changes in the Dockerfile.

### KTD6. Feasibility gate before retiring the dashboard fallback
Owner intent (2026-12-12): "switch to using the Webapp instead of the Dashboard or Desktop, if feasible." The gate: use the Webapp for the capabilities that previously fell back to the dashboard; retire the fallback habit only when nothing sends the owner back. The deprecated dashboard keeps working in the meantime — deprecation notices in logs are expected and not chased.

### KTD7. Standing decisions unchanged
Claude Code stays unpinned, the final `USER root` stays (s6 bootstrap contract), and no pinning or supervision policy changes ride along with this bump.

---

## Scope Boundaries

**Out of scope**

- v1.0.3 or later bumps — v1.0.3 exists; this plan deliberately stays one patch behind for field exposure.
- Desktop app changes — Desktop remains installed as-is; the owner's shift of daily use to the Webapp is a workflow choice, not repo work.
- Pinning-policy or supervision changes (KTD7).
- Messaging-platform plugin migrations — upstream auto-migrates homes that used the six platforms that left core; this deployment's platform set is untouched by the manual-install caveat (`.env`-only DingTalk/WeCom/Yuanbao setups, which this deployment does not have).
- SSH env passthrough — verified separately in its own learning; nothing in the window touches it.

### Deferred to Follow-Up Work

- Re-read the v1.1.0 curated release notes when they ship (they will document the full v1.0.0+ window, including the v1.0.1 "~311 PRs undocumented on purpose" gap).
- Consider a v1.0.3+ bump after field exposure (372-PR rollup: the Webapp paging-test fix that v1.0.2 waived, plugin platform-adapter hot-reload, self-resuming goals, ahead-of-time compaction summaries, and the Windows Desktop 0x80073D02 in-app-update workaround the owner's Desktop app hits when it updates).
- Optionally register the Webapp with Nous Portal for OAuth sign-in (vs password) — owner choice after adoption settles.
- Dated 2026-12-13: upstream has moved since the Sources snapshot — v1.0.3-era canaries are shipping (plugin auto-update review changes), and Docker Hub `stable`/`latest` were repointed after 2026-12-12. Re-read the release page before the follow-up bump.

#### Scope Boundaries.D1. Deferred v1.0.3 bullet carries the real delta
**Decision:** The deferred v1.0.3+ bullet names the window's actual contents (372-PR rollup: paging fix, plugin platform-adapter hot-reload, self-resuming goals, compaction summaries, the Windows Desktop 0x80073D02 workaround), not just the waived paging test.
**Why:** The owner will size the deferred bump from this bullet; sizing it by one fix repeats the stale-advice rot the migration learning warns the next migration inherits.
**Source:** user, 2026-12-13 approved review agent Adversarial's proposal

#### Scope Boundaries.D2. Sources currency noted in Deferred
**Decision:** Deferred to Follow-Up Work carries a dated note (2026-12-13) that upstream moved after the snapshot; the release page is re-read before the follow-up bump.
**Why:** Sources is a 2026-12-12 snapshot — canaries and floating-tag repoints since then are invisible to a reader treating it as current.
**Source:** user, 2026-12-13 approved review agent Adversarial's proposal

---

## Risks & Dependencies

- v1.0.2 has ~36 hours of field exposure and is already superseded by v1.0.3. Mitigation: full checklist + smoke test; rollback mechanics (revert `FROM`, restore `/opt/data`) are report content in U3 (post-upgrade report), not plan steps.
- v1.0.2 shipped with waived tests, including a Webapp paging test failing on CI timing (fix merged after this tag). Watch paging behavior in the Webapp; a reload is the workaround if it reproduces.
- Webapp misconfiguration can lock the owner out: host binding left at 127.0.0.1 (unreachable outside the container), port not mapped in run config, or password unset before opening the host. Mitigation: KTD5 ordering — password first, then host/port, verified with `hermes webapp --status` and a one-use link from inside the container.
- Default catalog plugins install themselves on update (Hermes Mobile is the notable one). New entries in `hermes plugins list` post-swap are expected, not a failure; disable if unwanted.
- Deprecation notices from `hermes dashboard`/`serve` will appear in logs and CLI output. No action; revisit only if a future release removes the commands.
- Image grows 3.23GB → 3.28GB (+50MB). Trivial, but recorded for deployment-host disk budgeting.
- The `pnpm: not installed or outdated` cosmetic warning from v0.23.4 persists. Do not chase it; do not add pnpm to the image.

#### Risks.D1. Rollback mechanics reported, not prescribed
**Decision:** The first risk bullet no longer prescribes rollback steps; the mechanics (revert `FROM`, restore `/opt/data`) and their data-loss horizon are report content in U3 (post-upgrade report).
**Why:** Deployment operations are the owner's domain; the plan reports implementation-affecting changes instead of prescribing them.
**Source:** user, 2026-12-12 "I'm not sure why you're concerned with rollback"

---

## Documentation / Operational Notes

Deploy sequence after the image swap (from the migration learning, extended for adoption):

```bash
# 1. Swap the image (recreate the container on v1.0.2).
# 2. Verify: uv, claude, nano resolve; EDITOR/VISUAL intact.
# 3. Adopt the Webapp (U2): password, then host/port.
# 4. Feasibility gate, then retire the dashboard fallback habit.
```

Scheduled jobs created from a Desktop or Web chat now deliver to the Inbox surface instead of posting into the chat — a visible behavior change after the swap, not a regression.

The post-upgrade report follows `docs/solutions/workflow-issues/hermes-upgrade-report-contract.md` — every line filled, `UNKNOWN` where unverified, LOG LINE appended.

#### Docs.D1. Deployment-orchestration lines trimmed
**Decision:** The deploy sequence drops its backup step and honcho verify, and the bookmarks-move line is removed; port changes and their meaning are report content (see U3.D1).
**Why:** Same role boundary as U3.D1 — the plan reports, the deployer orchestrates; the pre-swap backup advisory lives in the report's implementation-affecting notes.
**Source:** user, 2026-12-12 "Yes, trim them"

---

## Implementation Units

### U1. Bump base image to v1.0.2 under the full migration checklist

**Goal:** Base image is v1.0.2 with every wrapper assumption re-verified before merge.
**Requirements:** R1 (explicit v1.0.2 tag), R2 (checklist verifications), R3 (real-entrypoint smoke test).
**Dependencies:** none.
**Files:** `Dockerfile`
**Approach:** Read first, then touch the Dockerfile — the learning's rule.

1. Re-confirm the assumption set against the pulled image (plan-time baseline, 2026-12-12 — re-check cheaply, don't skip):

   | Assumption | v0.23.4 | v1.0.2 (verified 2026-12-12) |
   |---|---|---|
   | Base OS / package manager | Debian 13, apt-get | Debian 13 (trixie), apt-get — unchanged |
   | pm-pinned uv | `/opt/hermes/tools/uv-*` | `uv-0.13.5-linux-x64` — glob symlink valid |
   | Sealed venv | `/opt/hermes/.venv` | present, python 3.14 |
   | node / npm majors | 26 / 12 | v26.12.1 / 12.2.2 — `--prefix`/`--allow-scripts` flags stay |
   | s6 cont-init | `/etc/cont-init.d/` (3 scripts) | same path, same 3 scripts |
   | User / entrypoint | root, `entrypoint-dispatch.sh` | identical |

2. Change `FROM` to `nousresearch/hermes-agent:v1.0.2`. Nothing else (KTD3). Keep final `USER root`; keep Claude Code unpinned (KTD7).
3. Build; smoke test detached with a TTY (`docker run -d -t`) so s6 runs as PID 1, against a throwaway volume — image-intrinsic checks only. Verify: container reaches running state, `uv`/`claude`/`nano` resolve, `claude --version` prints, `EDITOR`/`VISUAL` intact.

**Patterns to follow:** The checklist in `docs/solutions/workflow-issues/migrate-hermes-agent-image-to-v0-22-5-pm-rework.md` (steps 1–9), and the v0.23.4 bump's unit of the same shape in `docs/plans/2026-11-24-001-feat-nano-editor-base-bump-plan.md`.
**Test scenarios:**

- Happy path: build succeeds on v1.0.2; smoke boot reaches running state with s6 bootstrap complete.
- Happy path: `uv`, `claude`, `nano` resolve on PATH in the running container; `claude --version` succeeds; `EDITOR=nano`/`VISUAL=nano` present.
- Edge case: new default plugins (e.g. Hermes Mobile) appear in `hermes plugins list` — expected, not a failure.
- Edge case: if `/opt/hermes/tools/uv-*` moved, locate the new pm-pinned uv path and update the symlink rather than dropping it.
- Error path: build or boot fails → stop, record findings, do not merge a partially verified bump.

**Verification:** All checks above pass on the built v1.0.2 image; migration-learning checklist walked end to end.
**Test expectation note:** image-build/deploy config; the checks above are the verification — no test suite applies.

#### U1.D1. Smoke test scoped to image-intrinsic checks
**Decision:** U1's smoke test runs against a throwaway volume and verifies only image-intrinsic checks; honcho and other volume-state checks moved out entirely (see Requirements.D1).
**Why:** Honcho lives in `/opt/data` on the persistent volume — a no-volume smoke run false-fails on it, and mounting the production volume before the backup risks data; volume state is the deployment's concern, not the image's.
**Source:** user, 2026-12-12 approved review agent Feasibility's proposal, re-scoped by the honcho directive

### U2. Adopt the Webapp on the deployment (runtime config, feasibility-gated)

**Goal:** The Webapp is the deployment's primary web surface, served by the gateway, reachable off-container with sign-in; the dashboard fallback is retired only after parity is proven.
**Requirements:** R4 (Webapp served, reachable, sign-in enforced), R5 (feasibility gate), R6 (no web config in the image).
**Dependencies:** U1 (base bump deployed) — adoption config targets the running v1.0.2 container.
**Files:** none in this repo — configuration lands in the deployment's run config (port mapping) and the container's persistent-volume `config.yaml` (`HERMES_HOME=/opt/data`).
**Approach:**

1. Post-swap, check for legacy dashboard/serve backends: `hermes gateway migrate --backends` reports and moves old `hermes dashboard`/`serve` services onto the host gateway (Restore rolls back). The deployment's dashboard was fallback-only, so expect little to move.
2. Set sign-in before opening access: `hermes webapp password` (username and password).
3. Enable and bind: `hermes webapp --host <addr> --port 9120 --no-open` inside the container — saves `webapp.enabled: true`, `webapp.host`, `webapp.port` to the persistent-volume `config.yaml`, builds the bundle if the shipped receipt is stale, restarts the gateway, and prints a one-use sign-in link.
4. Feasibility gate (KTD6): exercise in the Webapp the capabilities that previously sent the owner to the dashboard — the Olympus redesign (default in Webapp), saved connections, agent/system pages. Retire the dashboard fallback only when nothing sends the owner back; the deprecated dashboard stays available until then.
5. Leave `dashboard.sessions` at its new `gateway` default (dashboard chats now run in the profile's gateway). Record any behavioral oddity; the `legacy` escape hatch exists but is not the plan.

**Patterns to follow:** Runtime-admission pattern from the migration learning (config on the persistent volume, not the image) — same reasoning as honcho's install path.
**Test scenarios:**

- Happy path: `hermes webapp --status` reports the gateway serving the Webapp; the one-use link loads the workspace from a machine outside the container.
- Happy path: beyond-localhost access demands sign-in; the password set in step 2 authenticates.
- Happy path: a chat round-trip works in the Webapp (send, reply, history listed).
- Edge case: Webapp paging fails to advance (known waived CI flake) — reload the view; if it reproduces consistently, record it and weigh the deferred v1.0.3 bump.
- Edge case: scheduled-job results appear in the Inbox rather than the chat — expected v1.0.0 behavior change, verify it is understood, not broken.
- Error path: link unreachable from outside → check `webapp.host` binding (not 127.0.0.1), the run-config port mapping, then container logs for the gateway's listen address.

**Verification:** Owner confirms the Webapp covers the former dashboard fallback uses (feasibility gate passed) and daily use no longer needs the dashboard.

#### U2.D1. Port-mapping imperative removed from step 3
**Decision:** U2 step 3 no longer says "Map the port in the deployment's run config"; the create-time port-mapping fact stays as report content in U3.D1 (implementation-affecting notes) for the end-user to consume.
**Why:** Plans do not prescribe deployment orchestration — the repo's role boundary — and the imperative as written lands after the container exists, contradicting the plan's own create-time fact.
**Source:** user, 2026-12-13 "This needs to be a note in the report for the end-user to consume"

### U3. Post-upgrade report and migration-learning refresh

**Goal:** The bump closes out per the repo's reporting contract and the learning ledger carries the v1.0.2 transition.
**Requirements:** R7 (HERMES UPGRADE SUMMARY block), R8 (learning entry + LOG LINE).
**Dependencies:** U1 (bump verified), U2 (adoption outcome known — fills TOOLS & SURFACES and MANUAL STEPS lines).
**Files:** `docs/solutions/workflow-issues/migrate-hermes-agent-image-to-v0-22-5-pm-rework.md`, `docs/hermes-upgrade-ledger.md` (new), `docs/solutions/workflow-issues/hermes-upgrade-report-contract.md`, `CONCEPTS.md`, `CLAUDE.md`
**Approach:** Write the report ending with the contract block — prev tag v0.23.4, new tag v1.0.2, deprecations (dashboard/serve), config deltas (`webapp.enabled`/`host`/`port`, `dashboard.sessions` default), new default plugins, deployment steps verbatim, regression watchlist (Webapp paging, webapp reachability). Add an implementation-affecting-notes section, report content only: webapp exposure (sign-in grants agent control — shell, `/opt/data`, forwarded credentials; deployer owns network scope and TLS); plugin dispositions (Hermes Mobile auto-installs and enables — record what each new default reaches and kept-or-disabled); port changes and meaning (9119 deprecated but alive, 9120 the primary, sign-in required beyond localhost; port mappings are create-time, so the 9120 mapping belongs on the v1.0.2 recreate); rollback mechanics (revert `FROM` plus restore `/opt/data`; data-loss horizon is the backup timestamp; pre-swap backup advised because booting any image mutates the volume); honcho interaction change (v1.0.0 fixed the memory-plugin load class — noted only, no verification steps). Establish the LOG LINE ledger in its own document, `docs/hermes-upgrade-ledger.md`: backfill v2026.8.3 → v0.22.5 (2026-10-31) and v0.22.5 → v0.23.4 (2026-11-24), append v0.23.4 → v1.0.2. Append the learning doc's v1.0.2 update: assumptions-held table from U1, webapp-adoption notes, new findings. Commit the doc set with the report — `CONCEPTS.md` web-surface entries, this plan, `CLAUDE.md` agent role boundary — doc-only, straight to main. Index the ledger where report writers look for it: add `docs/hermes-upgrade-ledger.md` to `CLAUDE.md`'s Key documents list, and name that file in the report contract's Notes as the LOG LINE ledger's home.
**Patterns to follow:** The v0.23.4 update section already in the learning doc; the report contract's block format verbatim.
**Test scenarios:**
- Test expectation: none — documentation unit; verification is the contract checklist itself (every line filled or `UNKNOWN`, ≤400 words, commands verbatim).

**Verification:** Report ends with a complete block; learning doc's `last_updated` bumps; `docs/hermes-upgrade-ledger.md` ends with `2026-12-12 | v0.23.4 → v1.0.2 | ...`.

#### U3.D1. Report carries implementation-affecting notes
**Decision:** U3's report gains an implementation-affecting-notes section — webapp exposure, plugin dispositions, port changes and their meaning, rollback mechanics, the honcho interaction change — notes only, no prescribed steps.
**Why:** The repo's agent role boundary (durable in `CLAUDE.md`): research, report, and make requested changes; implementation concerns surface as report notes, nothing more.
**Source:** user, 2026-12-12 "Your job in this repository is to research, report, and make the requested changes. If there is a change that can effect implementation, it needs to be noted in the report, that is all"

#### U3.D2. Doc-commit task added
**Decision:** U3 commits the doc set — `CONCEPTS.md` web-surface entries, this plan, `CLAUDE.md` agent role boundary — straight to main alongside the report.
**Why:** The glossary entries and the role-boundary section existed only as uncommitted working-tree edits; no unit landed them.
**Source:** user, 2026-12-12 approved review agent Documentation's proposal

#### U3.D3. Ledger indexed where report writers look
**Decision:** U3's doc-commit task additionally indexes the ledger — `docs/hermes-upgrade-ledger.md` joins `CLAUDE.md`'s Key documents list, and the report contract's Notes name that file as the LOG LINE ledger's home (the contract doc joins U3's Files).
**Why:** The next bump's report writer follows `CLAUDE.md`'s Key documents into the report contract; without a pointer there, the ledger stops being appended after its establishment cycle.
**Source:** user, 2026-12-13 approved review agent Documentation's proposal

---

## Sources & Research

- GitHub releases `NousResearch/hermes-agent` (fetched 2026-12-12): v1.0.0 "Olympus" curated notes — dashboard/`serve` deprecation with `dashboard.sessions: gateway` default (#164247, #165117, #163897); `hermes webapp` enabling `webapp.enabled` with `--host`/`--port` (#165115); `hermes gateway migrate --backends` (#152245, #157376); Honcho/OpenViking memory-plugin load fixes (#157478, #157837); Docker volume/restart fixes (#148532, #161733, #165405); default catalog plugins incl. Hermes Mobile (#154858, #165323); "start at login" excludes Docker (#165216). v1.0.1 (~311 PRs, undocumented until v1.1.0) and v1.0.2 (desktop builds; waived Webapp paging CI flake) rollups.
- Docker Hub `nousresearch/hermes-agent` tags (fetched 2026-12-12): `v1.0.2` stable pushed 2026-12-11T08:06Z (amd64+arm64); `v1.0.3` = `stable` = `latest` pushed 2026-12-12T20:36Z; `v0.24.0` never shipped; new `-desktop` flavor tags exist and are out of scope.
- Local inspection of `nousresearch/hermes-agent:v1.0.2` (2026-12-12): Debian 13 (trixie) with apt-get; `/opt/hermes/tools/uv-0.13.5-linux-x64`; `/opt/hermes/.venv` (python 3.14); node v26.12.1 / npm 12.2.2; `/etc/cont-init.d/` = `01-hermes-setup`, `015-supervise-perms`, `02-reconcile-profiles`; `USER root`, entrypoint `/opt/hermes/docker/entrypoint-dispatch.sh` (identical config to v0.23.4); image 3.28GB; no EXPOSE ports; `HERMES_HOME=/opt/data`; `hermes plugins` subcommand set is a superset of v0.23.4's (adds `config`, `doctor`, `adopt`, …); `hermes webapp --help` confirms `--host`/`--port`/`--no-open`, `password`, `register`, `--status`; `hermes gateway --help` confirms `migrate` ("Converge every per-profile gateway onto the ONE host gateway").
- `docs/solutions/workflow-issues/migrate-hermes-agent-image-to-v0-22-5-pm-rework.md` — the bump checklist this plan follows.
- `docs/solutions/workflow-issues/hermes-upgrade-report-contract.md` — the closing report block.
