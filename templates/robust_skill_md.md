---
name: {{skill_name}}
version: 1.0.0
description: {{skill_description}}
tools:
  - name: {{main_tool_name}}
    description: {{main_tool_description}}
---

# {{skill_display_name}}

{{skill_long_description}}

## 📖 使用指南

### ⚠️ 重要：行為規範 (環境偵測)
本 Skill 具備高度可移植性。在執行任何任務前，你**必須**先執行以下「偵測與錨定」步驟，嚴禁憑記憶編造路徑或數據。

1. **步驟 0：偵測 Skill 實際位置**
   執行此指令以找到 Skill 根目錄，並將結果記為 `[SKILL_ROOT]`：
   ```bash
   find . ~ -maxdepth 4 -name "{{skill_name}}" -type d 2>/dev/null | head -n 1
   ```

2. **步驟 1：讀取參考數據 (如有)**
   使用偵測到的路徑讀取相關文件：
   ```bash
   cat [SKILL_ROOT]/references/{{example_reference_file}}
   ```

3. **步驟 2：執行核心工具**
   使用偵測到的腳本路徑進行呼叫：
   ```bash
   python3 [SKILL_ROOT]/scripts/{{main_script_name}}.py --key <KEY> [其他參數]
   ```

## 🛠 參數說明
- `參數1`: 說明...
- `參數2`: 說明...

## 💻 快速範例
```bash
# 假設偵測到路徑為 ~/.agents/skills/{{skill_name}}
python3 ~/.agents/skills/{{skill_name}}/scripts/{{main_script_name}}.py --example "value"
```
