---
name: chao-setup
description: 新專案第一次使用 AI 開發，或使用者說「設定這個專案」「整理 CLAUDE.md」「整理 AGENTS.md」「建立驗證方式」「安裝 git 防護」時使用。可以只做其中一項。
---

# chao-setup 專案準備

讓 AI 每次進入專案時，都知道規則、知道怎麼驗證，而且不會自己推送。

全程用繁體中文、白話回覆。使用者只要求其中一項時，只做那一項。

## 先確認使用哪些工具

各工具讀取的位置不同。先看專案已有哪些檔案，無法判斷才問使用者會用哪些工具，**只建立用得到的檔案**。

| 工具 | 專案規則檔 | 專案 skill |
| --- | --- | --- |
| Claude Code | `CLAUDE.md` | `.claude/skills/` |
| Codex | `AGENTS.md` | `.agents/skills/` |
| GitHub Copilot | `AGENTS.md` 或 `CLAUDE.md` | `.claude/skills/` 或 `.agents/skills/` |

同時使用 Claude Code 與 Codex 時，規則只寫在 `AGENTS.md`，`CLAUDE.md` 只放一行 `@AGENTS.md`，避免維護兩份。

以下的「規則檔」與「skill 資料夾」都指這張表的位置。

## 一、整理規則檔

1. 讀專案設定、建置腳本、README 與現有的規則檔，再看幾個有代表性的程式。
2. 把現有規則逐條分類：

| 類型 | 處理方式 |
| --- | --- |
| 程式或設定檔已經看得出來 | 建議刪除 |
| 能用型別、lint 或測試檢查 | 建議改成自動檢查 |
| 需要判斷，或操作、安全上的限制 | 保留，寫短一點 |

3. 規則檔只留每次都需要的內容：專案一句話說明、確切的執行與測試指令、看不出來的慣例、不能做的事、重要文件的位置。
4. 只有特定工作才用到的內容，放進獨立文件或專案 skill，在規則檔留連結。
5. 列出新增、刪除、改成檢查的內容與理由，**使用者同意後才修改**。

改成自動檢查時，先確認它真的會抓到違規的例子，錯誤訊息也要說明正確做法，之後才刪除原本的文字。操作與安全規則在實際檢查生效前不能刪。

不把密碼、個人資料或會很快過期的數字寫進規則檔。

## 二、建立專案的驗證 skill

在 skill 資料夾產生 `verify-<專案名>/SKILL.md`，讓 AI 之後能像使用者一樣操作並留下證據。已有同名 skill 時先讀過再更新。同時使用 Claude Code 與 Codex 時，兩個資料夾各放一份相同的內容，更新時一起改。

1. **從專案找答案**，找不到才問：使用者實際碰到的是網頁、命令列、API 還是函式庫？怎麼啟動？怎麼操作？能看到什麼證據？可以同時開兩份嗎？
2. **先實際啟動一次。** 啟動不了就先解決或回報，不要依照壞掉的狀態寫說明。
3. 寫入以下內容，全部使用真實指令，不留空白：

| 段落 | 內容 |
| --- | --- |
| 啟動 | 確切指令、怎麼確認已可使用、怎麼準備資料、怎麼關閉 |
| 檢查 | 一個只讀的檢查，確認版本、連接埠與登入狀態正確 |
| 操作 | 依使用者真正的路徑操作，不走測試專用的捷徑 |
| 證據 | 要記錄操作與結果，存在哪裡 |
| 清理 | 只關閉自己啟動的程序，不能刪掉證據 |
| 主要功能 | 最重要的 3 到 5 個功能：怎麼進入、怎麼操作、什麼結果才算正確、已知陷阱 |

4. 檔案開頭要有 `name` 與 `description`，寫明適用的專案與時機。
5. **照著寫好的內容從頭執行一次**，至少操作一個功能並清理。沒執行過就只能稱為草稿。

不對正式環境操作。不把真實密碼寫進去，改寫取得方式。

## 三、安裝 git 防護（選用）

擋下 AI 執行的 `git push`，以及會丟失工作的 git 指令。這會影響之後的工作方式，**先詢問使用者要不要安裝，以及裝在哪裡**：

| 範圍 | 工具 | 腳本 | 設定檔 |
| --- | --- | --- | --- |
| 只有這個專案（雲端環境請選這個，並提交這些檔案） | Claude Code、Copilot CLI（共用） | `.claude/hooks/block-dangerous-git.sh` | `.claude/settings.json` |
| | Codex | `.codex/hooks/block-dangerous-git.sh` | `.codex/hooks.json` |
| 這台電腦的所有專案 | Claude Code | `~/.claude/hooks/block-dangerous-git.sh` | `~/.claude/settings.json` |
| | Codex | `~/.codex/hooks/block-dangerous-git.sh` | `~/.codex/hooks.json` |
| | Copilot CLI | `~/.copilot/hooks/block-dangerous-git.sh` | `~/.copilot/hooks/block-dangerous-git.json` |

每個工具用的腳本內容都相同。

### 安裝步驟

1. 確認有 `jq`。沒有就先請使用者同意安裝，因為腳本找不到 `jq` 時會擋下**所有** Bash 指令。
2. 用寫檔工具建立腳本，內容如下，再執行 `chmod +x`。已有同名檔案時先比較差異。

```bash
#!/bin/bash
# 擋下 AI 執行的 git push 與會丟失工作的 git 指令；無法檢查時一律擋下
if ! command -v jq >/dev/null 2>&1; then
  echo "BLOCKED: 找不到 jq，無法檢查指令。請先安裝 jq。" >&2; exit 2
fi
COMMAND=$(jq -r '.tool_input.command // empty') || { echo "BLOCKED: 無法讀取指令。" >&2; exit 2; }
S='[[:space:]]+'
G="git(${S}-[^[:space:]]+(${S}[^-[:space:]][^[:space:]]*)?)*${S}"
E='([[:space:];&|)`]|$)'
PATTERNS=(
  "${G}push${E}"
  "${G}reset${S}(.*${S})?--hard"
  "${G}clean${S}(.*${S})?(-[a-zA-Z]*f|--force)"
  "${G}branch${S}(.*${S})?-[a-zA-Z]*D"
  "${G}(checkout|restore)${S}(.*${S})?\.${E}"
  "sh${S}-[a-z]*c${S}.*${G}push"
)
for p in "${PATTERNS[@]}"; do
  if grep -qE -- "$p" <<<"$COMMAND"; then
    echo "BLOCKED: 使用者不允許 AI 執行這類 git 指令：$COMMAND" >&2; exit 2
  fi
done
exit 0
```

3. **加入設定之前**，先直接測試腳本。把測試寫成檔案再執行：

| 指令 | 預期結束代碼 |
| --- | --- |
| `git push origin main` | 2 |
| `git -C repo push` | 2 |
| ``echo `git push` `` | 2 |
| `git reset --hard` | 2 |
| `git status` | 0 |
| `git commit -m "explain git push"` | 0 |

測試方式是把 `{"tool_input":{"command":"要測的指令"}}` 用標準輸入傳給腳本。**這只會檢查文字，不會真的執行 git 指令。**

4. 讀取現有設定檔，把下列內容**合併**進去，保留其他設定與 hooks。改完確認 JSON 格式正確。

**Claude Code（專案內的 Copilot CLI 也會讀取）**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

裝在所有專案時，`command` 改為 `~/.claude/hooks/block-dangerous-git.sh`。

**Codex**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^Bash$",
        "hooks": [
          {
            "type": "command",
            "command": "\"$(git rev-parse --show-toplevel)/.codex/hooks/block-dangerous-git.sh\""
          }
        ]
      }
    ]
  }
}
```

裝在所有專案時，`command` 改為 `~/.codex/hooks/block-dangerous-git.sh`。

**Copilot CLI，裝在所有專案時**（事件名稱的大小寫不能改，否則腳本讀不到指令）

```json
{
  "version": 1,
  "hooks": {
    "PreToolUse": [
      {
        "type": "command",
        "bash": "~/.copilot/hooks/block-dangerous-git.sh",
        "timeoutSec": 10
      }
    ]
  }
}
```

5. **請使用者完成信任，否則防護不會執行：**
   - Codex：信任這個專案，再輸入 `/hooks` 檢查並信任這個 hook。腳本設定改過後要重新信任。
   - Copilot CLI：啟動時選擇信任這個資料夾。
6. 在每個安裝的工具中各自確認真的生效：執行 `git push --dry-run`，應該被擋下（Claude Code 與 Codex 顯示 `BLOCKED`，Copilot CLI 顯示 `Denied by preToolUse hook`）；它即使沒被擋下也不會真的推送。再執行 `git status`，應該正常。沒有生效時，請使用者重新啟動該工具再測。

### 要告訴使用者的限制

- 只對有安裝並完成信任的工具有效，使用者自己在終端機執行的指令不受影響。
- 它比對指令文字，擋不住寫在其他腳本裡的推送，不能取代 GitHub 的分支保護。
- VS Code 裡的 Copilot 與雲端版 Copilot 沒有驗證過，不能假設有效。
- 要移除時，刪除設定檔中的這一段與腳本。

不可為了完成工作而自行停用或繞過防護。

## 結束

列出改了哪些檔案、測試結果、使用者要做的事。使用者同意才 commit。

## 來源

改寫自：addyosmani/agent-skills（context-engineering）、cursor/plugins 的 pstack（no-prose、create-verification-skill）、mattpocock/skills（git-guardrails-claude-code，腳本已修補），皆為 MIT。
MIT 著作權：© 2026 Matt Pocock、© 2025 Addy Osmani、© 2026 Lauren Tan。
