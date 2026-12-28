# Running `pi` on a Raspberry Pi 2 Model B (ARMv7)

> Language／語言：[繁體中文](armv7-pi2b.md) ｜ [**English**](armv7-pi2b.en.md) ｜ [简体中文](armv7-pi2b.zh-CN.md) ｜ [日本語](armv7-pi2b.ja.md) ｜ [한국어](armv7-pi2b.ko.md) ｜ [Español](armv7-pi2b.es.md)

**Verdict: yes, it runs — `@earendil-works/pi-coding-agent@1.12.0` was tested on a physical Pi 2B.**
No agent source changes are required to run the published npm package. This branch adds two small
enabling changes so that "building from source on ARMv7" and "a future ARMv7 native helper" are not
blocked by the architecture (see [What this fork changes](#4-what-this-fork-changes)). The v1.5.0
(2026-11-04) and v1.5.2 (2026-11-16) isolated installer runs, and the v1.12.0 (2026-12-28) in-place
upgrade on the board, all passed the 11 acceptance checks.

- Target board: Raspberry Pi 2 Model B (armv7l, 4x900 MHz, 921 MiB RAM), Raspbian GNU/Linux 13 (trixie)
- Latest hardware test: **2026-12-28 with the published `@earendil-works/pi-coding-agent@1.12.0`**, which upgraded the board's global install in place from 1.10.0; plus a local-model request test at 8K context (cold 189 s / warm 17 s).
- Sync status: the fork's `main` includes upstream stable **v1.12.0**. Further unreleased upstream `main` commits are not included.
- Current v1.12.0 report: [`armv7-pi2b-verification-v1.12.0.md`](armv7-pi2b-verification-v1.12.0.md) records 11/11 installer acceptance, the in-place upgrade and the local-model test; the [v1.5.2 record](armv7-pi2b-verification-v1.5.2.md) stays as history.
- The v1.12.0 model test verified CLI startup and local-model requests; it did **not** test tool calls or a source build.
- 繁體中文原版：[`armv7-pi2b.md`](armv7-pi2b.md)

---

## 1. Three decisive facts

| Fact | Evidence |
| --- | --- |
| **Node 22 has official armv7l builds; Node 23+ does not** | `nodejs.org/dist/index.json`: every v22 release ships `linux-armv7l` (**35/35**, including all 11 releases >= 22.19, latest v22.23.2); none of the 12 most recent releases (v23+) do. This repo requires `engines.node >= 22.19.0` → **only the v22 line satisfies it** |
| **The official prebuilt binaries contain no armv7** | Release assets are `linux-x64` / `linux-arm64` / `darwin-x64|arm64` / `windows-x64|arm64` only, and `build-binaries.yml` lists exactly those four platform cases → the official tarball is **not usable** |
| **The npm package route has no native obstacle** | `@earendil-works/pi-coding-agent@1.12.0`: **no `os`/`cpu` restriction**, ships a prebuilt CLI (`dist/bundle/*.js`), depends only on plain JS or wasm (`photon-node` carries `photon_rs_bg.wasm`), `canvas` is a `devDependency` only, and the session backend uses Node's built-in `node:sqlite` |

The only functional loss: the TUI's native X11/clipboard helper (`linux-platform-x11.node`) ships
prebuilds for x64/arm64 only, and the loader `packages/tui/src/native-platform.ts` returns `undefined`
for any other architecture. `packages/tui/native/linux/README.md` states this itself — "Coding-agent
falls back to command-line tools when native reads are unavailable" — so on ARMv7 this is a
**documented, intentional degradation**: nothing crashes, it just loses clipboard/image integration.

Measured on the board with the installed npm package (1.5.0 run):

```text
process.arch = arm, process.platform = linux
getNativeClipboard()      -> undefined
getNativePlatformHelper() -> undefined
```

## 2. Historical v1.5.0 acceptance measurements (2026-11-04)

| Check | Measured |
| --- | --- |
| Architecture | `armv7l` (Raspbian 13 trixie), kernel-provided `uname -m` |
| Identity | uid 1000, **no sudo anywhere** (installed into `$HOME`) |
| Node | **v22.23.2** (official `linux-armv7l` tarball, 26,338,176 bytes) |
| `node:sqlite` | **available** → the session backend needs no native module |
| CLI | **`pi --version` → 1.5.0**; `pi --help` prints normally |
| npm install | `changed 123 packages in 4m` (npm 10.9.8, 1.4.0 → 1.5.0 reinstall check; the first upgrade was `added 2 packages, and changed 121 packages in 3m`) |
| Bundled prebuilds | only `darwin-arm64|x64`, `linux-arm64|x64`, `win32-arm64|x64` — **no `linux-arm` (armv7)** |
| Startup | `pi --version` **5.35 s** (acceptance run), **4.69 / 4.70 / 6.06 s** on re-runs |
| Memory | `node` baseline RSS **39 MiB**; `pi --version` child peak 77 MB; 587 MiB available, no OOM |
| Disk | Node 187 MB + pi package 158 MB (1.2 GB free in `$HOME`) |

> Real model turns: **verified on the board on 2026-10-01, re-verified with 1.4.0 on 2026-10-27 and with 1.5.0 on 2026-11-04**
> (the Pi runs its own `llama-server`; no PC
> and no external API). Recipe and measurements: section 8. pi 0.99.2's built-in local path is still
> the llama.cpp router addressed through `LLAMA_BASE_URL` (it does not talk to LM Studio's
> OpenAI-compatible API).

## 3. Install and use

On the Pi 2B (**no sudo needed**; everything installs into `$HOME`):

```sh
# 1) Node 22 armv7l (official tarball; do not use NodeSource or v23+)
curl -fsSLO https://nodejs.org/dist/v22.23.2/node-v22.23.2-linux-armv7l.tar.xz
mkdir -p ~/opt && tar -xJf node-v22.23.2-linux-armv7l.tar.xz -C ~/opt
ln -sfn ~/opt/node-v22.23.2-linux-armv7l ~/opt/node22

# 2) CLI
export PATH="$HOME/opt/node22/bin:$HOME/.local/bin:$PATH"
node -v                      # v22.23.2
npm install -g --prefix ~/.local @earendil-works/pi-coding-agent
pi --version                 # 1.12.0

# 3) Persist it (append to ~/.bashrc)
echo 'export PATH="$HOME/opt/node22/bin:$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

To build **from source** (this repo itself):

```sh
git clone https://github.com/matttest0080-prog/pi.git && cd pi
npm ci && npm run build      # on armv7 this needs the build.sh change below
```

> That source-build path has **not** been verified end to end on the board. What *is* measured on the
> board is the architecture gate itself: upstream's `packages/tui/native/linux/build.sh` exits **1**
> ("Unsupported Linux architecture: armv7l"), this fork's version prints a skip notice and exits **0**.
> Everything after that gate (a full TypeScript monorepo build on a 921 MiB board) is untested.

This branch ships three scripts tested against real hardware and a self-test (`scripts/pi2-armv7/`):

```sh
scripts/pi2-armv7/install-pi-on-pi2.sh              # on the Pi: gates -> install -> verify -> measure
scripts/pi2-armv7/install-pi-on-pi2.sh --dry-run    # print the steps, change nothing
scripts/pi2-armv7/install-pi-on-pi2.sh --check-only # inspect the current state, install nothing
scripts/pi2-armv7/pi2-pi-agent.sh probe|install|verify|all   # drive the board over SSH from a PC
scripts/pi2-armv7/selftest.sh                       # the tools' own self-test (negative paths included)
```

They are deliberately **fail-closed**: not `armv7l`, running as root, Node that is not v22, an
ARMv7-specific prebuild appearing, any non-v22 Node trace in the log, or any failing step — each is
refused explicitly with a non-zero exit status.

## 4. What this fork changes

**Running the CLI needs no code change at all** (the hardware result above is the proof). The two
changes below only keep "build from source on armv7" and "a real ARMv7 native helper, if someone builds
one" from being blocked; both carry the reason in a comment:

| File | Change | Why |
| --- | --- | --- |
| `packages/tui/native/linux/build.sh` | for `armv7l`/`armv6l` print an explicit notice and **exit 0** (compile nothing) | the original `case` only knew `x86_64`/`aarch64` and `exit 1` for everything else, so `npm run build` failed on a Pi 2. ARMv7 has no prebuild and the loader never requests one, so an explicit skip is correct where "fail the whole workspace build" is not |
| `packages/tui/src/native-platform.ts` | the loader's architecture check also accepts `arm` | so an operator who **compiles an ARMv7 helper locally** can actually use it; with no helper the behaviour is unchanged (the `require` throws and the function returns `undefined`). Note: the npm package ships prebuilt JS, so this only takes effect after a **rebuild** |

Neither change affects x64/arm64 behaviour.

## 5. Undo

```sh
# remove only the pi part (~/.local may be shared with other tools, e.g. hermes on the same board)
rm -rf ~/.local/lib/node_modules/@earendil-works ~/.local/bin/pi
rm -rf ~/opt/node22 ~/opt/node-v22.23.2-linux-armv7l
```

## 6. Reproducing this verification

```sh
scripts/pi2-armv7/selftest.sh                                   # tool self-test (on the PC, board untouched)
scripts/pi2-armv7/pi2-pi-agent.sh all                            # probe -> install -> verify
scripts/pi2-armv7/pi2-pi-agent.sh verify docs/armv7-pi2b-verification.md
```

## 7. Notes and failure modes this work caught

- **The two real bugs found during installation were caught by the gates, not afterwards.** The
  official Node tarball extracts into a directory that keeps the `v` prefix
  (`node-v22.23.2-linux-armv7l`); and the first version of the acceptance criterion said
  "`node_modules` must contain no `.node` at all", which is wrong — the package legitimately ships
  other platforms' prebuilds. The correct invariant is "**no ARMv7-specific prebuild** exists *and* the
  CLI starts".
- **Package metadata was re-checked before restating the claim for 1.4.0**: still no `os`/`cpu`
  restriction, and `pi-tui` still ships exactly six prebuilds (x64/arm64 for darwin/linux/win32) with no
  `linux-arm`.
- **The upstream sync does not touch the ARMv7 work**: after merging upstream `fbad9bea7` (157 commits,
  v1.3.0 → 1.4.0), the ARMv7 delta files (12 documents, 4 scripts, the README section and the two code
  edits) are byte-identical; the only file upstream changed here in this cycle is `.gitignore` (it adds
  `.pi/settings.json`), and the fork's `scripts/pi2-armv7/cache/` line is preserved.

---

## 8. Board-local model turns (verified on real hardware, 2026-10-01)

pi 0.99.2 completed real turns on a Raspberry Pi 2 Model B with **the model and server running on the
board itself** - no PC and no external API:

- **Cross-building `llama-server`** when the board has no cmake and the host has no cross toolchain:
  fetch Ubuntu's armhf-cross `.deb` files with `apt-get download` and unpack them into `$HOME` with
  `dpkg -x` (no sudo). The assembler needs
  `LD_LIBRARY_PATH=<prefix>/usr/lib/x86_64-linux-gnu` (that is where `libbfd-2.38-armhf.so` lands), and
  linking needs `--sysroot=<prefix>` plus `-static-libstdc++ -static-libgcc`. Measured artifact:
  13.5 MB; on the board `llama-server --version` reports `0.3.0-dev (build 10734, commit 121201a7b)`.
- **Run it in router mode**: `llama-server --models-preset <ini> --host 127.0.0.1 --port 8080`.
  The preset file is required (models then report `source=preset`); with `--models-dir` they report
  `source=models_dir` and pi's `modelIsSelectable()` filters them out (symptom: `/models` lists them but
  pi answers "Unknown provider").
- **Declare the provider and models in `~/.pi/agent/models.json`, and make `contextWindow` larger than
  prompt + max output + 4096**: `clampMaxTokensToContext()` (`packages/ai/src/api/simple-options.ts`)
  computes `contextWindow - estimated prompt - 4096` and floors at 1, so a small declared window makes
  pi send `max_completion_tokens: 1` and the model stops after one token with `finish_reason=length`.
  Values measured here: 8192 declared, 512 max output, router `ctx-size` kept at 8192 (q8_0 KV is what
  makes 8K fit in 921 MiB).
- **Two more measured pitfalls**: the server URL stored in `~/.pi/agent/auth.json` **wins over** the
  `LLAMA_BASE_URL` environment variable; and pi consumes stdin when it is not a TTY, so remote runs need
  `pi ... < /dev/null`.
- **Measurements** (Pi 2B, `-t 4`, 8K ctx, q8_0 KV): 270M Q4 - prompt 10.95 tok/s, generation 2.76
  tok/s, 46 s per turn; 0.5B Q4 - 77 s first turn (`stopReason: stop`, `input 55 / output 19 / total
  74`), 16 s warm. llama-server child RSS 530 MiB with 636 MiB free on the board.
- **1.5.2 board-local turns (2026-11-16)**: installed in a temporary prefix and HOME; the existing
  global 1.5.0 install was left untouched. Using the board's loopback llama.cpp router, Qwen2.5-0.5B
  Q4, 8K context and `maxTokens: 64` in an isolated `models.json`, with `--no-tools --no-session`,
  the cold request completed in 52 s with `OK.` and the warm request in 10 s with `no reply.`; both
  returned `rc=0` and `stopReason: stop`. About 675 MiB RAM was available afterward. The test used a
  static OpenAI-compatible local endpoint configuration, not llama.cpp dynamic model discovery; it
  verifies the request/response path, not tool use or response quality. Temporary files and the server
  were removed after the run.
- **1.5.0 board-local turn (2026-11-04)**: with `-nt`, a short system prompt and `maxTokens: 64`, a cold
  turn took 95.5 s (model call 84.8 s) and a warm turn 8.36 s (model call 1.83 s), output `OK`,
  `stopReason: stop`. With the **default tool set** (1,326-token prompt, 512-token output cap) the turn
  did not finish within 330 s; the 1.4.0 cold turn measured 638 s, so this is prefill-bound, not a 1.5.0
  regression. On a Pi 2B use `-nt` / a tool allowlist and a small `maxTokens`.
- Note: the **pipeline** is verified; this says nothing about a small model's factual accuracy (the
  0.5B answers were wrong, and that is not being glossed over).

## 中文摘要（Chinese summary）

**結論：官方 npm 套件 v1.12.0 已在實體 Pi2B 上完成就地升級，安裝器驗收 11/11 通過，另完成本機模型請求測試。** 模型測試未測工具呼叫或原始碼建置；v1.8.0、v1.5.2 與 v1.5.0 的記錄保留為歷史。armv7 上 TUI 原生 X11／剪貼簿 helper 仍由載入器略過並回退至命令列工具。本分支只加了兩處「使能」修改，讓 armv7 從原始碼建置不會整包失敗。完整中文說明見 [`armv7-pi2b.md`](armv7-pi2b.md)。
