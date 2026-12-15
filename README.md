# tphzz-skills

A collection of portable AI coding-agent skills following the [Agent Skills](https://agentskills.io) format.

## Available Skills

| Skill | Description | Dependencies |
| --- | --- | --- |
| [`ptx-assistant`](./skills/ptx-assistant/SKILL.md) | Inspect, visualize interactive HTML signal flow graphs, decode embedded AAX plugin states, diff revisions, relink/synthesize placeholder audio, review session/template architecture, and safely patch Pro Tools `.ptx` / `.ptxt` (plus legacy `.pts` / `.ptf`) files offline. | [`ptxlib`](https://github.com/tphzz/ptxlib) `>= 0.3.0` (Python >= 3.11, zero third-party deps) |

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

### Installing `ptxlib` (Prerequisite for `ptx-assistant`)

> **Note:** `npx skills add` installs only the skill files (`SKILL.md` and `references/`) — it does **not** install Python packages. For security, `ptx-assistant` never auto-downloads or installs packages on your behalf; install `ptxlib` once yourself beforehand.

`ptxlib` requires Python >= 3.11 and has zero third-party dependencies (and needs no `git` when installed from a release archive):

```bash
# Using uv (isolated global CLI, recommended)
uv tool install "ptxlib @ https://github.com/tphzz/ptxlib/archive/refs/tags/v0.3.1.zip"

# Using pipx (isolated global CLI)
pipx install "https://github.com/tphzz/ptxlib/archive/refs/tags/v0.3.1.zip"

# Using plain pip (into active env, or add --user)
pip install --user "ptxlib @ https://github.com/tphzz/ptxlib/archive/refs/tags/v0.3.1.zip"
```

*(If `uv` notes that its tool bin directory is not on your `PATH`, run `uv tool update-shell` once and reopen your terminal.)*

Once installed, `ptxlib` works **100% offline**, including inside network-restricted agent sandboxes (such as Codex's default sandbox), and is directly available as `ptxlib` in any terminal.

## License

MIT — see [LICENSE](./LICENSE).
