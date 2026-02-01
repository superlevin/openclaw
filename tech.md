# OpenClaw 技術文件

本文件提供 OpenClaw 專案的詳細技術架構說明、模組結構分析和開發指南。

## 目錄

1. [專案概述](#專案概述)
2. [系統架構](#系統架構)
3. [目錄結構](#目錄結構)
4. [核心模組說明](#核心模組說明)
5. [技術棧](#技術棧)
6. [CLI 命令系統](#cli-命令系統)
7. [Gateway 架構](#gateway-架構)
8. [頻道整合](#頻道整合)
9. [代理系統](#代理系統)
10. [安全性架構](#安全性架構)
11. [開發指南](#開發指南)
12. [測試策略](#測試策略)
13. [部署說明](#部署說明)

---

## 專案概述

OpenClaw 是一個開源的個人 AI 助理平台，設計目標是在使用者自己的設備上運行，提供本地優先、快速且永遠在線的 AI 助理體驗。

### 核心設計原則

1. **本地優先（Local-first）**：Gateway 在本地運行，所有數據保持在使用者控制範圍內
2. **多頻道支援**：整合多種通訊平台（WhatsApp、Telegram、Discord、Slack 等）
3. **模組化設計**：清晰的模組邊界，便於擴展和維護
4. **跨平台支援**：支援 macOS、Linux、Windows（WSL2）、iOS 和 Android

### 主要功能

- **Gateway 控制平面**：WebSocket 服務器，管理所有會話、頻道和工具
- **多頻道收件匣**：統一管理來自不同通訊平台的訊息
- **語音功能**：語音喚醒（Voice Wake）和對話模式（Talk Mode）
- **即時 Canvas**：代理驅動的視覺工作區
- **自動化工具**：瀏覽器控制、定時任務、webhooks 等

---

## 系統架構

### 高層架構圖

```
┌─────────────────────────────────────────────────────────────────────┐
│                           訊息頻道層                                 │
│  WhatsApp │ Telegram │ Slack │ Discord │ Signal │ iMessage │ 更多  │
└─────────────────────────────┬───────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Gateway（控制平面）                             │
│                    ws://127.0.0.1:18789                             │
│  ┌─────────────┬─────────────┬─────────────┬─────────────────────┐  │
│  │  會話管理    │  頻道路由   │  工具執行    │  事件系統            │  │
│  └─────────────┴─────────────┴─────────────┴─────────────────────┘  │
└─────────────────────────────┬───────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
          ▼                   ▼                   ▼
    ┌───────────┐      ┌───────────┐      ┌───────────┐
    │ Pi 代理    │      │ CLI 工具  │      │ 客戶端應用 │
    │  (RPC)    │      │           │      │ macOS/iOS │
    └───────────┘      └───────────┘      └───────────┘
```

### 核心元件

#### 1. Gateway 服務器

Gateway 是系統的核心控制平面，負責：

- **WebSocket 服務**：處理客戶端連接和訊息路由
- **會話管理**：維護對話狀態和上下文
- **頻道整合**：統一處理來自不同通訊平台的訊息
- **工具執行**：協調各種工具（瀏覽器、節點等）的執行
- **認證授權**：管理存取控制和安全策略

#### 2. Pi 代理

基於 pi-mono 專案的代理執行時：

- **RPC 模式**：透過 JSON-RPC 與 Gateway 通訊
- **工具串流**：支援工具調用的串流輸出
- **區塊串流**：支援長回覆的分塊傳輸

#### 3. CLI 工具

提供命令列介面用於：

- Gateway 管理和控制
- 訊息發送和接收
- 設定配置
- 系統診斷

---

## 目錄結構

```
openclaw/
├── src/                      # 主要原始碼
│   ├── cli/                  # CLI 命令實作
│   │   ├── program/          # 命令註冊和解析
│   │   ├── browser-cli.ts    # 瀏覽器控制 CLI
│   │   ├── gateway-cli.ts    # Gateway 管理 CLI
│   │   └── ...
│   ├── commands/             # 高階命令實作
│   │   ├── agent.ts          # 代理命令
│   │   ├── channels/         # 頻道相關命令
│   │   ├── doctor.ts         # 診斷命令
│   │   └── ...
│   ├── gateway/              # Gateway 服務器核心
│   │   ├── server/           # WebSocket 服務器實作
│   │   ├── protocol/         # 協定定義
│   │   ├── server-methods/   # RPC 方法處理
│   │   └── ...
│   ├── channels/             # 頻道整合層
│   │   ├── registry.ts       # 頻道註冊表
│   │   ├── web/              # WebChat 實作
│   │   └── ...
│   ├── agents/               # 代理系統
│   ├── browser/              # 瀏覽器控制模組
│   ├── discord/              # Discord 整合
│   ├── telegram/             # Telegram 整合
│   ├── slack/                # Slack 整合
│   ├── signal/               # Signal 整合
│   ├── whatsapp/             # WhatsApp 整合
│   ├── imessage/             # iMessage 整合
│   ├── config/               # 設定管理
│   ├── hooks/                # 鉤子系統
│   ├── media/                # 媒體處理
│   ├── memory/               # 記憶體管理
│   ├── plugins/              # 插件系統
│   ├── providers/            # AI 提供者
│   ├── routing/              # 訊息路由
│   ├── security/             # 安全性模組
│   ├── sessions/             # 會話管理
│   ├── terminal/             # 終端 UI 工具
│   ├── tts/                  # 文字轉語音
│   ├── utils/                # 工具函數
│   └── ...
├── apps/                     # 配套應用程式
│   ├── macos/                # macOS 選單列應用
│   ├── ios/                  # iOS 節點應用
│   ├── android/              # Android 節點應用
│   └── shared/               # 共享程式碼
├── extensions/               # 擴充頻道插件
│   ├── msteams/              # Microsoft Teams
│   ├── matrix/               # Matrix
│   ├── zalo/                 # Zalo
│   └── ...
├── ui/                       # 網頁 UI（Control UI、WebChat）
├── docs/                     # 文件
├── scripts/                  # 建置和工具腳本
├── test/                     # 測試檔案
├── skills/                   # 內建技能
├── patches/                  # npm 套件修補
└── vendor/                   # 第三方程式碼
```

---

## 核心模組說明

### 1. CLI 模組 (`src/cli/`)

CLI 模組使用 [Commander.js](https://github.com/tj/commander.js) 建構命令列介面。

#### 命令註冊系統

```typescript
// src/cli/program/command-registry.ts
export type CommandRegistration = {
  id: string;
  register: (params: CommandRegisterParams) => void;
  routes?: RouteSpec[];
};

export const commandRegistry: CommandRegistration[] = [
  { id: "setup", register: ({ program }) => registerSetupCommand(program) },
  { id: "onboard", register: ({ program }) => registerOnboardCommand(program) },
  { id: "configure", register: ({ program }) => registerConfigureCommand(program) },
  // ... 更多命令
];
```

#### 主要 CLI 命令

| 命令 | 說明 |
|------|------|
| `openclaw gateway` | 啟動 Gateway 服務器 |
| `openclaw agent` | 與代理互動 |
| `openclaw message send` | 發送訊息 |
| `openclaw onboard` | 新手引導精靈 |
| `openclaw doctor` | 系統診斷 |
| `openclaw channels` | 頻道管理 |
| `openclaw config` | 設定管理 |
| `openclaw status` | 狀態查詢 |

### 2. Gateway 模組 (`src/gateway/`)

Gateway 是核心服務器，提供 WebSocket API 和 HTTP API。

#### 服務器組件

```typescript
// 主要組件
src/gateway/
├── server/                 # 服務器核心
│   ├── ws.ts              # WebSocket 處理
│   ├── http.ts            # HTTP 處理
│   └── ...
├── server-methods/        # RPC 方法
│   ├── agent.ts           # 代理相關方法
│   ├── chat.ts            # 聊天相關方法
│   ├── sessions.ts        # 會話管理方法
│   └── ...
├── protocol/              # 協定定義
│   ├── messages.ts        # 訊息類型
│   └── ...
└── ...
```

#### WebSocket 協定

Gateway 使用 JSON-RPC 2.0 風格的協定：

```typescript
// 請求格式
interface GatewayRequest {
  id: string;
  method: string;
  params?: Record<string, unknown>;
}

// 回應格式
interface GatewayResponse {
  id: string;
  result?: unknown;
  error?: { code: number; message: string };
}
```

#### 主要 RPC 方法

| 方法 | 說明 |
|------|------|
| `chat.send` | 發送聊天訊息 |
| `chat.stream` | 串流聊天回覆 |
| `sessions.list` | 列出會話 |
| `sessions.patch` | 更新會話設定 |
| `node.list` | 列出節點 |
| `node.invoke` | 調用節點操作 |
| `config.get` | 獲取設定 |
| `config.patch` | 更新設定 |

### 3. 頻道模組 (`src/channels/`)

頻道模組提供統一的訊息處理介面。

#### 頻道註冊表

```typescript
// src/channels/registry.ts
export interface ChannelPlugin {
  id: string;
  name: string;
  init: (config: ChannelConfig) => Promise<void>;
  send: (message: OutboundMessage) => Promise<void>;
  stop: () => Promise<void>;
}

export class ChannelRegistry {
  register(plugin: ChannelPlugin): void;
  get(id: string): ChannelPlugin | undefined;
  list(): ChannelPlugin[];
}
```

#### 支援的頻道

| 頻道 | 模組位置 | 使用的函式庫 |
|------|----------|-------------|
| WhatsApp | `src/whatsapp/` | Baileys |
| Telegram | `src/telegram/` | grammY |
| Discord | `src/discord/` | discord.js (Carbon) |
| Slack | `src/slack/` | Bolt |
| Signal | `src/signal/` | signal-cli |
| iMessage | `src/imessage/` | imsg |
| LINE | `src/line/` | @line/bot-sdk |

### 4. 代理模組 (`src/agents/`)

代理模組管理 AI 代理的生命週期和配置。

#### 代理配置

```typescript
interface AgentConfig {
  id: string;
  name?: string;
  model: string;
  workspace?: string;
  sandbox?: SandboxConfig;
  tools?: ToolConfig[];
}
```

### 5. 媒體模組 (`src/media/`)

處理多媒體內容（圖片、音訊、影片）。

#### 功能

- 圖片處理和縮放（使用 Sharp）
- 音訊轉錄
- 影片處理
- 檔案類型檢測

### 6. 安全模組 (`src/security/`)

實作安全性相關功能。

#### 功能

- 認證和授權
- 允許清單管理
- 沙盒隔離
- 配對驗證

---

## 技術棧

### 核心技術

| 類別 | 技術 | 說明 |
|------|------|------|
| 語言 | TypeScript (ESM) | 主要開發語言 |
| 運行時 | Node.js ≥22 | 生產運行時 |
| 開發運行時 | Bun | 快速 TypeScript 執行 |
| 套件管理 | pnpm | 高效的套件管理 |

### 主要依賴

#### 核心框架

| 套件 | 用途 |
|------|------|
| `commander` | CLI 框架 |
| `express` | HTTP 服務器 |
| `ws` | WebSocket 實作 |
| `zod` | 執行時類型驗證 |
| `@sinclair/typebox` | JSON Schema 產生 |

#### AI/LLM 整合

| 套件 | 用途 |
|------|------|
| `@mariozechner/pi-*` | Pi 代理核心 |
| `@aws-sdk/client-bedrock` | AWS Bedrock 整合 |

#### 通訊頻道

| 套件 | 用途 |
|------|------|
| `@whiskeysockets/baileys` | WhatsApp Web 協定 |
| `grammy` | Telegram Bot API |
| `@buape/carbon` | Discord 整合 |
| `@slack/bolt` | Slack 整合 |
| `@line/bot-sdk` | LINE 整合 |

#### 工具和媒體

| 套件 | 用途 |
|------|------|
| `playwright-core` | 瀏覽器自動化 |
| `sharp` | 圖片處理 |
| `pdfjs-dist` | PDF 解析 |
| `node-edge-tts` | 文字轉語音 |

#### 開發工具

| 套件 | 用途 |
|------|------|
| `vitest` | 測試框架 |
| `tsx` | TypeScript 執行器 |
| `oxlint` | 程式碼檢查 |
| `oxfmt` | 程式碼格式化 |

---

## CLI 命令系統

### 命令結構

CLI 使用多層命令結構：

```
openclaw <command> [subcommand] [options]
```

### 命令註冊流程

```typescript
// 1. 建立程式
const program = new Command();

// 2. 設定幫助和前置動作
configureProgramHelp(program, ctx);
registerPreActionHooks(program, ctx.programVersion);

// 3. 註冊所有命令
registerProgramCommands(program, ctx, argv);

// 4. 解析並執行
program.parse(process.argv);
```

### 添加新命令

1. 在 `src/commands/` 建立命令實作：

```typescript
// src/commands/my-command.ts
export async function myCommand(options: MyCommandOptions): Promise<void> {
  // 實作命令邏輯
}
```

2. 在 `src/cli/` 建立 CLI 包裝：

```typescript
// src/cli/my-command-cli.ts
export function registerMyCommandCli(program: Command) {
  program
    .command('my-command')
    .description('描述')
    .option('--flag', '選項說明')
    .action(async (options) => {
      await myCommand(options);
    });
}
```

3. 在命令註冊表中註冊：

```typescript
// src/cli/program/command-registry.ts
export const commandRegistry: CommandRegistration[] = [
  // ...
  { id: "my-command", register: ({ program }) => registerMyCommandCli(program) },
];
```

---

## Gateway 架構

### 啟動流程

```
1. 載入設定 (openclaw.json)
2. 初始化日誌系統
3. 啟動 WebSocket 服務器
4. 啟動 HTTP 服務器（控制 UI、API）
5. 初始化頻道連接
6. 載入插件
7. 啟動 Cron 排程器
8. 發布 mDNS 服務（可選）
```

### 請求處理流程

```
客戶端請求
    │
    ▼
WebSocket 服務器
    │
    ▼
認證檢查
    │
    ▼
方法路由
    │
    ▼
方法處理器
    │
    ▼
回應返回
```

### 會話管理

```typescript
interface Session {
  id: string;
  agentId: string;
  channel: string;
  peer: string;
  state: SessionState;
  history: Message[];
  metadata: SessionMetadata;
}
```

---

## 頻道整合

### 訊息流程

```
外部頻道訊息
    │
    ▼
頻道適配器
    │
    ▼
訊息標準化
    │
    ▼
路由決策
    │
    ▼
會話處理
    │
    ▼
代理處理
    │
    ▼
回覆生成
    │
    ▼
頻道發送
```

### 添加新頻道

1. 建立頻道模組：

```typescript
// src/my-channel/index.ts
export class MyChannelAdapter implements ChannelAdapter {
  async init(config: MyChannelConfig): Promise<void> {}
  async send(message: OutboundMessage): Promise<void> {}
  async stop(): Promise<void> {}
}
```

2. 註冊到頻道系統：

```typescript
// src/channels/registry.ts
registry.register('my-channel', MyChannelAdapter);
```

3. 添加設定 schema：

```typescript
// src/config/schema.ts
const myChannelSchema = Type.Object({
  token: Type.String(),
  // ... 更多設定
});
```

---

## 代理系統

### 代理生命週期

```
1. 載入代理設定
2. 初始化工作區
3. 載入技能
4. 建立會話
5. 處理訊息
6. 調用工具
7. 生成回覆
8. 更新狀態
```

### 工具系統

```typescript
interface Tool {
  name: string;
  description: string;
  parameters: JSONSchema;
  execute: (params: unknown) => Promise<unknown>;
}
```

### 內建工具

| 工具 | 說明 |
|------|------|
| `bash` | 執行 shell 命令 |
| `browser` | 瀏覽器控制 |
| `read` / `write` / `edit` | 檔案操作 |
| `sessions_*` | 會話間通訊 |
| `canvas` | Canvas 控制 |
| `nodes` | 節點操作 |

---

## 安全性架構

### 認證機制

1. **令牌認證**：WebSocket 連接時提供令牌
2. **密碼認證**：HTTP API 的 Basic Auth
3. **Tailscale 認證**：使用 Tailscale 身份標頭

### 存取控制

```typescript
interface AccessPolicy {
  allowFrom: string[];      // 允許的發送者
  dmPolicy: 'open' | 'pairing' | 'deny';
  groupPolicy: 'open' | 'deny';
  elevated: boolean;        // 提升權限
}
```

### 沙盒隔離

```typescript
interface SandboxConfig {
  mode: 'off' | 'non-main' | 'all';
  allowTools: string[];
  denyTools: string[];
  dockerImage?: string;
}
```

---

## 開發指南

### 環境設置

```bash
# 1. 複製專案
git clone https://github.com/openclaw/openclaw.git
cd openclaw

# 2. 安裝依賴
pnpm install

# 3. 建置 UI
pnpm ui:build

# 4. 建置專案
pnpm build

# 5. 執行開發 Gateway
pnpm gateway:dev
```

### 開發命令

| 命令 | 說明 |
|------|------|
| `pnpm build` | 建置專案 |
| `pnpm lint` | 程式碼檢查 |
| `pnpm format` | 程式碼格式化 |
| `pnpm test` | 執行測試 |
| `pnpm openclaw` | 執行開發版 CLI |
| `pnpm gateway:watch` | 開發模式 Gateway |

### 程式碼風格

- 使用 TypeScript 嚴格模式
- 避免使用 `any` 類型
- 使用 ESM 模組系統
- 遵循 Oxlint 規則
- 檔案保持在 ~500 行以內

### 提交規範

使用 Conventional Commits 格式：

```
<type>: <description>

[optional body]
```

類型：`feat`、`fix`、`docs`、`style`、`refactor`、`test`、`chore`

---

## 測試策略

### 測試類型

| 類型 | 位置 | 說明 |
|------|------|------|
| 單元測試 | `*.test.ts` | 測試單一模組 |
| E2E 測試 | `*.e2e.test.ts` | 端對端測試 |
| 整合測試 | `vitest.live.config.ts` | 需要真實 API |

### 執行測試

```bash
# 單元測試
pnpm test

# 覆蓋率報告
pnpm test:coverage

# E2E 測試
pnpm test:e2e

# Live 測試（需要 API 金鑰）
OPENCLAW_LIVE_TEST=1 pnpm test:live
```

### 測試覆蓋率

目標覆蓋率：70%（行數、分支、函數、語句）

---

## 部署說明

### 生產部署

#### 使用 npm

```bash
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

#### 使用 Docker

```bash
docker pull openclaw/openclaw
docker run -d -p 18789:18789 openclaw/openclaw
```

### 設定檔

主要設定檔：`~/.openclaw/openclaw.json`

```json5
{
  agent: {
    model: "anthropic/claude-opus-4-5"
  },
  gateway: {
    port: 18789,
    bind: "loopback"
  },
  channels: {
    telegram: {
      botToken: "YOUR_TOKEN"
    }
  }
}
```

### 環境變數

| 變數 | 說明 |
|------|------|
| `OPENCLAW_STATE_DIR` | 狀態目錄 |
| `OPENCLAW_CONFIG_PATH` | 設定檔路徑 |
| `TELEGRAM_BOT_TOKEN` | Telegram 機器人令牌 |
| `DISCORD_BOT_TOKEN` | Discord 機器人令牌 |
| `SLACK_BOT_TOKEN` | Slack 機器人令牌 |

---

## 附錄

### 相關資源

- [官方文件](https://docs.openclaw.ai)
- [GitHub 儲存庫](https://github.com/openclaw/openclaw)
- [Discord 社群](https://discord.gg/clawd)
- [DeepWiki](https://deepwiki.com/openclaw/openclaw)

### 授權

MIT 授權

---

*本文件最後更新：2026 年 2 月*
