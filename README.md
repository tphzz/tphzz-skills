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

Copy any skill directory under `skills/` into your agent's skills directory (for example `~/.agents/skills/`, `~/.gemini/config/skills/`, or `~/.claude/skills/`):

```bash
git clone https://github.com/tphzz/tphzz-skills.git
cp -r tphzz-skills/skills/ptx-assistant ~/.agents/skills/ptx-assistant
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
