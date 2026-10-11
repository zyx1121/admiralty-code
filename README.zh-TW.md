<!-- 翻譯自 README.md @ v0.1.0。只翻 "For AI agents" 以上的章節，英文版更新時一起改。 -->

<div align="center">

<h1>admiralty-code</h1>

<p><strong>讓 agent 回報的每一項說法，都標出來源與證據強度。</strong></p>

[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-d97757?style=flat-square)](https://docs.anthropic.com/en/docs/claude-code/plugins)
[![Codex](https://img.shields.io/badge/Codex-plugin-000000?style=flat-square)](https://github.com/openai/codex)
[![Agent Skills](https://img.shields.io/badge/agent-skills-4B5563?style=flat-square)](skills/admiralty-code/SKILL.md)
[![License](https://img.shields.io/github/license/zyx1121/admiralty-code?style=flat-square)](LICENSE)

[English](README.md) | **繁體中文** | [简体中文](README.zh-CN.md)

</div>

Claude Code 裝上這個 plugin 後的真實輸出(2026-10-11)：

```text
> Which Node.js release line is the current Active LTS, and is that line installed on this Mac? Grade the sources. Answer in English, at most 5 lines plus the legend.

Active LTS today is Node.js 24 ("Krypton"), and this Mac has it: v24.14.0.

- Active LTS is line 24, and line 26 is not LTS yet [D1] (nodejs/Release `schedule.json` and nodejs.org `dist/index.json`, both read through WebFetch)
- Line 26 becomes Active LTS on 2026-10-28 [D2] (`schedule.json` through WebFetch)
- v24.14.0 is installed and active through fnm [A2] (`node --version`, `which -a node`)
- Your copy is behind the newest 24.x release, v24.21.0 [D2] (`dist/index.json` through WebFetch)

Grades: letter = source (A seen here, B primary, C secondary, D can distort, E wrong before, F unknown). Digit = confirmation (1 two checks, 2 seen once, 3 inferred, 4 no evidence, 5 contradicted, 6 unchecked).
```

Agent 講猜測和講親眼所見，用的是同一種篤定語氣。裝上這個 skill，每項說法都帶評等，你先查弱的那幾項就好。

## 功能

- **每項說法都評等**：字母評來源，數字評證據。
- **分開看到的與推論的**：`A` 只給 agent 這次 session 親眼看到的東西。
- **抓出無聲的通過**：空輸出或逾時，永遠不算證據。
- **附上下一步**：評等弱的說法，會附上能驗證它的步驟。
- **預載進 subagent**：把 skill 列進 subagent 的 `skills` 欄位。

## 快速開始

Claude Code：

```sh
claude plugin marketplace add zyx1121/admiralty-code
claude plugin install admiralty-code@admiralty-code
```

Codex：

```sh
codex plugin marketplace add zyx1121/admiralty-code --ref main
codex plugin add admiralty-code@admiralty-code
```

說「grade the sources」，或在 Claude Code 輸入 `/admiralty-code`、在 Codex 輸入 `$admiralty-code`。下一份回報的每項說法後面，都會有 `B2` 這樣的評等。Antigravity、Cursor、OpenCode 與其他 skill 宿主，請看 [INSTALL.md](INSTALL.md)。

## 使用方式

字母評來源。字母越後面越弱。

| 評等 | FM 2-22.3 用語 | agent 工作中的來源 |
|---|---|---|
| A | 完全可靠 | agent 這次 session 親眼看到的指令輸出、檔案或回應 |
| B | 通常可靠 | 對應版本的官方文件、鎖定版本的原始碼、使用者給的 log |
| C | 相當可靠 | memory 筆記、repo 文件、issue 討論串 |
| D | 通常不可靠 | LLM 網頁摘要、搜尋片段、訓練資料裡的記憶 |
| E | 不可靠 | 這個主題上曾經出錯的來源 |
| F | 無法判斷 | 不明網站，或來路不明的貼文 |

數字評這項說法。數字越大越弱。

| 評等 | FM 2-22.3 用語 | agent 工作中的判準 |
|---|---|---|
| 1 | 已證實 | 2 個獨立的來源或工具結果一致 |
| 2 | 可能為真 | agent 親眼看到這項說法 1 次 |
| 3 | 或許為真 | agent 推論出這項說法 |
| 4 | 存疑 | 沒有證據支持 |
| 5 | 不太可能 | 其他證據與它矛盾 |
| 6 | 無法判斷 | 沒有人驗證過 |

要把 skill 預載進 Claude Code 的 subagent，加到 agent 的 frontmatter：

```yaml
skills:
  - admiralty-code:admiralty-code
```

評等的 9 條規則在 [SKILL.md](skills/admiralty-code/SKILL.md)。

## 設定

不用設定。請求符合 description 時，agent 就會載入 skill。要讓每份回報都評等，把 [INSTALL.md](INSTALL.md) 的片段加進 agent 指示。

## 運作方式

skill 是 1 個 Markdown 檔，不跑任何程式。你呼叫它，或請求符合 description 時，agent 會讀它。subagent 的 `skills` 列出它時，subagent 啟動就會讀它。

## 其他

給 AI agent 的資訊與開發方式，請看英文版 [README.md](README.md)。A 到 F 與 1 到 6 的定義出自 [美國陸軍 FM 2-22.3](https://irp.fas.org/doddir/army/fm2-22-3.pdf)。英國海軍部(Admiralty)最早用它評海軍情報，NATO 至今沿用([Wikipedia](https://en.wikipedia.org/wiki/Admiralty_code))。

## 授權

[MIT](LICENSE)
