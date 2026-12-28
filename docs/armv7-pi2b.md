# 在 Raspberry Pi 2 Model B（ARMv7）上跑 pi

> 語言／Language：[**繁體中文**](armv7-pi2b.md) ｜ [English](armv7-pi2b.en.md) ｜ [简体中文](armv7-pi2b.zh-CN.md) ｜ [日本語](armv7-pi2b.ja.md) ｜ [한국어](armv7-pi2b.ko.md) ｜ [Español](armv7-pi2b.es.md)

**結論：可以跑；已於實體 Pi2B 驗證官方 npm 套件 v1.12.0。** 執行已發布套件不需要改動 agent 程式碼；
本分支另外補了兩個讓「從原始碼建置」與「未來的 armv7 原生 helper」不會卡住的小修改（見下方「本分支的修改」）。

- 目標板：Raspberry Pi 2 Model B（armv7l, 4×900 MHz, 921 MiB RAM），Raspbian GNU/Linux 13 (trixie)
- 最新實機測試：**2026-12-28，`@earendil-works/pi-coding-agent@1.12.0`**，安裝器驗收 11/11 通過（這次是**就地升級**板上的全域安裝 1.10.0 → 1.12.0）；另有 8K context 的本機模型請求測試（冷 189 s／暖 17 s）。
- 同步狀態：fork `main` 已包含 upstream 正式版 **v1.12.0**；尚未發布的 upstream `main` 其他提交未納入。
- v1.12.0 測試記錄：[`armv7-pi2b-verification-v1.12.0.md`](armv7-pi2b-verification-v1.12.0.md)；舊記錄 [`armv7-pi2b-verification-v1.5.2.md`](armv7-pi2b-verification-v1.5.2.md) 與 [`armv7-pi2b-verification.md`](armv7-pi2b-verification.md)（v1.5.0）分別是 1.5.2 與 1.5.0 的 11/11 驗收。
- v1.12.0 本輪驗證 CLI 啟動與本機模型請求；**模型測試未測工具呼叫或原始碼建置**。
- 其他語言版本見本頁最上方語言列

---

## 1. 三個決定性事實

| 事實 | 證據 |
| --- | --- |
| **Node 22 有官方 armv7l 建置，Node 23+ 沒有** | `nodejs.org/dist/index.json`：v22 全 **35/35** 版含 `linux-armv7l`（含 ≥ 22.19 的 11 版，最新 v22.23.2）；最近 12 個版本（v23+）皆無。本 repo 要求 `engines.node >= 22.19.0` → **只能在 v22 線滿足** |
| **官方預編譯二進位不含 armv7** | release 資產只有 `linux-x64`／`linux-arm64`／`darwin-x64|arm64`／`windows-x64|arm64`，`build-binaries.yml` 的平台判斷同樣只列這四個 → 官方 tarball **不可用** |
| **npm 套件路線沒有原生障礙** | `@earendil-works/pi-coding-agent@1.12.0`：無 `os`/`cpu` 限制、已含預打包 CLI（`dist/bundle/*.js`）、依賴為純 JS 或 wasm（`photon-node` 內含 `photon_rs_bg.wasm`）、`canvas` 只在 `devDependencies`、session backend 用 Node 內建 `node:sqlite` |

唯一的功能減損：TUI 的原生 X11／剪貼簿 helper（`linux-platform-x11.node`）只有 x64/arm64 prebuild，
且載入器 `packages/tui/src/native-platform.ts` 會對其他架構直接回 `undefined`。
`packages/tui/native/linux/README.md` 自己寫明「Coding-agent falls back to command-line tools when
native reads are unavailable」——所以 armv7 上這是**設計允許的降級**，不會崩，只是少了剪貼簿／圖片整合。

## 2. v1.5.0 歷史安裝器驗收數據（2026-11-04）

| 檢查 | 實測值 |
| --- | --- |
| 架構 | `armv7l`（Raspbian 13 trixie） |
| 身份 | uid 1000，**全程未用 sudo**（安裝到 `$HOME`） |
| Node | **v22.23.2**（官方 `linux-armv7l` tarball，26,338,176 bytes） |
| `node:sqlite` | **可用** → session backend 不需要原生模組 |
| CLI | **`pi --version` → 1.5.0**；`pi --help` 正常輸出 |
| npm 安裝 | `changed 123 packages in 4m`（npm 10.9.8，1.4.0 → 1.5.0 重裝驗收；初次升級為 `added 2 packages, and changed 121 packages in 3m`） |
| 附帶 prebuild | 只有 `darwin-arm64|x64`、`linux-arm64|x64`、`win32-arm64|x64` —— **沒有 `linux-arm`（armv7）** |
| 啟動耗時 | `pi --version` **5.35 s**（驗收當次）／重測 4.69、4.70、6.06 s（Pi2B 冷啟動） |
| 記憶體 | `node` 基準 RSS **39 MiB**；`pi --version` 子行程峰值 77 MB；整機可用 587 MiB，未 OOM |
| 磁碟 | Node 187 MB ＋ pi 套件 158 MB（`$HOME` 尚有 1.2 GB） |

> 真實模型回合：**已於 2026-10-01 在板子上實機驗證、2026-10-27 以 1.4.0 重驗、2026-11-04 以 1.5.0 再驗通過**（板子自己跑 `llama-server`，不需要 PC、
> 也不需要外部 API），做法與實測值見第 7 節。pi 的內建本機路徑仍是 llama.cpp router
> （由 `LLAMA_BASE_URL` 指向，不吃 LM Studio 的 OpenAI 相容 API）。

## 3. 安裝與使用（適用方式）

在 Pi2B 上（**不需要 sudo**，全部裝到 `$HOME`）：

```sh
# 1) Node 22 armv7l（官方 tarball；不要用 NodeSource 或 v23+）
curl -fsSLO https://nodejs.org/dist/v22.23.2/node-v22.23.2-linux-armv7l.tar.xz
mkdir -p ~/opt && tar -xJf node-v22.23.2-linux-armv7l.tar.xz -C ~/opt
ln -sfn ~/opt/node-v22.23.2-linux-armv7l ~/opt/node22

# 2) CLI
export PATH="$HOME/opt/node22/bin:$HOME/.local/bin:$PATH"
node -v                      # v22.23.2
npm install -g --prefix ~/.local @earendil-works/pi-coding-agent
pi --version                 # 1.12.0

# 3) 持久化（加進 ~/.bashrc）
echo 'export PATH="$HOME/opt/node22/bin:$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

要從**原始碼**建置（本 repo 自己）：

```sh
git clone https://github.com/matttest0080-prog/pi.git && cd pi
npm ci && npm run build      # 這一步在 armv7 上需要本分支的 build.sh 修改（見下）
```

本分支附了三個在實機上測過的腳本（`scripts/pi2-armv7/`）：

```sh
scripts/pi2-armv7/install-pi-on-pi2.sh          # 在 Pi2 上跑：關卡 → 安裝 → 驗收 → 量測
scripts/pi2-armv7/install-pi-on-pi2.sh --dry-run    # 只印步驟，不改任何東西
scripts/pi2-armv7/install-pi-on-pi2.sh --check-only # 只檢查現況，不安裝
scripts/pi2-armv7/pi2-pi-agent.sh probe|install|verify|all   # 從 PC 遙控（SSH）
scripts/pi2-armv7/selftest.sh                   # 工具本身的自我測試（含負向路徑）
```

它們刻意 **fail-closed**：架構不是 `armv7l`、以 root 執行、Node 不是 v22、出現 armv7 專屬 prebuild、
日誌裡有任何非 v22 的 Node 痕跡、或任何一步失敗——都會明確拒絕並以非 0 結束。

## 4. 本分支的修改

**跑 CLI 不需要任何程式碼修改**（實測即證明）。以下兩處是為了讓「在 armv7 上從原始碼建置」與
「未來真的要有 armv7 原生 helper」不被擋住，屬於**可選的使能修改**，都已附原因註解：

| 檔案 | 修改 | 為什麼 |
| --- | --- | --- |
| `packages/tui/native/linux/build.sh` | 對 `armv7l`／`armv6l` 印出明確訊息後 **exit 0**（不編譯） | 原本 `case` 只認 `x86_64`／`aarch64`，其他架構直接 `exit 1` → 在 Pi2 上 `npm run build` 會失敗。armv7 沒有 prebuild、載入器也不會載入它，所以「明確跳過」比「整包建置失敗」正確 |
| `packages/tui/src/native-platform.ts` | 載入器的架構檢查多接受 `arm` | 讓**自行建好** armv7 helper 的人真的用得到它；沒有 helper 時行為與現在完全相同（`try/catch` 後回 `undefined`）。注意：npm 套件附的是預打包 JS，這個改動只有在**重新建置**後才生效 |

兩者都不影響 x64／arm64 行為。

## 5. 回復原狀

```sh
# 只移除 pi 的部分（~/.local 可能與其他工具共用，例如同一台板子上的 hermes）
rm -rf ~/.local/lib/node_modules/@earendil-works ~/.local/bin/pi
rm -rf ~/opt/node22 ~/opt/node-v22.23.2-linux-armv7l
```

## 6. 重現這份驗收

```sh
scripts/pi2-armv7/selftest.sh                                   # 工具自我測試（PC 上，不動板子）
scripts/pi2-armv7/pi2-pi-agent.sh all                            # 探測 → 安裝 → 驗收
scripts/pi2-armv7/pi2-pi-agent.sh verify docs/armv7-pi2b-verification.md
```

---

## 7. 板子自足的真實模型回合（已實機驗證，2026-10-01）

pi 0.99.2 在 Pi 2B 上以**板子自己執行的模型與伺服器**完成了真實回合，不需要 PC、也不需要外部 API：

- **交叉編譯 `llama-server`**（板子沒有 cmake、PC 沒有交叉工具鏈時）：把 Ubuntu 的 armhf-cross
  `.deb` 用 `apt-get download` ＋ `dpkg -x` 解到 `$HOME`（免 sudo）；`as` 需要
  `LD_LIBRARY_PATH=<prefix>/usr/lib/x86_64-linux-gnu`（`libbfd-2.38-armhf.so` 解在那裡），連結要加
  `--sysroot=<prefix>` 與 `-static-libstdc++ -static-libgcc`。實測產物 13.5 MB，板上
  `llama-server --version` = `0.3.0-dev (build 10734, commit 121201a7b)`。
- **用 router 模式啟動**：`llama-server --models-preset <ini> --host 127.0.0.1 --port 8080`。
  必須走 `--models-preset`（模型 `source=preset`）；`--models-dir` 會回 `source=models_dir`，
  pi 的 `modelIsSelectable()` 直接把它濾掉（症狀：`/models` 看得到模型，pi 卻說 Unknown provider）。
- **`~/.pi/agent/models.json` 宣告 provider `llama.cpp` 與模型，且 `contextWindow` 必須大於
  「提示 + 輸出上限 + 4096」**：`clampMaxTokensToContext()`（`packages/ai/src/api/simple-options.ts`）
  會算 `contextWindow − 提示估算 − 4096` 並夾到下限 1；宣告太小會讓 pi 送出
  `max_completion_tokens: 1`，模型只生一個 token 就 `finish_reason=length`。本輪實測值：宣告
  8192、輸出上限 512、router `ctx-size` 同步 8192（KV 用 q8_0 才塞得下）。
- **另外兩個實測坑**：`~/.pi/agent/auth.json` 內的憑證 URL **優先於** `LLAMA_BASE_URL` 環境變數；
  pi 在 stdin 不是 TTY 時會吃掉 stdin，遠端執行一定要寫 `pi ... < /dev/null`。
- **實測值**（Pi 2B、`-t 4`、8K ctx、q8_0 KV）：270M Q4 提示 10.95 tok/s、生成 2.76 tok/s、單回合
  46 s；0.5B Q4 首回合 77 s（`stopReason: stop`、`input 55 / output 19 / total 74`）、暖機後 16 s。
  llama-server 子程序 RSS 530 MiB，板子可用 636 MiB。
- **1.5.2 板上模型回合（2026-11-16）**：在隔離 prefix/HOME 中安裝；未改動原有全域 1.5.0。
  使用板上 loopback llama.cpp router、Qwen2.5-0.5B Q4、8K context、`maxTokens: 64` 與隔離的
  `models.json`，並以 `--no-tools --no-session` 執行：冷回合 52 秒，輸出 `OK.`；暖回合 10 秒，輸出
  `no reply.`；兩次皆 `rc=0`、`stopReason: stop`。回合後可用 RAM 約 675 MiB。這次用靜態
  OpenAI-compatible 本機端點設定，並非 llama.cpp 動態模型探索；只驗證請求／回應鏈路，不代表工具呼叫或回答品質。
  臨時檔案及 server 均已清除。
- **1.5.0 板子自足回合（2026-11-04）**：`-nt`＋短 system prompt＋`maxTokens: 64` 時，冷回合
  95.5 s（模型呼叫 84.8 s）、暖回合 8.36 s（模型呼叫 1.83 s），輸出 `OK`、`stopReason: stop`。
  同一塊板子用**預設工具集**（提示 1,326 token、輸出上限 512）時，330 s 內未完成（1.4.0 的冷回合
  量到 638 s，屬 prefill 受限而非 1.5.0 退化）；在 Pi 2B 上請用 `-nt`／工具白名單與小 `maxTokens`。
- 注意：**鏈路**已驗證，不代表小模型答得對（0.5B 的事實正確率很差，這點不誇大）。

## English summary

**Yes — the published v1.12.0 CLI runs on a Raspberry Pi 2 Model B (ARMv7), verified on real hardware.**
The in-place v1.12.0 installer acceptance passed 11/11 checks; it measured 4.87 s startup, 39 MiB Node
baseline RSS, and a 171 MB pi package. A separate local-model test completed two requests in 189 s cold /
17 s warm with tools disabled. Tool use and source builds were not tested; see
[`armv7-pi2b-verification-v1.12.0.md`](armv7-pi2b-verification-v1.12.0.md). Historical v1.8.0, v1.5.2
and v1.5.0 records remain in `docs/`.

This branch adds two optional enabling changes — `native/linux/build.sh` no longer fails the whole build on
ARMv7 (it skips with a notice instead of `exit 1`), and the native loader also accepts `arm` so a locally
built helper would be used — plus the tested install/verify scripts in `scripts/pi2-armv7/` and the raw
v1.5.0 acceptance log in `docs/armv7-pi2b-verification.md`.
