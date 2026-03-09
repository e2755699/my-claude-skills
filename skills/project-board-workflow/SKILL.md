---
name: project-board-workflow
description: Performi 專案看板工作流程。開工前讀 board，收工後更新 board + 連動 docs。任何涉及任務管理、客戶溝通、帳密查詢、架構決策的操作都應使用此 skill。ALWAYS use this skill when user completes any task, asks about project status, provides credentials, makes decisions, or needs to start new work. Use proactively without waiting for explicit user request.
---

# Performi Project Board Workflow

## 文件系統

```
docs/project-v2/
  ├── BOARD.md          → 任務看板（做什麼、做到哪）
  ├── CLIENT_LOG.md     → 客戶溝通紀錄（倒序，#tag 可搜）
  ├── ASSETS.md         → 帳密/IP/credential（唯一正確來源）
  ├── DECISIONS.md      → 架構決策（有 why）
  ├── DOC_INDEX.md      → 所有 docs 索引 + cross-reference
  └── DESIGN_RATIONALE.md → 為什麼選這套系統

CHANGELOG_AI.md           → AI 變更日誌（每次重大改動記錄在最上面）
scripts/board-summary.cjs → CLI dashboard（--who / --tag / --since）
```

## When to Use

**PROACTIVE TRIGGERS (Use WITHOUT user asking):**
- 開始任何開發任務前
- ✨ Just completed any coding/config work (even if user doesn't say "done")
- ✨ Successfully ran commands that indicate progress (tests, builds, deployments)
- ✨ User provided credentials/info that needs storing
- ✨ User made positive comments indicating satisfaction ("好的", "看起來不錯")
- ✨ User asks "what's next?" or shifts to different topic
- ✨ Natural conversation pause after completing work
- ✨ User gives summary of what was accomplished

**REACTIVE TRIGGERS (User explicitly mentions):**
- 涉及客戶溝通或外部依賴
- 需要查詢帳密、IP、credential
- 做了架構決策需要記錄
- 交接或回顧專案進度

**SMART DETECTION EXAMPLES:**
```
User: "npm test 全部通過了，看起來沒問題"
→ TRIGGER: Step 3 收工流程

User: "好的，那我們現在可以部署了"
→ TRIGGER: Step 3 更新進度 + Step 1 讀下個任務

User: "這個 API 已經可以正常 call 了"
→ TRIGGER: Step 3 記錄完成狀況

User: "謝謝，那接下來要做什麼？"
→ TRIGGER: Step 3 更新 + Step 1 查看下個優先任務
```

## Workflow

### Step 1：開工前 — 讀板

1. 讀 `docs/project-v2/BOARD.md` → 先看最上面的 **Current Focus** 區塊，這是上次 session 留下的接續點
2. 看其他 task 的狀態、blocker、Related Docs
3. 涉及帳密/IP → 讀 `ASSETS.md`
4. 涉及客戶 → 讀 `CLIENT_LOG.md`
5. 不確定某份 doc 是否最新 → 讀 `DOC_INDEX.md` 看 status 欄
6. 檢查 `.cursor/plans/` 是否有上一個 session 留下的 active plan → 有的話先讀，確認是否需要繼續

### Step 2：做事

正常開發。

### Step 3：收工後 — 更新板 + 連動 docs

> **前提**：更新任何文件前，先查 `docs-guide` skill 的 Content Boundary 表，確認這筆資訊該放哪份文件。

按順序：

**3a. 更新 BOARD.md**

首先更新 **Current Focus** 區塊（在 BOARD.md 最上面，`---` 分隔線之前）：

```markdown
> **Current Focus**: F6 SharePoint 檔案上傳整合
> **Next Step**: 等 Ryan 確認 Site ID，拿到後填入 .env 並測試上傳
> **Blocked by**: IT 尚未確認 SharePoint site 建立（C11）
```

規則：
- 永遠只寫**一個** focus（如果同時在做多件事，寫最重要的那個）
- `Next Step` 寫得越具體越好 — 下次 AI 開工時第一眼就知道要做什麼
- 有 blocker 就寫，沒有就省略 `Blocked by`
- 如果 task 做完了，換成下一個要做的 task

然後更新 task 狀態：

Task Status 定義（嚴格遵守）：

內部任務：`done` / `in-progress` / `not-started`

外部依賴任務（需要客戶 / IT 配合）：

| Status | 意義 | 責任方 |
|--------|------|--------|
| `未申請` | 未送出申請 | 我方 |
| `申請中` | 已送出申請，等客戶準備 | 客戶 |
| `待驗證` | 客戶準備好了，等我們驗證 | 我方 |
| `已完成` | 驗證完了沒問題 | - |
| `未確認` | 狀況完全不明 | 待釐清 |

**禁止**：訊息沒發就標「申請中」；客戶還沒準備好就標「待驗證」；沒驗證就標「已完成」。

- 如果做了計劃外的工作 → 在 BOARD.md **新增** task（不只是改狀態）
- 如果建了 Cursor Plan（`.cursor/plans/`）→ 確保 BOARD.md 也有對應的 task
  - Plan = session 層級（做完即過期），BOARD.md = persistent

**3b. 查 DOC_INDEX.md Cross-Reference 表**
- 表在 DOC_INDEX.md 最底部
- 查你完成的 task 需要連動更新哪些 docs → 去更新

**3c. 如果跟客戶有互動 → CLIENT_LOG.md 加一筆在最上面**
```
| C10 | 2026-03-01 | 做了什麼 | 對方是誰 | `#tag1` `#tag2` | 結果 |
```

Result 欄狀態（同上述外部依賴定義）：`未申請` / `申請中` / `待驗證` / `Done` / `未確認`

常用 tag：`#azure-ad` `#dns` `#infra` `#firewall` `#vpn` `#ssl` `#sharepoint` `#business` `#bug` `#redirect`

**3d. 如果做了架構決策 → DECISIONS.md 加一段**
```markdown
## 2026-03-01: 決策標題

**Decision**: 決定了什麼
**Why**: 為什麼
**Alternative**: 考慮過但沒選的
**Files**: 影響到的檔案
```

**3e. 如果需要新增文件 → 查 docs-guide 確認目錄 + 建檔 + 加到 DOC_INDEX.md**

放哪個目錄、什麼內容該放哪份文件 → 查 `docs-guide` skill（Content Boundary 表 + 各目錄說明）。不要在這裡重複維護。

**3f. 內容分享提醒（主動觸發）**

完成任務或修 bug 後，AI 應主動評估這次工作是否值得整理成分享素材。
符合以下任一條件就**主動提醒**使用者：

- AI 犯了錯並修正（pitfall case study）
- 實作了有趣的技術方案（值得 blog 或簡報）
- 對話過程展示了 AI 協作的好/壞範例
- 解決了一個需要多步 debug 的問題

提醒格式：
> 這次的 [簡述] 蠻適合整理成分享素材的（pitfall / 技術文 / 協作案例）。
> 要我用 content-creation skill 整理嗎？

使用者回答 yes → 查 `content-creation` skill 開始整理。
使用者回答 no → 不做，繼續。

**3g. 更新 CHANGELOG_AI.md（加在最上面）**

```markdown
## YYYY-MM-DD - 變更標題

### 📝 變更摘要
**English**: One-line summary in English
**中文**: 一行中文摘要

### ✨ 變更內容
- 修改了什麼、為什麼

### 📁 修改的檔案
| 檔案 | 變更內容 |
|------|---------|
| `path/to/file` | 做了什麼 |
```

### Step 4：確認

跑 `node scripts/board-summary.cjs` 確認看板摘要正確。

## Single Source of Truth

| 找什麼 | 去哪裡 |
|--------|--------|
| VM IP / 帳密 / credential | `ASSETS.md`（唯一來源） |
| 任務進度 | `BOARD.md` |
| 客戶溝通 | `CLIENT_LOG.md` |
| 架構決策 | `DECISIONS.md` |
| AI 變更歷史 | `CHANGELOG_AI.md` |
| 歷史申請表 | `docs/infrastructure/`（凍結 archive，不更新） |

## 被動接收 Credential / 資產時的處理流程

當客戶或 IT 突然提供了新資訊（credential、業務規則、設定確認等），不管當下在做什麼，**立刻**處理：

**Step 0：先分類** — 查 `docs-guide` 的 Content Boundary 表，判斷這筆資訊屬於哪種類型：
- credential / IP / 帳密 → 走下面的 credential 流程
- 業務規則（命名規則、資料格式等）→ 寫進對應的 `docs/architecture/{FEATURE}.md`
- 其他 → 依 docs-guide 判斷

**Credential 流程**（僅限帳密/IP/credential 類資訊）：
1. **ASSETS.md** — 第一時間寫入（這是唯一正確來源，不能只記在聊天裡）
2. **對應的 `.env`** — 如果是程式需要的環境變數（如 Site ID、Client Secret），同步更新 `.env` 檔
3. **BOARD.md** — 把相關 task 的 blocker 移除、狀態改為 `待驗證`
4. **CLIENT_LOG.md** — 記錄誰、什麼時候、給了什麼

> 核心原則：credential 資訊的 single source of truth 永遠是 `ASSETS.md`。
> 如果只更新了 `.env` 但沒寫進 `ASSETS.md`，下次換環境部署時就會找不到。

## 禁止事項

- 帳密不放 BOARD.md → 只放 ASSETS.md
- 不動 `docs/infrastructure/`（archive）
- DOC_INDEX 標 `redundant` / `archive` 的文件不更新

## 未來改善（已評估，暫不實作）

**Task 優先級欄位**：目前 19 個 not-started task 沒有明確 priority。暫不加是因為：
- Current Focus 已解決「下次做什麼」的問題
- Blocker 關係隱含了執行順序（D3 → D4 → D5）
- 加 priority 欄位會增加每張表格的維護成本（做完一個要重新排序）
- 真的需要時再加

## 快速查詢

```bash
node scripts/board-summary.cjs              # 全局
node scripts/board-summary.cjs --who Ryan   # 過濾人
node scripts/board-summary.cjs --tag infra  # 過濾 tag
node scripts/board-summary.cjs --since 7d   # 最近 N 天
```
