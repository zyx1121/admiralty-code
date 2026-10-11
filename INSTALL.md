# Install admiralty-code

One skill. Claude Code, Codex, Antigravity, and any harness that reads agent skills.

<details>
<summary><strong>Claude Code</strong></summary>

### Install

```bash
claude plugin marketplace add zyx1121/admiralty-code
claude plugin install admiralty-code@admiralty-code
```

Type `/admiralty-code`.

### Verify

```bash
claude plugin list
```

### Update

```bash
claude plugin marketplace update admiralty-code
```

### Uninstall

```bash
claude plugin uninstall admiralty-code
claude plugin marketplace remove admiralty-code
```

Or keep it installed and turn it off: `claude plugin disable admiralty-code`.

### Always-on (optional)

Import the full skill into `~/.claude/CLAUDE.md`. Claude Code loads the file at the start of every session:

```markdown
## Reports

Grade each claim that I will act on with these rules:

@~/.claude/plugins/marketplaces/admiralty-code/skills/admiralty-code/SKILL.md
```

The import reads the marketplace clone. Run `claude plugin marketplace update admiralty-code` to get new rules.

</details>

<details>
<summary><strong>Codex</strong></summary>

### Install

```bash
codex plugin marketplace add zyx1121/admiralty-code --ref main
codex plugin add admiralty-code@admiralty-code
```

Type `$admiralty-code`.

### Verify

```bash
codex plugin list
```

### Update

```bash
codex plugin marketplace upgrade admiralty-code
codex plugin remove admiralty-code
codex plugin add admiralty-code@admiralty-code
```

### Uninstall

```bash
codex plugin remove admiralty-code
codex plugin marketplace remove admiralty-code
```

### Always-on (optional)

Add to `~/.codex/AGENTS.md`:

```markdown
## Reports

Grade each claim that I will act on with the `admiralty-code` skill: a letter for the source (A to F) and a digit for the proof (1 to 6).
```

</details>

<details>
<summary><strong>Antigravity (<code>agy</code>)</strong></summary>

### Install

```bash
agy plugin install https://github.com/zyx1121/admiralty-code
```

### Verify

```bash
agy plugin list
```

### Update

```bash
agy plugin uninstall admiralty-code
agy plugin install https://github.com/zyx1121/admiralty-code
```

### Uninstall

```bash
agy plugin uninstall admiralty-code
```

Or keep it installed and turn it off: `agy plugin disable admiralty-code`.

### Always-on (optional)

Add to `~/.gemini/GEMINI.md`:

```markdown
## Reports

Grade each claim that I will act on with the `admiralty-code` skill: a letter for the source (A to F) and a digit for the proof (1 to 6).
```

</details>

<details>
<summary><strong>Cursor, OpenCode, Amp, Pi, and any other agent-skills harness</strong></summary>

Works with any harness that reads agent skills. Swap `-a <agent>` for yours.

### Install

```bash
npx skills add zyx1121/admiralty-code                  # this workspace
npx skills add zyx1121/admiralty-code -g               # all projects
npx skills add zyx1121/admiralty-code -a cursor -y     # one agent only
npx skills add zyx1121/admiralty-code -a opencode -y
```

New agent chat, type `/admiralty-code`.

Without the CLI, copy the skill folder into whatever path your agent scans:

```bash
git clone https://github.com/zyx1121/admiralty-code
mkdir -p ~/.cursor/skills     # Cursor. Use .agents/skills for OpenCode, or your agent's own path
cp -R admiralty-code/skills/admiralty-code ~/.cursor/skills/
```

### Verify

```bash
npx skills list
npx skills ls -g    # if installed globally
```

### Update

```bash
npx skills update admiralty-code
npx skills update -g    # if installed globally
```

### Uninstall

```bash
npx skills remove admiralty-code
npx skills remove admiralty-code -g    # if installed globally
```

### Always-on (optional)

Paste this into your agent's persistent rules file. Cursor: **Settings → Rules → User Rules**, or a project rule under `.cursor/rules/` with `alwaysApply: true`. OpenCode: `~/.config/opencode/AGENTS.md`.

```markdown
## Reports

Grade each claim that I will act on with the `admiralty-code` skill: a letter for the source (A to F) and a digit for the proof (1 to 6).
```

</details>

## How activation works

1. **Installed.** The agent sees the skill description. It loads the skill when a request matches, for example "grade the sources" or "how sure are you".
2. **You type `/admiralty-code`.** The skill loads for that session.
3. **A subagent lists the skill.** Claude Code puts the full skill in the subagent context at start. Add `admiralty-code:admiralty-code` to the `skills` list in the subagent frontmatter.
4. **You add the always-on config above.** Every report in every session uses the grades.

## Troubleshooting

**`/admiralty-code` not in autocomplete.** Restart the agent. The plugin index is read at startup.

**`claude plugin marketplace add` fails.** Use the `owner/repo` form. A local path must point at the repo root, not `.claude-plugin/`.

**Installed but reports have no grades.** Type `/admiralty-code`, or add the always-on config. A plain question does not always match the description.

**A subagent reports with no grades.** Start a new session, then run `/debug`. A warning about a skipped skill means the name in `skills` did not resolve. Built-in agents such as `Explore` do not preload skills.

**Want different rules.** Fork, edit `skills/admiralty-code/SKILL.md`, install your fork: `claude plugin marketplace add <your-username>/admiralty-code`.

**Skill missing after `npx skills add`.** Start a new agent chat. Skills are indexed at session start. Verify that the folder landed where your agent scans (`~/.cursor/skills/` for Cursor, `.agents/skills/` for OpenCode) and that the frontmatter `name` matches the folder name.
