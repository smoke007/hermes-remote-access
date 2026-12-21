# AGENTS.md

Rules for coding agents (and any contributor) changing this repo.
`CONTRIBUTING.md` is the entry point; this file is the rule list you can apply
mechanically.

## Project in one line

Least-privilege remote access for Hermes agents: read-only SSH jails, exact-argv
allowlists, no-Docker rbash, Windows tiers, Proxmox API access, and OpenWrt
read-only accounts. Everything you add must **tighten a boundary, prove a
boundary, or explain a boundary** — never loosen one for convenience.

## Hard rules

1. **This tree is public.** Never add: private keys or key material, tokens,
   passwords, internal hostnames or usernames, private LAN/tailnet addresses,
   MAC addresses, or SSH fingerprints. Test fixtures must use obviously fake
   values (`FakeTestKeyNotARealKey`-style keys, `192.168.1.1` example addresses).
2. **`.ps1` files must be pure ASCII** and target Windows PowerShell 5.1
   (no `pwsh`-only syntax, no .NET-Core-only APIs such as
   `[Environment]::TickCount64`).
3. **Fail-closed or don't.** Deploy order is harden → start → account last;
   rollback removes credentials first. A helper that "works" by widening a
   grant is rejected.
4. **Exact allowlists only.** Never add a wildcard, a shell, an interpreter, or
   a tool with state-changing modes to a privilege/command allowlist. New
   remote commands get an exact-argv match and, where the platform allows, a
   non-mutating `selftest` (see `scripts/openwrt/ubus-readonly-client.py`).
5. **Docs move with code.** A behavior change updates the matching
   `docs/*.md` and the skill reference
   (`skills/hermes-ssh-least-privilege/references/*.md`) plus a `CHANGELOG.md`
   entry under `## [Unreleased]` — in the same commit.
6. **Versions are maintainer-owned.** Do not bump `version:` in
   `skills/*/SKILL.md` and do not create `## [x.y.z]` CHANGELOG headings; add
   to `[Unreleased]` only. Maintainers cut releases and tags.
7. **Skill tree stays scanner-safe.** Files under `skills/` must not reference
   `~/.hermes` env wiring, credential paths, or secrets — the Hermes skill
   scanner treats those as suspicious and the skill must remain installable.
8. **Platform honesty.** Windows support is Windows 11 only (the installer
   gate rejects Windows 10); no-Docker Linux confinement is LITE and must be
   described as such. Never claim a capability a script does not have.
9. **Commit subjects**: conventional style, `type(scope): summary` —
   `feat(windows):`, `fix(openwrt):`, `docs(...)` (see `git log` for tone).
10. **Windows-network-logon reality.** OpenSSH sessions are network logons:
    SCM/WMI/COM are denied for standard accounts. New Windows diagnostics use
    registry, .NET, `netstat`/`schtasks`/`netsh`, counters, or event-log
    queries — never `Get-CimInstance`/`Get-Service` from the wrapper.

## Checks every PR must pass (see `tests/README.md` for details)

```bash
git diff --check
bash -n scripts/linux/*.sh tests/*.sh
# .ps1 files pure ASCII (no byte > 127)
python3 - <<'EOF'
from pathlib import Path
bad = [str(p) for p in Path('scripts').rglob('*.ps1')
       if any(b > 127 for b in p.read_bytes())]
assert not bad, bad
EOF
unshare -Urm bash tests/harness.sh /tmp/hra-h1          # 130 pass / 0 fail
unshare -Urm bash tests/harness_nodocker.sh /tmp/hra-h2 # 38 pass / 0 fail
python3 tests/ubus_client_test.py                       # 3/3
```

Also scan your own diff for anything secret-shaped before opening the PR — the
tree currently carries no token-shaped strings outside the fake fixtures, and
it should stay that way.

## PR expectations

- One feature or one fix per PR; small diffs preferred.
- Describe before/after behavior; include the exact command or config line
  added, and the tier/platform it applies to.
- If you change an assertion count, update **every** place that count is
  quoted (`tests/README.md`, `README.md`, `docs/`, `CHANGELOG.md`) in the same
  commit.
- PRs land on `main` and ship with the next tagged release; maintainers handle
  versioning, tagging, and release notes.
