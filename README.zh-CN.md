<!-- 翻译自 README.md @ v0.1.0。只翻译 "For AI agents" 以上的章节，英文版更新时一起改。 -->

<div align="center">

<h1>admiralty-code</h1>

<p><strong>让 agent 汇报的每一条说法，都标出来源与证据强度。</strong></p>

[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-d97757?style=flat-square)](https://docs.anthropic.com/en/docs/claude-code/plugins)
[![Codex](https://img.shields.io/badge/Codex-plugin-000000?style=flat-square)](https://github.com/openai/codex)
[![Agent Skills](https://img.shields.io/badge/agent-skills-4B5563?style=flat-square)](skills/admiralty-code/SKILL.md)
[![License](https://img.shields.io/github/license/zyx1121/admiralty-code?style=flat-square)](LICENSE)

[English](README.md) | [繁體中文](README.zh-TW.md) | **简体中文**

</div>

Claude Code 装上这个 plugin 后的真实输出(2026-10-11)：

```text
> Which Node.js release line is the current Active LTS, and is that line installed on this Mac? Grade the sources. Answer in English, at most 5 lines plus the legend.

Active LTS today is Node.js 24 ("Krypton"), and this Mac has it: v24.14.0.

- Active LTS is line 24, and line 26 is not LTS yet [D1] (nodejs/Release `schedule.json` and nodejs.org `dist/index.json`, both read through WebFetch)
- Line 26 becomes Active LTS on 2026-10-28 [D2] (`schedule.json` through WebFetch)
- v24.14.0 is installed and active through fnm [A2] (`node --version`, `which -a node`)
- Your copy is behind the newest 24.x release, v24.21.0 [D2] (`dist/index.json` through WebFetch)

Grades: letter = source (A seen here, B primary, C secondary, D can distort, E wrong before, F unknown). Digit = confirmation (1 two checks, 2 seen once, 3 inferred, 4 no evidence, 5 contradicted, 6 unchecked).
```

Agent 讲猜测和讲亲眼所见，用的是同一种笃定语气。装上这个 skill，每条说法都带评级，你先查弱的那几条就好。

## 功能

- **每条说法都评级**：字母评来源，数字评证据。
- **分开看到的与推断的**：`A` 只给 agent 这次 session 亲眼看到的东西。
- **抓出无声的通过**：空输出或超时，永远不算证据。
- **附上下一步**：评级弱的说法，会附上能验证它的步骤。
- **预加载进 subagent**：把 skill 列进 subagent 的 `skills` 字段。

## 快速开始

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

说「grade the sources」，或在 Claude Code 输入 `/admiralty-code`、在 Codex 输入 `$admiralty-code`。下一份汇报的每条说法后面，都会有 `B2` 这样的评级。Antigravity、Cursor、OpenCode 与其他 skill 宿主，请看 [INSTALL.md](INSTALL.md)。

## 使用方式

字母评来源。字母越靠后越弱。

| 评级 | FM 2-22.3 用语 | agent 工作中的来源 |
|---|---|---|
| A | 完全可靠 | agent 这次 session 亲眼看到的命令输出、文件或响应 |
| B | 通常可靠 | 对应版本的官方文档、锁定版本的源代码、用户给的 log |
| C | 比较可靠 | memory 笔记、repo 文档、issue 讨论帖 |
| D | 通常不可靠 | LLM 网页摘要、搜索片段、训练数据里的记忆 |
| E | 不可靠 | 这个主题上曾经出错的来源 |
| F | 无法判断 | 不明网站，或来路不明的帖子 |

数字评这条说法。数字越大越弱。

| 评级 | FM 2-22.3 用语 | agent 工作中的标准 |
|---|---|---|
| 1 | 已证实 | 2 个独立的来源或工具结果一致 |
| 2 | 可能为真 | agent 亲眼看到这条说法 1 次 |
| 3 | 或许为真 | agent 推断出这条说法 |
| 4 | 存疑 | 没有证据支持 |
| 5 | 不太可能 | 其他证据与它矛盾 |
| 6 | 无法判断 | 没有人验证过 |

要把 skill 预加载进 Claude Code 的 subagent，加到 agent 的 frontmatter：

```yaml
skills:
  - admiralty-code:admiralty-code
```

评级的 9 条规则在 [SKILL.md](skills/admiralty-code/SKILL.md)。

## 配置

不用配置。请求符合 description 时，agent 就会加载 skill。要让每份汇报都评级，把 [INSTALL.md](INSTALL.md) 的片段加进 agent 指令。

## 工作原理

skill 是 1 个 Markdown 文件，不运行任何程序。你调用它，或请求符合 description 时，agent 会读它。subagent 的 `skills` 列出它时，subagent 启动就会读它。

## 其他

给 AI agent 的信息与开发方式，请看英文版 [README.md](README.md)。A 到 F 与 1 到 6 的定义出自 [美国陆军 FM 2-22.3](https://irp.fas.org/doddir/army/fm2-22-3.pdf)。英国海军部(Admiralty)最早用它评估海军情报，NATO 至今沿用([Wikipedia](https://en.wikipedia.org/wiki/Admiralty_code))。

## 许可证

[MIT](LICENSE)
