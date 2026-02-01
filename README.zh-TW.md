# 🦞 OpenClaw — 個人 AI 助理

<p align="center">
    <picture>
        <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/openclaw-logo-text-dark.png">
        <img src="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/openclaw-logo-text.png" alt="OpenClaw" width="500">
    </picture>
</p>

<p align="center">
  <strong>EXFOLIATE! EXFOLIATE!</strong>
</p>

<p align="center">
  <a href="https://github.com/openclaw/openclaw/actions/workflows/ci.yml?branch=main"><img src="https://img.shields.io/github/actions/workflow/status/openclaw/openclaw/ci.yml?branch=main&style=for-the-badge" alt="CI 狀態"></a>
  <a href="https://github.com/openclaw/openclaw/releases"><img src="https://img.shields.io/github/v/release/openclaw/openclaw?include_prereleases&style=for-the-badge" alt="GitHub 發布版本"></a>
  <a href="https://discord.gg/clawd"><img src="https://img.shields.io/discord/1456350064065904867?label=Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge" alt="Discord"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge" alt="MIT 授權"></a>
</p>

**OpenClaw** 是一個可以在您自己的設備上運行的 _個人 AI 助理_。
它會在您已經使用的頻道上回覆您（WhatsApp、Telegram、Slack、Discord、Google Chat、Signal、iMessage、Microsoft Teams、WebChat），以及擴充頻道如 BlueBubbles、Matrix、Zalo 和 Zalo Personal。它可以在 macOS/iOS/Android 上進行語音對話，並且可以渲染您控制的即時 Canvas。Gateway 只是控制平面 — 產品本身就是助理。

如果您想要一個本地優先、快速且永遠在線的個人單用戶助理，這就是您要的。

[網站](https://openclaw.ai) · [文件](https://docs.openclaw.ai) · [DeepWiki](https://deepwiki.com/openclaw/openclaw) · [快速開始](https://docs.openclaw.ai/start/getting-started) · [更新指南](https://docs.openclaw.ai/install/updating) · [展示](https://docs.openclaw.ai/start/showcase) · [常見問題](https://docs.openclaw.ai/start/faq) · [設定精靈](https://docs.openclaw.ai/start/wizard) · [Nix](https://github.com/openclaw/nix-clawdbot) · [Docker](https://docs.openclaw.ai/install/docker) · [Discord](https://discord.gg/clawd)

推薦設置：執行新手引導精靈（`openclaw onboard`）。它會引導您設置 Gateway、工作區、頻道和技能。CLI 精靈是推薦的路徑，適用於 **macOS、Linux 和 Windows（透過 WSL2；強烈推薦）**。
支援 npm、pnpm 或 bun。
新安裝？從這裡開始：[快速開始](https://docs.openclaw.ai/start/getting-started)

**訂閱服務（OAuth）：**

- **[Anthropic](https://www.anthropic.com/)** (Claude Pro/Max)
- **[OpenAI](https://openai.com/)** (ChatGPT/Codex)

模型說明：雖然支援任何模型，但我強烈推薦 **Anthropic Pro/Max (100/200) + Opus 4.5**，以獲得長上下文處理能力和更好的提示注入抵抗能力。請參閱 [新手引導](https://docs.openclaw.ai/start/onboarding)。

## 模型（選擇 + 驗證）

- 模型設定 + CLI：[模型](https://docs.openclaw.ai/concepts/models)
- 驗證設定檔輪換（OAuth vs API 金鑰）+ 備援：[模型容錯](https://docs.openclaw.ai/concepts/model-failover)

## 安裝（推薦）

執行環境：**Node ≥22**。

```bash
npm install -g openclaw@latest
# 或者：pnpm add -g openclaw@latest

openclaw onboard --install-daemon
```

精靈會安裝 Gateway 守護程序（launchd/systemd 使用者服務），讓它持續運行。

## 快速開始（TL;DR）

執行環境：**Node ≥22**。

完整新手指南（驗證、配對、頻道）：[快速開始](https://docs.openclaw.ai/start/getting-started)

```bash
openclaw onboard --install-daemon

openclaw gateway --port 18789 --verbose

# 發送訊息
openclaw message send --to +1234567890 --message "來自 OpenClaw 的問候"

# 與助理對話（可選擇將回覆傳送回任何已連接的頻道：WhatsApp/Telegram/Slack/Discord/Google Chat/Signal/iMessage/BlueBubbles/Microsoft Teams/Matrix/Zalo/Zalo Personal/WebChat）
openclaw agent --message "任務清單" --thinking high
```

升級中？[更新指南](https://docs.openclaw.ai/install/updating)（並執行 `openclaw doctor`）。

## 開發頻道

- **stable**：標記發布版本（`vYYYY.M.D` 或 `vYYYY.M.D-<patch>`），npm dist-tag `latest`。
- **beta**：預發布標籤（`vYYYY.M.D-beta.N`），npm dist-tag `beta`（可能缺少 macOS 應用程式）。
- **dev**：`main` 分支的移動頭部，npm dist-tag `dev`（發布時）。

切換頻道（git + npm）：`openclaw update --channel stable|beta|dev`。
詳情：[開發頻道](https://docs.openclaw.ai/install/development-channels)。

## 從原始碼建置（開發）

建議使用 `pnpm` 從原始碼建置。Bun 是可選的，用於直接執行 TypeScript。

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw

pnpm install
pnpm ui:build # 首次執行時自動安裝 UI 依賴
pnpm build

pnpm openclaw onboard --install-daemon

# 開發循環（TypeScript 變更時自動重載）
pnpm gateway:watch
```

注意：`pnpm openclaw ...` 直接執行 TypeScript（透過 `tsx`）。`pnpm build` 產生 `dist/` 目錄，用於透過 Node 或打包的 `openclaw` 二進位檔執行。

## 安全性預設值（私訊存取）

OpenClaw 連接到真實的訊息平台。將入站私訊視為 **不受信任的輸入**。

完整安全性指南：[安全性](https://docs.openclaw.ai/gateway/security)

Telegram/WhatsApp/Signal/iMessage/Microsoft Teams/Discord/Google Chat/Slack 的預設行為：

- **私訊配對**（`dmPolicy="pairing"` / `channels.discord.dm.policy="pairing"` / `channels.slack.dm.policy="pairing"`）：未知發送者會收到一個短配對碼，機器人不會處理他們的訊息。
- 使用以下命令批准：`openclaw pairing approve <channel> <code>`（然後發送者會被添加到本地允許清單儲存）。
- 公開入站私訊需要明確選擇加入：設定 `dmPolicy="open"` 並在頻道允許清單中包含 `"*"`（`allowFrom` / `channels.discord.dm.allowFrom` / `channels.slack.dm.allowFrom`）。

執行 `openclaw doctor` 來顯示有風險/配置錯誤的私訊策略。

## 亮點功能

- **[本地優先 Gateway](https://docs.openclaw.ai/gateway)** — 用於會話、頻道、工具和事件的單一控制平面。
- **[多頻道收件匣](https://docs.openclaw.ai/channels)** — WhatsApp、Telegram、Slack、Discord、Google Chat、Signal、iMessage、BlueBubbles、Microsoft Teams、Matrix、Zalo、Zalo Personal、WebChat、macOS、iOS/Android。
- **[多代理路由](https://docs.openclaw.ai/gateway/configuration)** — 將入站頻道/帳戶/對等點路由到隔離的代理（工作區 + 每代理會話）。
- **[語音喚醒](https://docs.openclaw.ai/nodes/voicewake) + [對話模式](https://docs.openclaw.ai/nodes/talk)** — macOS/iOS/Android 上使用 ElevenLabs 的永遠在線語音。
- **[即時 Canvas](https://docs.openclaw.ai/platforms/mac/canvas)** — 帶有 [A2UI](https://docs.openclaw.ai/platforms/mac/canvas#canvas-a2ui) 的代理驅動視覺工作區。
- **[一流的工具支援](https://docs.openclaw.ai/tools)** — 瀏覽器、canvas、節點、cron、會話和 Discord/Slack 操作。
- **[配套應用程式](https://docs.openclaw.ai/platforms/macos)** — macOS 選單列應用程式 + iOS/Android [節點](https://docs.openclaw.ai/nodes)。
- **[新手引導](https://docs.openclaw.ai/start/wizard) + [技能](https://docs.openclaw.ai/tools/skills)** — 精靈驅動的設置，帶有內建/託管/工作區技能。

## Star 歷史

[![Star History Chart](https://api.star-history.com/svg?repos=openclaw/openclaw&type=date&legend=top-left)](https://www.star-history.com/#openclaw/openclaw&type=date&legend=top-left)

## 目前已建置的功能

### 核心平台

- [Gateway WebSocket 控制平面](https://docs.openclaw.ai/gateway)，包含會話、在線狀態、設定、cron、webhooks、[控制 UI](https://docs.openclaw.ai/web) 和 [Canvas 主機](https://docs.openclaw.ai/platforms/mac/canvas#canvas-a2ui)。
- [CLI 介面](https://docs.openclaw.ai/tools/agent-send)：gateway、agent、send、[精靈](https://docs.openclaw.ai/start/wizard) 和 [doctor](https://docs.openclaw.ai/gateway/doctor)。
- [Pi 代理執行時](https://docs.openclaw.ai/concepts/agent) 在 RPC 模式下運行，支援工具串流和區塊串流。
- [會話模型](https://docs.openclaw.ai/concepts/session)：用於直接聊天的 `main`、群組隔離、啟動模式、佇列模式、回覆返回。群組規則：[群組](https://docs.openclaw.ai/concepts/groups)。
- [媒體管道](https://docs.openclaw.ai/nodes/images)：圖片/音訊/影片、轉錄鉤子、大小上限、暫存檔案生命週期。音訊詳情：[音訊](https://docs.openclaw.ai/nodes/audio)。

### 頻道

- [頻道](https://docs.openclaw.ai/channels)：[WhatsApp](https://docs.openclaw.ai/channels/whatsapp)（Baileys）、[Telegram](https://docs.openclaw.ai/channels/telegram)（grammY）、[Slack](https://docs.openclaw.ai/channels/slack)（Bolt）、[Discord](https://docs.openclaw.ai/channels/discord)（discord.js）、[Google Chat](https://docs.openclaw.ai/channels/googlechat)（Chat API）、[Signal](https://docs.openclaw.ai/channels/signal)（signal-cli）、[iMessage](https://docs.openclaw.ai/channels/imessage)（imsg）、[BlueBubbles](https://docs.openclaw.ai/channels/bluebubbles)（擴充）、[Microsoft Teams](https://docs.openclaw.ai/channels/msteams)（擴充）、[Matrix](https://docs.openclaw.ai/channels/matrix)（擴充）、[Zalo](https://docs.openclaw.ai/channels/zalo)（擴充）、[Zalo Personal](https://docs.openclaw.ai/channels/zalouser)（擴充）、[WebChat](https://docs.openclaw.ai/web/webchat)。
- [群組路由](https://docs.openclaw.ai/concepts/group-messages)：提及閘控、回覆標籤、每頻道分塊和路由。頻道規則：[頻道](https://docs.openclaw.ai/channels)。

### 應用程式 + 節點

- [macOS 應用程式](https://docs.openclaw.ai/platforms/macos)：選單列控制平面、[語音喚醒](https://docs.openclaw.ai/nodes/voicewake)/PTT、[對話模式](https://docs.openclaw.ai/nodes/talk) 覆蓋層、[WebChat](https://docs.openclaw.ai/web/webchat)、除錯工具、[遠端 gateway](https://docs.openclaw.ai/gateway/remote) 控制。
- [iOS 節點](https://docs.openclaw.ai/platforms/ios)：[Canvas](https://docs.openclaw.ai/platforms/mac/canvas)、[語音喚醒](https://docs.openclaw.ai/nodes/voicewake)、[對話模式](https://docs.openclaw.ai/nodes/talk)、相機、螢幕錄製、Bonjour 配對。
- [Android 節點](https://docs.openclaw.ai/platforms/android)：[Canvas](https://docs.openclaw.ai/platforms/mac/canvas)、[對話模式](https://docs.openclaw.ai/nodes/talk)、相機、螢幕錄製、可選 SMS。
- [macOS 節點模式](https://docs.openclaw.ai/nodes)：system.run/notify + canvas/相機暴露。

### 工具 + 自動化

- [瀏覽器控制](https://docs.openclaw.ai/tools/browser)：專用的 openclaw Chrome/Chromium、快照、操作、上傳、設定檔。
- [Canvas](https://docs.openclaw.ai/platforms/mac/canvas)：[A2UI](https://docs.openclaw.ai/platforms/mac/canvas#canvas-a2ui) push/reset、eval、snapshot。
- [節點](https://docs.openclaw.ai/nodes)：相機快照/剪輯、螢幕錄製、[location.get](https://docs.openclaw.ai/nodes/location-command)、通知。
- [Cron + 喚醒](https://docs.openclaw.ai/automation/cron-jobs)；[webhooks](https://docs.openclaw.ai/automation/webhook)；[Gmail Pub/Sub](https://docs.openclaw.ai/automation/gmail-pubsub)。
- [技能平台](https://docs.openclaw.ai/tools/skills)：內建、託管和工作區技能，帶有安裝閘控 + UI。

### 執行時 + 安全性

- [頻道路由](https://docs.openclaw.ai/concepts/channel-routing)、[重試策略](https://docs.openclaw.ai/concepts/retry) 和 [串流/分塊](https://docs.openclaw.ai/concepts/streaming)。
- [在線狀態](https://docs.openclaw.ai/concepts/presence)、[輸入指示器](https://docs.openclaw.ai/concepts/typing-indicators) 和 [使用量追蹤](https://docs.openclaw.ai/concepts/usage-tracking)。
- [模型](https://docs.openclaw.ai/concepts/models)、[模型容錯](https://docs.openclaw.ai/concepts/model-failover) 和 [會話修剪](https://docs.openclaw.ai/concepts/session-pruning)。
- [安全性](https://docs.openclaw.ai/gateway/security) 和 [疑難排解](https://docs.openclaw.ai/channels/troubleshooting)。

### 運維 + 打包

- [控制 UI](https://docs.openclaw.ai/web) + [WebChat](https://docs.openclaw.ai/web/webchat) 直接從 Gateway 提供服務。
- [Tailscale Serve/Funnel](https://docs.openclaw.ai/gateway/tailscale) 或 [SSH 隧道](https://docs.openclaw.ai/gateway/remote)，帶有令牌/密碼驗證。
- [Nix 模式](https://docs.openclaw.ai/install/nix) 用於聲明式設定；[Docker](https://docs.openclaw.ai/install/docker) 基礎安裝。
- [Doctor](https://docs.openclaw.ai/gateway/doctor) 遷移、[日誌記錄](https://docs.openclaw.ai/logging)。

## 運作方式（簡述）

```
WhatsApp / Telegram / Slack / Discord / Google Chat / Signal / iMessage / BlueBubbles / Microsoft Teams / Matrix / Zalo / Zalo Personal / WebChat
               │
               ▼
┌───────────────────────────────┐
│            Gateway            │
│         （控制平面）          │
│     ws://127.0.0.1:18789      │
└──────────────┬────────────────┘
               │
               ├─ Pi 代理（RPC）
               ├─ CLI（openclaw …）
               ├─ WebChat UI
               ├─ macOS 應用程式
               └─ iOS / Android 節點
```

## 關鍵子系統

- **[Gateway WebSocket 網路](https://docs.openclaw.ai/concepts/architecture)** — 用於客戶端、工具和事件的單一 WebSocket 控制平面（加上運維：[Gateway 運維手冊](https://docs.openclaw.ai/gateway)）。
- **[Tailscale 暴露](https://docs.openclaw.ai/gateway/tailscale)** — 用於 Gateway 儀表板 + WebSocket 的 Serve/Funnel（遠端存取：[遠端](https://docs.openclaw.ai/gateway/remote)）。
- **[瀏覽器控制](https://docs.openclaw.ai/tools/browser)** — openclaw 管理的 Chrome/Chromium，帶有 CDP 控制。
- **[Canvas + A2UI](https://docs.openclaw.ai/platforms/mac/canvas)** — 代理驅動的視覺工作區（A2UI 主機：[Canvas/A2UI](https://docs.openclaw.ai/platforms/mac/canvas#canvas-a2ui)）。
- **[語音喚醒](https://docs.openclaw.ai/nodes/voicewake) + [對話模式](https://docs.openclaw.ai/nodes/talk)** — 永遠在線的語音和持續對話。
- **[節點](https://docs.openclaw.ai/nodes)** — Canvas、相機快照/剪輯、螢幕錄製、`location.get`、通知，加上 macOS 專屬的 `system.run`/`system.notify`。

## Tailscale 存取（Gateway 儀表板）

OpenClaw 可以自動設定 Tailscale **Serve**（僅限 tailnet）或 **Funnel**（公開），同時 Gateway 保持綁定到 loopback。設定 `gateway.tailscale.mode`：

- `off`：無 Tailscale 自動化（預設）。
- `serve`：透過 `tailscale serve` 的僅限 tailnet HTTPS（預設使用 Tailscale 身份標頭）。
- `funnel`：透過 `tailscale funnel` 的公開 HTTPS（需要共享密碼驗證）。

注意事項：

- 啟用 Serve/Funnel 時，`gateway.bind` 必須保持 `loopback`（OpenClaw 強制執行此規則）。
- 可以透過設定 `gateway.auth.mode: "password"` 或 `gateway.auth.allowTailscale: false` 強制 Serve 要求密碼。
- 除非設定 `gateway.auth.mode: "password"`，否則 Funnel 拒絕啟動。
- 可選：`gateway.tailscale.resetOnExit` 以在關閉時撤銷 Serve/Funnel。

詳情：[Tailscale 指南](https://docs.openclaw.ai/gateway/tailscale) · [網頁介面](https://docs.openclaw.ai/web)

## 遠端 Gateway（Linux 很棒）

在小型 Linux 實例上執行 Gateway 完全沒問題。客戶端（macOS 應用程式、CLI、WebChat）可以透過 **Tailscale Serve/Funnel** 或 **SSH 隧道** 連接，您仍然可以配對設備節點（macOS/iOS/Android）以在需要時執行設備本地操作。

- **Gateway 主機** 預設執行 exec 工具和頻道連接。
- **設備節點** 透過 `node.invoke` 執行設備本地操作（`system.run`、相機、螢幕錄製、通知）。
  簡言之：exec 在 Gateway 所在位置執行；設備操作在設備所在位置執行。

詳情：[遠端存取](https://docs.openclaw.ai/gateway/remote) · [節點](https://docs.openclaw.ai/nodes) · [安全性](https://docs.openclaw.ai/gateway/security)

## 透過 Gateway 協定的 macOS 權限

macOS 應用程式可以在 **節點模式** 下執行，並透過 Gateway WebSocket 廣播其功能 + 權限映射（`node.list` / `node.describe`）。然後客戶端可以透過 `node.invoke` 執行本地操作：

- `system.run` 執行本地命令並返回 stdout/stderr/exit code；設定 `needsScreenRecording: true` 以要求螢幕錄製權限（否則您會得到 `PERMISSION_MISSING`）。
- `system.notify` 發布使用者通知，如果通知被拒絕則失敗。
- `canvas.*`、`camera.*`、`screen.record` 和 `location.get` 也透過 `node.invoke` 路由，並遵循 TCC 權限狀態。

提升的 bash（主機權限）與 macOS TCC 分開：

- 使用 `/elevated on|off` 切換每會話提升存取權限（當啟用 + 允許清單時）。
- Gateway 透過 `sessions.patch`（WebSocket 方法）持久化每會話切換，以及 `thinkingLevel`、`verboseLevel`、`model`、`sendPolicy` 和 `groupActivation`。

詳情：[節點](https://docs.openclaw.ai/nodes) · [macOS 應用程式](https://docs.openclaw.ai/platforms/macos) · [Gateway 協定](https://docs.openclaw.ai/concepts/architecture)

## 代理到代理（sessions\_\* 工具）

- 使用這些工具在會話之間協調工作，無需在聊天介面之間切換。
- `sessions_list` — 發現活動會話（代理）及其元數據。
- `sessions_history` — 獲取會話的轉錄日誌。
- `sessions_send` — 向另一個會話發送訊息；可選的回覆返回乒乓 + 宣告步驟（`REPLY_SKIP`、`ANNOUNCE_SKIP`）。

詳情：[會話工具](https://docs.openclaw.ai/concepts/session-tool)

## 技能註冊表（ClawHub）

ClawHub 是一個最小的技能註冊表。啟用 ClawHub 後，代理可以自動搜索技能並根據需要引入新技能。

[ClawHub](https://clawhub.com)

## 聊天指令

在 WhatsApp/Telegram/Slack/Google Chat/Microsoft Teams/WebChat 中發送這些指令（群組指令僅限擁有者）：

- `/status` — 簡潔的會話狀態（模型 + 令牌，可用時顯示成本）
- `/new` 或 `/reset` — 重置會話
- `/compact` — 壓縮會話上下文（摘要）
- `/think <level>` — off|minimal|low|medium|high|xhigh（僅 GPT-5.2 + Codex 模型）
- `/verbose on|off`
- `/usage off|tokens|full` — 每回應使用量頁腳
- `/restart` — 重啟 gateway（群組中僅限擁有者）
- `/activation mention|always` — 群組啟動切換（僅限群組）

## 應用程式（可選）

僅 Gateway 就能提供很好的體驗。所有應用程式都是可選的，並增加額外功能。

如果您計劃建置/執行配套應用程式，請遵循以下平台運維手冊。

### macOS（OpenClaw.app）（可選）

- Gateway 和健康狀態的選單列控制。
- 語音喚醒 + 按住說話覆蓋層。
- WebChat + 除錯工具。
- 透過 SSH 的遠端 gateway 控制。

注意：需要已簽名的建置，macOS 權限才能在重新建置後保持有效（請參閱 `docs/mac/permissions.md`）。

### iOS 節點（可選）

- 透過 Bridge 配對為節點。
- 語音觸發轉發 + Canvas 介面。
- 透過 `openclaw nodes …` 控制。

運維手冊：[iOS 連接](https://docs.openclaw.ai/platforms/ios)。

### Android 節點（可選）

- 透過與 iOS 相同的 Bridge + 配對流程進行配對。
- 暴露 Canvas、相機和螢幕截取指令。
- 運維手冊：[Android 連接](https://docs.openclaw.ai/platforms/android)。

## 代理工作區 + 技能

- 工作區根目錄：`~/.openclaw/workspace`（可透過 `agents.defaults.workspace` 設定）。
- 注入的提示檔案：`AGENTS.md`、`SOUL.md`、`TOOLS.md`。
- 技能：`~/.openclaw/workspace/skills/<skill>/SKILL.md`。

## 設定

最小 `~/.openclaw/openclaw.json`（模型 + 預設值）：

```json5
{
  agent: {
    model: "anthropic/claude-opus-4-5",
  },
}
```

[完整設定參考（所有鍵 + 範例）。](https://docs.openclaw.ai/gateway/configuration)

## 安全模型（重要）

- **預設：** 工具為 **main** 會話在主機上執行，因此當只有您使用時，代理具有完全存取權限。
- **群組/頻道安全：** 設定 `agents.defaults.sandbox.mode: "non-main"` 以在每會話 Docker 沙盒中執行 **非 main 會話**（群組/頻道）；bash 在 Docker 中為這些會話執行。
- **沙盒預設值：** 允許清單 `bash`、`process`、`read`、`write`、`edit`、`sessions_list`、`sessions_history`、`sessions_send`、`sessions_spawn`；拒絕清單 `browser`、`canvas`、`nodes`、`cron`、`discord`、`gateway`。

詳情：[安全性指南](https://docs.openclaw.ai/gateway/security) · [Docker + 沙盒](https://docs.openclaw.ai/install/docker) · [沙盒設定](https://docs.openclaw.ai/gateway/configuration)

### [WhatsApp](https://docs.openclaw.ai/channels/whatsapp)

- 連結設備：`pnpm openclaw channels login`（憑證儲存在 `~/.openclaw/credentials`）。
- 允許清單設定誰可以與助理對話，透過 `channels.whatsapp.allowFrom`。
- 如果設定了 `channels.whatsapp.groups`，它會成為群組允許清單；包含 `"*"` 以允許全部。

### [Telegram](https://docs.openclaw.ai/channels/telegram)

- 設定 `TELEGRAM_BOT_TOKEN` 或 `channels.telegram.botToken`（環境變數優先）。
- 可選：設定 `channels.telegram.groups`（帶 `channels.telegram.groups."*".requireMention`）；設定時，它是群組允許清單（包含 `"*"` 以允許全部）。也可根據需要設定 `channels.telegram.allowFrom` 或 `channels.telegram.webhookUrl`。

```json5
{
  channels: {
    telegram: {
      botToken: "123456:ABCDEF",
    },
  },
}
```

### [Slack](https://docs.openclaw.ai/channels/slack)

- 設定 `SLACK_BOT_TOKEN` + `SLACK_APP_TOKEN`（或 `channels.slack.botToken` + `channels.slack.appToken`）。

### [Discord](https://docs.openclaw.ai/channels/discord)

- 設定 `DISCORD_BOT_TOKEN` 或 `channels.discord.token`（環境變數優先）。
- 可選：設定 `commands.native`、`commands.text` 或 `commands.useAccessGroups`，加上 `channels.discord.dm.allowFrom`、`channels.discord.guilds` 或 `channels.discord.mediaMaxMb`。

```json5
{
  channels: {
    discord: {
      token: "1234abcd",
    },
  },
}
```

### [Signal](https://docs.openclaw.ai/channels/signal)

- 需要 `signal-cli` 和 `channels.signal` 設定區段。

### [iMessage](https://docs.openclaw.ai/channels/imessage)

- 僅限 macOS；訊息必須已登入。
- 如果設定了 `channels.imessage.groups`，它會成為群組允許清單；包含 `"*"` 以允許全部。

### [Microsoft Teams](https://docs.openclaw.ai/channels/msteams)

- 設定 Teams 應用程式 + Bot Framework，然後添加 `msteams` 設定區段。
- 允許清單設定誰可以透過 `msteams.allowFrom` 對話；群組存取透過 `msteams.groupAllowFrom` 或 `msteams.groupPolicy: "open"`。

### [WebChat](https://docs.openclaw.ai/web/webchat)

- 使用 Gateway WebSocket；無需單獨的 WebChat 連接埠/設定。

瀏覽器控制（可選）：

```json5
{
  browser: {
    enabled: true,
    color: "#FF4500",
  },
}
```

## 文件

當您完成新手引導流程並想要更深入的參考時，請使用這些文件。

- [從文件索引開始，了解導航和「什麼在哪裡」。](https://docs.openclaw.ai)
- [閱讀架構概述，了解 gateway + 協定模型。](https://docs.openclaw.ai/concepts/architecture)
- [當您需要每個鍵和範例時，使用完整設定參考。](https://docs.openclaw.ai/gateway/configuration)
- [按照運維手冊執行 Gateway。](https://docs.openclaw.ai/gateway)
- [了解控制 UI/網頁介面如何運作以及如何安全地暴露它們。](https://docs.openclaw.ai/web)
- [了解透過 SSH 隧道或 tailnets 的遠端存取。](https://docs.openclaw.ai/gateway/remote)
- [遵循新手引導精靈流程進行引導設置。](https://docs.openclaw.ai/start/wizard)
- [透過 webhook 介面連接外部觸發器。](https://docs.openclaw.ai/automation/webhook)
- [設置 Gmail Pub/Sub 觸發器。](https://docs.openclaw.ai/automation/gmail-pubsub)
- [了解 macOS 選單列配套詳情。](https://docs.openclaw.ai/platforms/mac/menu-bar)
- [平台指南：Windows (WSL2)](https://docs.openclaw.ai/platforms/windows)、[Linux](https://docs.openclaw.ai/platforms/linux)、[macOS](https://docs.openclaw.ai/platforms/macos)、[iOS](https://docs.openclaw.ai/platforms/ios)、[Android](https://docs.openclaw.ai/platforms/android)
- [使用疑難排解指南除錯常見故障。](https://docs.openclaw.ai/channels/troubleshooting)
- [在暴露任何內容之前查看安全性指南。](https://docs.openclaw.ai/gateway/security)

## 進階文件（發現 + 控制）

- [發現 + 傳輸](https://docs.openclaw.ai/gateway/discovery)
- [Bonjour/mDNS](https://docs.openclaw.ai/gateway/bonjour)
- [Gateway 配對](https://docs.openclaw.ai/gateway/pairing)
- [遠端 gateway README](https://docs.openclaw.ai/gateway/remote-gateway-readme)
- [控制 UI](https://docs.openclaw.ai/web/control-ui)
- [儀表板](https://docs.openclaw.ai/web/dashboard)

## 運維與疑難排解

- [健康檢查](https://docs.openclaw.ai/gateway/health)
- [Gateway 鎖定](https://docs.openclaw.ai/gateway/gateway-lock)
- [背景程序](https://docs.openclaw.ai/gateway/background-process)
- [瀏覽器疑難排解（Linux）](https://docs.openclaw.ai/tools/browser-linux-troubleshooting)
- [日誌記錄](https://docs.openclaw.ai/logging)

## 深入探討

- [代理循環](https://docs.openclaw.ai/concepts/agent-loop)
- [在線狀態](https://docs.openclaw.ai/concepts/presence)
- [TypeBox 結構描述](https://docs.openclaw.ai/concepts/typebox)
- [RPC 適配器](https://docs.openclaw.ai/reference/rpc)
- [佇列](https://docs.openclaw.ai/concepts/queue)

## 工作區與技能

- [技能設定](https://docs.openclaw.ai/tools/skills-config)
- [預設 AGENTS](https://docs.openclaw.ai/reference/AGENTS.default)
- [範本：AGENTS](https://docs.openclaw.ai/reference/templates/AGENTS)
- [範本：BOOTSTRAP](https://docs.openclaw.ai/reference/templates/BOOTSTRAP)
- [範本：IDENTITY](https://docs.openclaw.ai/reference/templates/IDENTITY)
- [範本：SOUL](https://docs.openclaw.ai/reference/templates/SOUL)
- [範本：TOOLS](https://docs.openclaw.ai/reference/templates/TOOLS)
- [範本：USER](https://docs.openclaw.ai/reference/templates/USER)

## 平台內部

- [macOS 開發設置](https://docs.openclaw.ai/platforms/mac/dev-setup)
- [macOS 選單列](https://docs.openclaw.ai/platforms/mac/menu-bar)
- [macOS 語音喚醒](https://docs.openclaw.ai/platforms/mac/voicewake)
- [iOS 節點](https://docs.openclaw.ai/platforms/ios)
- [Android 節點](https://docs.openclaw.ai/platforms/android)
- [Windows (WSL2)](https://docs.openclaw.ai/platforms/windows)
- [Linux 應用程式](https://docs.openclaw.ai/platforms/linux)

## 電子郵件鉤子（Gmail）

- [docs.openclaw.ai/gmail-pubsub](https://docs.openclaw.ai/automation/gmail-pubsub)

## Molty

OpenClaw 是為 **Molty** 建造的，一個太空龍蝦 AI 助理。🦞
由 Peter Steinberger 和社群共同開發。

- [openclaw.ai](https://openclaw.ai)
- [soul.md](https://soul.md)
- [steipete.me](https://steipete.me)
- [@openclaw](https://x.com/openclaw)

## 社群

請參閱 [CONTRIBUTING.md](CONTRIBUTING.md) 了解指南、維護者和如何提交 PR。
歡迎 AI/vibe-coded PR！🤖

特別感謝 [Mario Zechner](https://mariozechner.at/) 的支持和 [pi-mono](https://github.com/badlogic/pi-mono)。
特別感謝 Adam Doppelt 的 lobster.bot。

## 授權

[MIT 授權](LICENSE)
