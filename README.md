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

### Installing `ptxlib` (for `ptx-assistant`)

```bash
# Install into your environment (no git required)
pip install "ptxlib @ https://github.com/tphzz/ptxlib/archive/refs/tags/v0.1.0.zip"

# Or run ephemerally with uvx (zero setup)
uvx --from "https://github.com/tphzz/ptxlib/archive/refs/tags/v0.1.0.zip" ptxlib --help
```

## License

MIT — see [LICENSE](./LICENSE).
