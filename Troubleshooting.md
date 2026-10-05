# Troubleshooting

## `ai-config`: command not found

The install puts the binary in a user bin directory that may not be on PATH.

```bash
# Linux/macOS
export PATH="$HOME/.local/bin:$PATH"
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc   # or ~/.bashrc
```

```bash
# Find where pip put it
python -m site --user-base
```

On Windows, add `%USERPROFILE%\AppData\Roaming\Python\Scripts` to PATH.

## Permission errors during install

```bash
# Install to the user directory
pip install --user universal-ai-config

# Or use an isolated environment
pipx install universal-ai-config
```

## Migration problems

```bash
# See what was detected
ai-config status

# Migrate providers one at a time
ai-config migrate devin

# Verify afterwards
ai-config validate
```

Originals are backed up as `*.backup` files. See [[Migration]] for rollback steps.

## Validation failures

`ai-config validate` prints each failing check. Common fixes:

- Missing directories: run `ai-config init`
- Missing keys in `config.json`: add `shared`, `providers`, `context_servers`, `skills` (an empty object/list is fine)
- Invalid JSON: fix the syntax in `~/.agents/config/config.json`

## Project commands fail outside a repo

`init-project` and `migrate --project` require a git repository (they locate the root via `.git` or `.ai`). Initialize git first or run from inside the project.

## Clean reinstall

```bash
# Uninstall (keeps ~/.agents by default; add --remove-config to wipe it)
curl -fsSL https://raw.githubusercontent.com/DevArtsLab/tool-universal-ai-config/main/uninstall.sh | bash

# Reinstall
curl -fsSL https://raw.githubusercontent.com/DevArtsLab/tool-universal-ai-config/main/install.sh | bash
```

## Still stuck

Open an issue: https://github.com/DevArtsLab/tool-universal-ai-config/issues

Include `ai-config status` and `ai-config validate` output plus your OS and Python version.
