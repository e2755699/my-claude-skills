# 📦 Skills 安裝指南

> 詳細的安裝和設定說明

---

## 🎯 安裝前準備

### 確認環境
- ✅ Claude Code 已安裝並運作正常
- ✅ 專案目錄有 `.claude/skills/` 和 `.cursor/rules/` 目錄
- ✅ 有適當的檔案寫入權限

### 檢查目錄結構
```bash
your-project/
├── .claude/
│   └── skills/          ← Skills 安裝位置
└── .cursor/
    └── rules/           ← Rules 安裝位置
```

---

## 🚀 安裝方式

### 方式1: 單個 Skill 安裝 (推薦新手)

```bash
# 1. 進入你的專案目錄
cd your-project

# 2. 建立 skill 目錄 (如果不存在)
mkdir -p .claude/skills/project-board-workflow

# 3. 複製 skill 檔案
cp ~/my-claude-skills/skills/project-board-workflow/SKILL.md .claude/skills/project-board-workflow/

# 4. 複製相關 rules
cp ~/my-claude-skills/rules/board-sync.mdc .cursor/rules/
cp ~/my-claude-skills/rules/completion-reminder.mdc .cursor/rules/
cp ~/my-claude-skills/rules/smart-workflow-trigger.mdc .cursor/rules/

# 5. 重新啟動 Claude Code
```

### 方式2: 批量安裝 (適合有經驗用戶)

```bash
# 複製所有 skills 和 rules
cp -r ~/my-claude-skills/skills/* .claude/skills/
cp -r ~/my-claude-skills/rules/* .cursor/rules/
```

### 方式3: 符號連結 (開發者模式)

```bash
# 建立符號連結，方便同步更新
ln -s ~/my-claude-skills/skills/* .claude/skills/
ln -s ~/my-claude-skills/rules/* .cursor/rules/
```

---

## ✅ 安裝驗證

### 檢查 Skills 載入
```bash
# 重新啟動 Claude Code 後，檢查 skills 是否載入
# 可以問 Claude: "你有哪些 skills 可用？"
```

### 檢查 Rules 生效
```bash
# 檢查 rules 檔案是否存在
ls .cursor/rules/

# 應該看到:
# board-sync.mdc
# completion-reminder.mdc
# smart-workflow-trigger.mdc
```

### 功能測試
```bash
# 測試 project-board-workflow skill
# 嘗試說: "我完成了一個功能，需要更新進度"
# 應該會自動觸發 skill 的更新流程
```

---

## ⚠️ 常見問題

### Q: Skills 沒有載入
```bash
# 解決方法:
1. 確認檔案路徑正確: .claude/skills/[skill-name]/SKILL.md
2. 重新啟動 Claude Code
3. 檢查 SKILL.md 格式是否正確 (YAML frontmatter + Markdown)
```

### Q: Rules 沒有生效
```bash
# 解決方法:
1. 確認檔案副檔名是 .mdc
2. 檢查檔案路徑: .cursor/rules/[rule-name].mdc
3. 重新啟動 Cursor (如果使用 Cursor)
```

### Q: Skill 觸發不準確
```bash
# 排除方法:
1. 檢查 description 是否包含適當的觸發關鍵字
2. 確認相關 rules 已安裝
3. 測試不同的觸發語句
4. 查看 skill 的 "When to Use" 章節
```

### Q: 與現有 Skills 衝突
```bash
# 解決方法:
1. 檢查是否有相似功能的 skills
2. 調整 skill 的觸發條件
3. 重新命名有衝突的 skills
4. 移除不再需要的舊 skills
```

---

## 🔧 自訂設定

### 調整觸發條件
```markdown
# 編輯 SKILL.md 的 description 欄位
description: 原始描述。加入你的自訂觸發條件。
```

### 修改工作流程
```markdown
# 編輯 SKILL.md 的 Workflow 章節
## Workflow
### Step 1：你的自訂步驟
```

### 整合專案特定工具
```markdown
# 在 skill 中加入你的專案工具
## 快速查詢
```bash
your-project-specific-command
```
```

---

## 🔄 更新管理

### 手動更新
```bash
# 1. 備份現有設定
cp .claude/skills/project-board-workflow/SKILL.md .claude/skills/project-board-workflow/SKILL.md.backup

# 2. 複製新版本
cp ~/my-claude-skills/skills/project-board-workflow/SKILL.md .claude/skills/project-board-workflow/

# 3. 合併你的自訂設定
# 手動編輯檔案，保留你的自訂部分
```

### 使用符號連結自動更新
```bash
# 如果使用符號連結，skills 會自動同步更新
# 只需重新啟動 Claude Code 載入新版本
```

---

## 📋 安裝檢查清單

安裝完成後，用這個清單確認：

- [ ] Skills 檔案已複製到 `.claude/skills/` 目錄
- [ ] Rules 檔案已複製到 `.cursor/rules/` 目錄
- [ ] 重新啟動了 Claude Code
- [ ] 測試 skill 觸發正常
- [ ] 測試 rule 提醒機制正常
- [ ] 沒有與現有 skills 衝突
- [ ] 功能符合預期需求

---

**提示**: 建議從一個 skill 開始安裝，熟悉後再逐步加入其他 skills。