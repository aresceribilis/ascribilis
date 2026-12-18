# ascribilis

An outer harness for Claude Code: each change ascribed to a reason recorded in the repo, enforced by hooks.

ascribilis (short: ascr) is a Claude Code plugin. It keeps the agent's reasons, facts, open questions, work state and plan in records in your repository, outside the context window. Hooks hold the agent to that process in code, not in prose. A guard explains a risky command before it runs.

This repository holds the releases only. The source is not public.

## Download

The latest plugin zip, no login needed:

https://github.com/aresceribilis/ascribilis/releases/latest/download/ascribilis-plugin.zip

Each release also has its own address: `releases/download/<tag>/ascribilis-plugin.zip`.

## Install

- **claude.ai (Claude Code on the web, chat):** Customize → Plugins → Upload plugin, and pick `ascribilis-plugin.zip`. Start a new session.
- **Claude Code CLI:** unzip the file to a folder, then start Claude Code with `claude --plugin-dir <that folder>`.

## The name keel

The product was named keel before. Until the next rename release, inside Claude Code it still shows as **keel**: the plugin id is `keel`, the skills are `keel:*`, and the tools are `mcp__keel__*`. The rename release changes the plugin id. Then remove the keel plugin and install the new zip.

## License

MIT, see [LICENSE](LICENSE).
