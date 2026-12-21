## What does this PR change?

<!-- One paragraph: before -> after. Name the tier/platform (Linux Docker,
     Linux no-Docker, Windows, Proxmox, OpenWrt) or say "docs-only". -->

## Why

<!-- The problem it solves or the boundary it adds/locks down. -->

## Checklist (see AGENTS.md / CONTRIBUTING.md)

- [ ] Docs updated (`docs/*.md` + matching `skills/hermes-ssh-least-privilege/references/*.md`) in the same commit
- [ ] `CHANGELOG.md` entry added under `## [Unreleased]` (no version bump, no `[x.y.z]` heading)
- [ ] `bash -n scripts/linux/*.sh tests/*.sh` clean
- [ ] All `.ps1` files pure ASCII
- [ ] Harnesses pass locally: Docker 130/0 and no-Docker 38/0 (`unshare -Urm bash tests/harness*.sh /tmp/<dir>`)
- [ ] `python3 tests/ubus_client_test.py` 3/3 (if the OpenWrt client or its skill reference changed)
- [ ] No secrets, private addresses, internal hostnames, or key material in the diff
- [ ] Security posture unchanged or stricter; no widened grants
