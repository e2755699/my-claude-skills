# 🚀 My Claude Skills Collection

> 高品質的 Claude Code Skills 和 Rules 集合

一個精心策劃的 Claude Skills 庫，專注於實用性、可靠性和高品質標準。每個 skill 都經過真實場景測試並達到 90+ 分的評估標準。

---

## 📋 Skills 目錄

### 🏆 專案管理 (Project Management)

#### [project-board-workflow](skills/project-board-workflow/) - 專案看板工作流程 (⭐ 92/100)
- **功能**: 完整的專案任務管理生命週期
- **特色**: 智能觸發、自動文檔同步、防錯設計
- **適用**: 複雜專案的任務管理和進度追蹤
- **配套 Rules**: board-sync, completion-reminder, smart-workflow-trigger

---

## 🏗️ 目錄結構

```
my-claude-skills/
├── README.md                    → 本檔案
├── skills/                      → Claude Skills (.claude/skills/)
│   └── project-board-workflow/
│       └── SKILL.md
├── rules/                       → Cursor Rules (.cursor/rules/)
│   ├── board-sync.mdc
│   ├── completion-reminder.mdc
│   └── smart-workflow-trigger.mdc
├── docs/                        → 使用說明和指南
└── examples/                    → 評估報告和使用範例
    └── project-board-workflow-evaluation.md
```

---

## 🔧 快速安裝

### 安裝單個 Skill

```bash
# 1. 複製 skill 到你的專案
cp ~/my-claude-skills/skills/project-board-workflow/SKILL.md .claude/skills/project-board-workflow/

# 2. 複製相關 rules
cp ~/my-claude-skills/rules/board-sync.mdc .cursor/rules/
cp ~/my-claude-skills/rules/completion-reminder.mdc .cursor/rules/
cp ~/my-claude-skills/rules/smart-workflow-trigger.mdc .cursor/rules/

# 3. 重新啟動 Claude Code 載入新的 skills
```

### 批量安裝

```bash
# 複製整個 skills 目錄
cp -r ~/my-claude-skills/skills/* .claude/skills/
cp -r ~/my-claude-skills/rules/* .cursor/rules/
```

---

## 📊 品質標準

### ✅ 每個 Skill 的品質要求

- **功能完整性**: 涵蓋完整使用流程，不只部分功能
- **智能觸發**: 主動偵測需求，不需要用戶明確要求
- **系統整合**: 與其他 skills 和工具良好協作
- **防錯設計**: 完善的錯誤處理和恢復機制
- **評估分數**: Skill-creator 評估 ≥ 90 分

### 📈 測試驗證

- ✅ **真實場景測試**: 至少3個具體使用情境
- ✅ **觸發準確性**: >95% 正確觸發率
- ✅ **效率提升**: >50% 時間節省 vs 手動操作
- ✅ **用戶體驗**: >4.5/5 滿意度評分

---

## 💡 如何使用

### 使用建議

1. **先看評估報告**: 了解 skill 的能力和限制
2. **完整安裝**: 安裝 skill + 相關 rules 才能發揮最大效果
3. **真實測試**: 在真實場景中測試，確認符合你的需求
4. **漸進採用**: 從一個 skill 開始，熟練後再加入其他

### 自訂調整

每個 skill 都可以根據你的專案需求調整：
- 修改觸發條件
- 調整工作流程步驟
- 整合你的專案特定工具

---

## 🔄 Skills 開發指南

### 新增 Skill 的流程

1. **參考方法論**: 使用 [claude-skill-methodology](https://github.com/user/claude-skill-methodology) 設計
2. **品質評估**: 用 skill-creator 評估達到 90+ 分
3. **真實驗證**: 至少1週的真實使用驗證
4. **文檔完整**: 包含使用說明、評估報告、範例

### 目錄命名規範

```
skills/[category]-[function-name]/
  ├── SKILL.md          → 主要 skill 檔案
  ├── README.md         → 使用說明 (可選)
  └── scripts/          → 支援腳本 (可選)
```

### 品質檢查清單

- [ ] 有3個真實使用場景的測試
- [ ] skill-creator 評估 ≥ 90分
- [ ] 有完整的觸發機制設計
- [ ] 有配套的 rule 檔案 (如需要)
- [ ] 有使用文檔和範例
- [ ] 經過至少1週真實使用驗證

---

## 📈 使用統計

| Skill | 評分 | 類型 | 最後更新 | 狀態 |
|-------|------|------|----------|------|
| project-board-workflow | 92/100 | 專案管理 | 2026-03-08 | ✅ 生產就緒 |

---

## 🤝 貢獻指南

歡迎貢獻高品質的 skills！

### 貢獻流程

1. **Fork 這個 repo**
2. **按照開發指南建立新的 skill**
3. **確保達到品質標準**
4. **提交 Pull Request**

### 貢獻標準

- 遵循品質檢查清單
- 包含完整的測試和文檔
- 提供真實使用場景的驗證
- 不與現有 skills 重複

---

## 📞 支援

- **使用問題**: 查看各 skill 目錄下的說明文檔
- **品質標準**: 參考 [設計方法論](https://github.com/user/claude-skill-methodology)
- **Bug 回報**: 提交 Issue 描述問題和重現步驟

---

**目標**: 建立最高品質的 Claude Skills 生態系統 🎯

每個 skill 都是經過精心設計、充分測試、真實驗證的生產級工具。