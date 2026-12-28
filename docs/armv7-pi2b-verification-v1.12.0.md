# Raspberry Pi 2B verification: published pi 1.12.0

Date: 2026-12-28. Board: Raspberry Pi 2 Model B, `armv7l`, Raspbian 13 (trixie), Node v22.23.2, npm 10.9.8; no `sudo`.

## Installer acceptance (in place on the board)

This run **upgraded the board's global install** from the previously verified 1.10.0 to
`@earendil-works/pi-coding-agent@1.12.0`:

```bash
HOST=pi2@<board> PI_PKG='@earendil-works/pi-coding-agent@1.12.0' scripts/pi2-armv7/pi2-pi-agent.sh all
```

- Installer result: **11/11 acceptance checks passed**; `scripts/pi2-armv7/pi2-pi-agent.sh verify` independently accepted the captured log (`scripts/pi2-armv7/logs/install-20261228-134006.log`).
- `pi --version` → `1.12.0`; `pi --help` succeeded; Node's built-in `node:sqlite` loaded.
- No `linux-arm` (ARMv7) native prebuild was present — the npm package still ships only darwin-arm64/x64, linux-arm64/x64 and win32-arm64/x64 prebuilds, so the CLI runs on the JS path.
- Measured by the installer: `pi --version` startup **4.87 s**; Node baseline RSS **39 MiB**; Node installation **187 MB**; pi package **171 MB**; board disk free after the run **2.6 GB**.
- The board's existing user files were not touched apart from the pi install in `~/.local`.

The published package still carries no `os`/`cpu` restriction and declares `engines.node >=22.19.0`, which the pinned Node 22.23.2 satisfies.

PC-side checks: `scripts/pi2-armv7/selftest.sh` passed **13/13** after the upstream merge, including the refusal paths (non-ARMv7 host, `--dry-run` changing nothing, unreachable board, verifier rejecting a v24 Node, a stray `.node` and a root run). `bash -n` passed on the installer scripts.

## Local model requests

Run against the board's own loopback llama.cpp server (Qwen2.5-0.5B Q4, `ctx-size 8192`, `q8_0` KV, started from `~/llama/models.ini` with `llama-server --models-preset models.ini --host 127.0.0.1 --port 8080`) using the board's existing `~/.pi` provider entry (`llama.cpp`, `baseUrl http://127.0.0.1:8080/v1`, `api openai-completions`, `contextWindow 8192`, `maxTokens 512`):

```bash
pi -p -nt --no-session "Reply with exactly: PI-1.12.0-LOCAL-OK"
```

- cold: **189 s**, `rc=0`, text `PI-1.12.0-LOCAL-OK`.
- warm: **17 s**, `rc=0`, text `PI-1.12.0-LOCAL-OK`.

`llama-server` was stopped afterwards; the board is left without the server running, as it was before the test. These requests verify the local request/response path only — not tool execution, source builds, gateway behavior, or model answer quality. No session was saved (`--no-session`).

A remote-provider turn was not attempted in this round; the board's `xai` OAuth refresh token remains stale from the earlier verification round, and no credential was modified.

## Scope

This validates the published npm package and the installer path on Pi 2B, and it leaves the board on 1.12.0. It is not a source-build test: the fork's monorepo pre-commit (`npm run check`) was not run because the local `node_modules` were still from v1.10.0 and the upstream v1.12.0 lockfile was merged wholesale; the ARMv7 scripts were verified with their own self-test instead. No tool call was made.

Only the `v1.12.0` tag is synced; the 62 commits on upstream `main` after it are not included.
