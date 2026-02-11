# A-GEN (Agent Manager)

> 一個 Agent 管理系統，讓你同時管理多個專案和多個角色

## 特色

- 🎯 **多專案同時運行** - 同時開發多個專案
- 👥 **多角色協作** - 前端、後端、測試、DevOps、審查者
- 🔄 **整合 vibe-coding-workflow** - 每個 agent 都遵循標準開發流程
- 🔒 **內建安全檢查** - 自動檢查敏感資料

## 架構

```
┌──────────────────────────────────────────────────────────────┐
│                    老闆 Agent（主視窗）                        │
│                                                               │
│  用戶：「專案 A 需要前端和後端，專案 B 需要後端和測試」          │
│                                                               │
│  老闆：分析任務 → 分配專案 × 角色 → 啟動所有 agent             │
└──────────────────────────────────────────────────────────────┘
                            │
          ┌─────────────────┴─────────────────┐
          ▼                                   ▼
┌─────────────────────────┐    ┌─────────────────────────┐
│       專案 A            │    │       專案 B            │
├────────────┬───────────┤    ├────────────┬───────────┤
│  Agent 1   │  Agent 2  │    │  Agent 3   │  Agent 4  │
│   前端     │   後端    │    │   後端     │   測試    │
│  用 vibe   │  用 vibe  │    │  用 vibe   │  用 vibe  │
│  coding    │  coding   │    │  coding    │  coding   │
└────────────┴───────────┘    └────────────┴───────────┘
```

## 安裝

```bash
# 1. 克隆此 repo
git clone https://github.com/chihao919/AI-agent.git

# 2. 在 Claude Code 中打開並說：
幫我安裝 AI-agent
```

Claude Code 會自動：
1. 檢查並安裝依賴的 tip skills
2. 安裝 A-GEN skills 到 `~/.claude/skills/`

詳細安裝說明請見 [INSTALL.md](./INSTALL.md)

## 使用方式

### 進入老闆模式

在 Claude Code 中輸入：

```
/boss
```

### 描述你的任務

```
我有兩個專案要同時開發：
- project-a（電商網站）：需要前端、後端、測試
- project-b（API 服務）：需要後端、測試
```

### 老闆會這樣回應

```
📊 任務分解：
┌─────────────────────────────────────────┐
│ 專案 A（電商網站）                        │
│   • 前端開發 → Agent 1                   │
│   • 後端開發 → Agent 2                   │
│   • 測試    → Agent 3                   │
├─────────────────────────────────────────┤
│ 專案 B（API 服務）                        │
│   • 後端開發 → Agent 4                   │
│   • 測試    → Agent 5                   │
└─────────────────────────────────────────┘

🚀 正在啟動 5 個 agent...
```

### 查看進度

```
/status
```

```
📊 進度報告：

專案 A（電商網站）
├── 前端：✅ Step 3 實作中（70%）
├── 後端：✅ Step 4 審查中
└── 測試：✅ Step 2 測試生成完成

專案 B（API 服務）
├── 後端：✅ Step 3 實作中（50%）
└── 測試：⏳ 等待後端完成
```

## 可用角色

| 角色 | 說明 |
|------|------|
| **frontend** | 前端開發 - React, Vue, CSS, UI/UX |
| **backend** | 後端開發 - API, 資料庫, 伺服器邏輯 |
| **tester** | 測試工程師 - 單元測試, 整合測試, QA |
| **devops** | DevOps - CI/CD, 部署, 監控 |
| **reviewer** | 程式碼審查 - 最佳實踐, 程式碼品質 |

## 專案結構

```
AI-agent/
├── CLAUDE.md              # 老闆 agent 配置
├── README.md              # 說明文件（你正在看）
├── INSTALL.md             # 安裝指示
└── skills/
    ├── boss-mode.md       # 老闆模式 skill（核心）
    └── roles/             # 角色定義
        ├── frontend.md    # 前端開發者
        ├── backend.md     # 後端開發者
        ├── tester.md      # 測試工程師
        ├── devops.md      # DevOps 工程師
        └── reviewer.md    # 程式碼審查者
```

## 依賴

- [tip](https://github.com/chihao919/tip) - 提供 vibe-coding-workflow 和 security-check skills

（安裝時會自動處理）

## License

MIT
