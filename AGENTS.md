# admiralty-code

One agent skill, `skills/admiralty-code/SKILL.md`, that grades the claims in an agent report with the Admiralty Code. Manifests for Claude Code, Codex, Antigravity and other skill hosts sit beside it. Read [README.md](README.md) first.

## Rules

- Do not set `disable-model-invocation`. Subagents cannot preload a skill that sets it.
- Quote the YAML `description` value. It contains a colon.
- Keep `plugin.json`, `.claude-plugin/`, `.codex-plugin/` and `.agents/plugins/` in agreement on the name and the description.
- Keep the A to F and 1 to 6 meanings as US Army FM 2-22.3 defines them. Change only the column for agent work.
- Each rule must stop a claim from reading stronger than its evidence. Do not add style rules.
- Repository documents are English. No em dashes.

## Verify

```sh
claude plugin validate .
```

Then install the plugin from a local path and ask an agent a question that needs a web source. Each claim in the answer must carry a grade such as `B2`.
