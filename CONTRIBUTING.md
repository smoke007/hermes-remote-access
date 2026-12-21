# Contributing

Thanks for helping make `hermes-remote-access` better. Start here, then read
[`AGENTS.md`](AGENTS.md) — it is the mechanical rule list (sanitization,
fail-closed design, doc/changelog pairing) that both humans and coding agents
apply.

## Getting set up

```bash
git clone https://github.com/smoke007/hermes-remote-access.git
cd hermes-remote-access
# Linux harnesses run in a user namespace - no VM or Docker needed:
unshare -Urm bash tests/harness.sh /tmp/hra-h1          # 130 pass / 0 fail
unshare -Urm bash tests/harness_nodocker.sh /tmp/hra-h2 # 38 pass / 0 fail
python3 tests/ubus_client_test.py                       # 3/3
```

Read the guide for the platform you are changing (`docs/`) and the matching
skill reference (`skills/hermes-ssh-least-privilege/references/`) before
touching anything. `tests/README.md` explains the harnesses and the Windows
acceptance sweeps.

## Before you open a PR

- Run the checks above; add a line to `CHANGELOG.md` under `## [Unreleased]`.
- Update docs in the same commit as the behavior change.
- Check the box list in the PR template.

Good first contributions: docs fixes, a new read-only diagnostic with an
exact-argv allowlist entry plus verify coverage, a guide correction you hit
yourself, or a test that locks in a failure you observed. Security-sensitive
design changes are best opened as an issue/discussion first — this repo is
deliberately conservative about what it grants.

## Reporting security issues

Please use GitHub's private vulnerability reporting (Security tab) rather than
a public issue.
