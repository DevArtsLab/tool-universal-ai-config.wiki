# Migration

`ai-config migrate` moves existing provider configurations into the unified layout. Original files are backed up with a `.backup` extension before any change.

## Detected providers

| Provider   | User config                                       | Project config                                        |
| ---------- | ------------------------------------------------- | ----------------------------------------------------- |
| Devin CLI  | `~/.config/devin/config.json`                     | `.devin/config.json`                                  |
| Windsurf   | `~/.windsurf/config.json`                         | `.windsurf/config.json`                               |
| Claude     | `~/.claude/settings.json`, `~/.claude.json`       | `.claude/settings.json`, `.mcp.json`                  |
| Cursor     | `~/.cursor/settings.json`, `~/.cursor/mcp.json`   | `.cursor/mcp.json`, `.cursor/rules/`                  |
| Codex CLI  | `~/.codex/config.toml` (TOML)                     | `AGENTS.md`                                           |
| Gemini CLI | `~/.gemini/settings.json`                         | `.gemini/settings.json`                               |
| VS Code    | `<user-dir>/mcp.json`                             | `.vscode/mcp.json`, `.github/copilot-instructions.md` |
| Zed        | `~/.config/zed/settings.json` (`context_servers`) | `.zed/settings.json`, `.rules`                        |
| Continue   | `~/.continue/config.yaml` (YAML)                  | `.continue/config.yaml`                               |

JSON, TOML, and YAML configs are all read. Provider-native MCP shapes
(Zed `context_servers`, VS Code `servers`, Continue's list, Codex TOML
tables) are normalized into the unified `mcpServers` format on import,
and translated back on `ai-config sync`.

## Migrate everything

```bash
ai-config migrate
```

Migrates all detected user-level provider configs. Prints what was found and migrated; if nothing is detected it reports that and exits.

## Migrate one provider

```bash
ai-config migrate devin
```

Useful when a bulk migration partially failed or you only use one provider. Unknown provider names exit with an error.

## Migrate a project

```bash
cd your-project
ai-config migrate --project
```

Finds the project root via `.git` or `.ai` and migrates project-level provider configs (`.devin/`, `.windsurf/`, `.claude/` style directories) into `.ai/`.

## Migrate skills from all projects

```bash
ai-config migrate --all-projects
```

Scans all projects and moves their skills into the global `~/.agents/skills` directory so every provider and project can use them.

## After migrating

```bash
ai-config validate   # verify structure and required keys
ai-config status     # see providers, MCP servers, and skills now configured
```

## Rollback

Originals are preserved as `*.backup` files next to the legacy configs. To roll back, restore the backup and remove the migrated entries from `~/.agents/config/config.json` (or run `ai-config init --fresh` to start over entirely).

## For provider authors

To make your provider migratable, register its legacy paths:

```python
from universal_ai_config.migration import ProviderMigrator

ProviderMigrator.LEGACY_PATHS["your-provider"] = {
    "user": "~/.your-provider/config.json",
    "project": ".your-provider/config.json",
}
```

See [[Provider Integration]].
