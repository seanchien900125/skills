# 軟體開發 skills

九個繁體中文的 skills，可用在 Claude Code、Codex 與 GitHub Copilot。平常依序使用前四個。

| Skill | 什麼時候用 |
| --- | --- |
| [chao-plan](skills/chao-plan/SKILL.md) | 規劃新功能或改變行為 |
| [chao-implement](skills/chao-implement/SKILL.md) | 照核准的計畫實作 |
| [chao-review](skills/chao-review/SKILL.md) | 審查改動 |
| [chao-ship](skills/chao-ship/SKILL.md) | 整理 commit 與 PR |
| [chao-debug](skills/chao-debug/SKILL.md) | 除錯或處理變慢 |
| [chao-setup](skills/chao-setup/SKILL.md) | 專案準備與 git 防護 |
| [chao-improve](skills/chao-improve/SKILL.md) | 定期健檢 |
| [chao-handoff](skills/chao-handoff/SKILL.md) | 換新對話時交接 |
| [chao-learn](skills/chao-learn/SKILL.md) | 記錄 AI 犯的錯並防止再犯 |

## 安裝

這個 repo 本身就是 plugin marketplace，名稱是 `chao-skills`，裡面有一個 plugin `seanchien900125`，包含全部九個 skills。在終端機執行你使用的工具那一段：

**Claude Code**

```bash
claude plugin marketplace add seanchien900125/skills
claude plugin install seanchien900125@chao-skills
```

**Codex**

```bash
codex plugin marketplace add seanchien900125/skills
codex plugin add seanchien900125@chao-skills
```

Codex CLI 0.176.0 起，預設不把 skill 的描述提供給 AI，所以較難依對話自動選用。請直接輸入 skill 名稱，或在 `~/.codex/config.toml` 加入：

```toml
[features]
omit_skill_descriptions = false
```

**GitHub Copilot CLI**

```bash
copilot plugin marketplace add seanchien900125/skills
copilot plugin install seanchien900125@chao-skills
```

**VS Code 的 GitHub Copilot**（依官方文件整理，尚未實測）：在 `settings.json` 加入下列設定，再到擴充功能搜尋 `@agentPlugins` 安裝 `seanchien900125`。

```json
"chat.plugins.marketplaces": ["seanchien900125/skills"]
```

## 使用

用一般的話描述需求，AI 會自行選用；也可以直接指定：

| 工具 | 直接指定的寫法 |
| --- | --- |
| Claude Code | `/seanchien900125:chao-plan` |
| Codex | `$seanchien900125:chao-plan` |
| GitHub Copilot CLI | `/chao-plan` |

`chao-setup` 的 git 防護在 Codex 與 Copilot CLI 要先由使用者信任才會生效，步驟寫在該 skill 中。

## 更新

| 工具 | 指令 |
| --- | --- |
| Claude Code | `claude plugin marketplace update chao-skills`，再執行 `claude plugin update seanchien900125@chao-skills` |
| Codex | `codex plugin marketplace upgrade chao-skills`，再執行 `codex plugin add seanchien900125@chao-skills` |
| GitHub Copilot CLI | `copilot plugin marketplace update chao-skills`，再執行 `copilot plugin update seanchien900125@chao-skills` |

## 維護

三個工具共用 `skills/` 裡的同一份檔案，只有設定檔不同：

| 檔案 | 誰讀取 |
| --- | --- |
| `.claude-plugin/marketplace.json`、`.claude-plugin/plugin.json` | Claude Code、GitHub Copilot |
| `.agents/plugins/marketplace.json`、`.codex-plugin/plugin.json` | Codex |

修改 skill 後，把兩份 `plugin.json` 的 `version` 一起調高，已安裝的人才會收到更新。

## 來源與授權

內容改寫自以下專案，各 skill 結尾列出採用的部分，授權原文在 [licenses](licenses/)。

- MIT：obra/superpowers、mattpocock/skills、addyosmani/agent-skills、cursor/plugins 的 pstack、DietrichGebert/ponytail
- Apache 2.0（內容已修改）：google/elephant-goldfish-model，用於 chao-plan 與 chao-improve
