# tphzz-skills

A collection of portable AI coding-agent skills following the [Agent Skills](https://agentskills.io) format.

## Available Skills

| Skill | Description | Dependencies |
| --- | --- | --- |
| [`ptx-assistant`](./skills/ptx-assistant/SKILL.md) | Inspect, visualize routing graphs, decode embedded AAX plugin states, diff revisions, review session/template architecture, and safely patch Pro Tools `.ptx` / `.ptxt` files offline. | [`ptxlib`](https://github.com/tphzz/ptxlib) (Python >= 3.11, zero third-party deps) |

## Installation

### Using `skills` CLI (recommended)

```bash
npx skills add tphzz/tphzz-skills
```

### Manual Installation

Copy any skill directory under `skills/` into your agent's global (or project-local) skills directory:

| Agent | Global Path | Project Path |
| --- | --- | --- |
| **Codex** | `~/.agents/skills/` | `.agents/skills/` |
| **OpenCode** | `~/.agents/skills/` or `~/.config/opencode/skills/` | `.agents/skills/` or `.opencode/skills/` |
| **Antigravity** | `~/.agents/skills/` or `~/.gemini/config/skills/` | `.agents/skills/` |
| **Claude Code** | `~/.claude/skills/` | `.claude/skills/` |

```bash
git clone https://github.com/tphzz/tphzz-skills.git
cp -r tphzz-skills/skills/ptx-assistant ~/.agents/skills/ptx-assistant
# For Claude Code:
cp -r tphzz-skills/skills/ptx-assistant ~/.claude/skills/ptx-assistant
```

### Installing `ptxlib` (Dependency for `ptx-assistant`)

> **Note:** `npx skills add` only installs the skill files (`SKILL.md` and `references/`) — it does **not** install Python packages.

`ptx-assistant` relies on [`ptxlib`](https://github.com/tphzz/ptxlib) (Python >= 3.11, zero third-party dependencies, no `git` required). You have two options:

1. **Install once globally (recommended):** Works offline, works inside network-restricted agent sandboxes (e.g. Codex's default sandbox), requires no `uvx` network fetch at runtime, and makes the `ptxlib` CLI available in any terminal:

   ```bash
   # Using uv (isolated global CLI, recommended)
   uv tool install "ptxlib @ https://github.com/tphzz/ptxlib/archive/refs/tags/v0.1.0.zip"

   # Using pipx (isolated global CLI)
   pipx install "https://github.com/tphzz/ptxlib/archive/refs/tags/v0.1.0.zip"

   # Using plain pip (into active env, or add --user)
   pip install --user "ptxlib @ https://github.com/tphzz/ptxlib/archive/refs/tags/v0.1.0.zip"
   ```

   *(If `uv` notes that its tool bin directory is not on your `PATH`, run `uv tool update-shell` once and reopen your terminal.)*

2. **Zero-install on demand via `uvx` (online agents with `uv`):** If you skip pre-installation, `ptx-assistant` automatically falls back to ephemeral execution whenever `uv` and network access are available:

   ```bash
   uvx --from "https://github.com/tphzz/ptxlib/archive/refs/tags/v0.1.0.zip" ptxlib --help
   ```

## License

MIT — see [LICENSE](./LICENSE).
