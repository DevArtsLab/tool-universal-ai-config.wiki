# CLI Reference

All commands run through the `ai-config` executable. Running `ai-config` with no command prints the help text.

## `ai-config init [--fresh]`

Initialize the unified configuration structure under `~/.agents/`.

```bash
ai-config init           # create config dirs and default files
ai-config init --fresh   # remove existing config and start over
```

Creates:

- `~/.agents/config/config.json` (default unified config)
- `~/.agents/config/mcp-config.json` (empty MCP server list)
- `~/.agents/config/AGENTS.md` (shared rules file)
- `data/`, `state/`, and `cache/` directories

`--fresh` deletes the entire existing `~/.agents/config` directory first. Use with care.

## `ai-config migrate [provider] [--project] [--all-projects]`

Migrate existing provider configurations into the unified layout.

```bash
ai-config migrate                 # migrate all detected providers
ai-config migrate devin           # migrate one provider
ai-config migrate --project       # migrate the current project's configs
ai-config migrate --all-projects  # scan all projects, move skills to ~/.agents/skills
```

Behavior:

- Without flags: migrates user-level configs for all detected providers (Devin, Windsurf, Claude).
- With a provider name: migrates only that provider. Exits non-zero if the provider is unknown.
- `--project`: finds the project root (via `.git` or `.ai`) and migrates project-level provider configs. Errors if you are not inside a project.
- `--all-projects`: scans all projects and migrates their skills into the global `~/.agents/skills` directory.

Legacy configs are backed up with a `.backup` extension before changes. See [[Migration]].

## `ai-config validate`

Validate the unified configuration setup. Exits non-zero when issues are found.

```bash
ai-config validate
```

Checks:

- `config`, `data`, `state`, and `cache` directories exist
- `config.json` parses and contains `shared`, `providers`, `mcpServers`, and `skills`
- Each configured provider and MCP server is listed
- Skills directory counts `*/SKILL.md` entries
- If inside a project, reports `.ai/config.json` and `.ai/config.local.json` presence

## `ai-config status`

Show current configuration status.

```bash
ai-config status
```

Reports directory locations, whether the unified config exists, configured providers, MCP servers, enabled skills, and project detection.

## `ai-config init-project`

Initialize a `.ai/` directory in the current project.

```bash
cd your-project
ai-config init-project
```

Requires a git repository (finds the root via `.git`). Creates:

- `.ai/config.json` with default permissions and `read_config_from` flags
- `.ai/AGENTS.md` for project rules
- `.ai/skills/` directory
- `.gitignore` entries for `.ai/config.local.json` and `.ai/mcp_config.local.json`

Does nothing if `.ai/` already exists.

## `ai-config get-config <provider>`

Print the effective configuration for a provider as JSON.

```bash
ai-config get-config devin
```

Exits non-zero if the unified config cannot be read.

## `ai-config set-config <provider> <key> <value>`

Set a single configuration value for a provider.

```bash
ai-config set-config devin model your-model-name
ai-config set-config devin theme_mode dark
ai-config set-config devin verbose true
```

`<value>` is parsed as JSON first and falls back to a plain string, so `true`, `42`, `["a"]`, and `{"k":1}` are stored as real JSON types.
