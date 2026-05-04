---
name: my-skill-creator
version: 1.0.0
description: 建立具備「高魯棒性」與「動態路徑自適應」能力的次世代 Skill。
tools:
  - name: create_robust_skill
    description: 引導使用者從需求到產出完整符合新範式的 Skill 結構。
---

# My Skill Creator (次世代建立器)

本 Skill 專門用於建立符合「可移植性」與「環境自適應」標準的 AI 工具。

## 🎯 核心原則
1. **動態偵測優先**：產出的 `SKILL.md` 必須包含路徑偵測指令（如 `find`），以「錨定」執行環境。
2. **路徑自適應實作 (語言無關)**：不論你選擇何種程式語言（Python, Node.js, Bash, Go 等），實作工具腳本時**務必包含「偵測腳本本身所在目錄」的邏輯**。嚴禁在腳本內使用寫死的絕對路徑或依賴特定的工作目錄（CWD）。
3. **YAML 規範化**：產出的檔案必須包含標準標頭。

## 📖 使用指南

### ⚠️ 行為規範
當使用者要求建立新 Skill 時，你必須遵循「路徑解耦」原則進行設計。

### 1. 需求訪談
詢問使用者：
- 技能名稱與功能。
- 首選的開發語言（預設為 Python，但支持任何語言）。
- 是否需要外部 API 或參考數據（對應表）。

### 2. 套用自適應範式
- **腳本實作**：你必須在腳本開頭實作路徑定位。
    - *Python 範例*：使用 `os.path.abspath(__file__)`。
    - *Node.js 範例*：使用 `__dirname` 或 `import.meta.url`。
    - *Bash 範例*：使用 `$(dirname "${BASH_SOURCE[0]}")`。
- **指引製作**：參考 `templates/robust_skill_md.md` 的「步驟 0」偵測流程。

### 3. 目錄結構
產出的 Skill 必須遵循此結構：
```text
skill-name/
├── SKILL.md
├── scripts/
│   └── main_script.py
└── references/
    └── data_mapping.md (如有)
```

## 🛠 執行流程
1. **理解意圖**：確認使用場景。
2. **生成檔案**：依序生成 `SKILL.md` 與腳本。
3. **安裝建議**：告知使用者如何將其移動至 `~/.agents/skills/` 並進行測試。

---

## 💻 模板參考路徑
- 腳本模板: `templates/python_adaptive_script.py`
- 指引模板: `templates/robust_skill_md.md`
