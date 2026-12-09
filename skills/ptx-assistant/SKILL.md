---
name: ptx-assistant
description: "Pro Tools .ptx/.ptxt session and template assistant powered by ptxlib (zero-dependency pure Python). Inspect sessions and templates, visualize interactive routing graphs, decode embedded AAX plugin states, compare revisions, advise on mixing/mastering/recording template architecture, and apply safe immutable-source offline patches. Use whenever the user asks to inspect, critique, reorganize, extend, diff, plot, audit, or modify Pro Tools .ptx or .ptxt files, inspect AAX plugin presets/defaults, or derive new template variants."
license: MIT
compatibility: "Requires Python >= 3.11 and ptxlib (https://github.com/tphzz/ptxlib). Works offline with zero third-party Python dependencies."
---

# PTX Assistant

Offline Pro Tools `.ptx` / `.ptxt` session analysis, routing visualization, AAX plugin state inspection, pro-audio architecture advisory, and safe immutable-source patching powered by [`ptxlib`](https://github.com/tphzz/ptxlib).

Resolve `references/` paths relative to the directory containing this `SKILL.md`.

## Binding Guardrails

1. **Immutable Source Files:** **Never** overwrite or modify an existing `.ptx` / `.ptxt` file in place. Every offline write must target a new suffixed file (`<stem>_<slug>.ptx`), verify unchanged source SHA-256, confirm `0x0002` offset-directory integrity and zero newly introduced parse warnings, and state the exact new output filename clearly to the user.
2. **Ground Truth Before Advice:** Users regularly edit sessions in Pro Tools between turns. Before advising or patching, check `.ptx` file timestamps/paths, verify which revision is latest, and re-run inspection if the file changed. Never guess track routing, send assignments, or plugin states from memory.
3. **Advisory-First, Audit-On-Demand:** Act primarily as a collaborative Pro Tools & pro-audio engineering assistant. Distinguish **definite structural/routing bugs** from **intentional mixing or workflow preferences**, and ask before assuming an unusual choice is a mistake. Run strict rule checklists or exhaustive audits only when the user explicitly requests an audit.
4. **Pro Tools Verification:** Offline patches are verified structurally (`0x0002` directory + round-trip parse + semantic diff), but always invite the user to open and confirm derived `.ptx` files in Pro Tools before promoting them as production milestones.

## Running `ptxlib`

`ptxlib` is a pure-Python standard-library package (`requires-python >= 3.11`, zero third-party dependencies). Use whichever invocation matches the user's environment:

```bash
# Option A: Already installed in the active environment
ptxlib --help

# Option B: Install once via pip (plain HTTPS archive, no git required)
pip install "ptxlib @ https://github.com/tphzz/ptxlib/archive/refs/tags/v0.1.0.zip"

# Option C: Zero-install ephemeral run via uvx (works from any folder)
uvx --from "https://github.com/tphzz/ptxlib/archive/refs/tags/v0.1.0.zip" ptxlib --help
```

For scripting directly in Python with `uv`:

```bash
uv run --no-project --with "ptxlib @ https://github.com/tphzz/ptxlib/archive/refs/tags/v0.1.0.zip" python -c "import ptxlib; print(ptxlib.__version__)"
```

## Command Cheatsheet

```bash
# 1. Session metadata, track/bus/insert/send counts & 0x0002 structural integrity
ptxlib info <session>.ptx
ptxlib info <session>.ptx --json

# 2. Deterministic offline routing graph (interactive HTML, Mermaid, GraphML, or JSON)
ptxlib graph <session>.ptx --format html -o routing.html
ptxlib graph <session>.ptx --format mermaid --no-sends -o routing_main.mmd
ptxlib graph <session>.ptx --format graphml -o routing.graphml
ptxlib graph <session>.ptx --format json --focus "MIX BUS" -o mix_focus.json

# 3. Inspect decoded embedded AAX plugin states & identical-state clusters
ptxlib plugins <session>.ptx
ptxlib plugins <session>.ptx --plugin "Pro-Q 4" --diffs-only
ptxlib plugins <session>.ptx --json

# 4. Semantic + multi-subchunk plugin state-hash + top-level chunk diff
ptxlib diff <base>.ptx <candidate>.ptx
ptxlib diff <base>.ptx <candidate>.ptx --json

# 5. Safe immutable-source offline patch (creates <stem>_<suffix>.ptx)
ptxlib patch <source>.ptx <recipe>.json
ptxlib patch <source>.ptx <recipe>.json --suffix add-vcas
```

- **Declarative Recipe Schema, Python API & Plugin Decoder Extensions:** [references/recipe-schema.md](./references/recipe-schema.md)

## Standard Workflows

### A. Session & Template Inspection / Architecture Review
1. Confirm the latest target `.ptx` / `.ptxt` file and run `ptxlib info`, `ptxlib graph` (HTML or Mermaid as appropriate), and `ptxlib plugins` to establish fresh ground truth.
2. When reviewing a mixing, mastering, recording, or post-production template, evaluate through practical engineering lenses:
   - **Signal flow & gain staging:** Track → folder/sub-bus → stem/parallel bus → mix bus → hardware output/master separation, Solo Safe continuity on aux/FX/sub-bus paths, stereo pan symmetry, and unused/orphan buses.
   - **VCA & group control:** Consistent VCA coverage, zero unintended double-nested VCA scaling paths, Edit/Mix group mirror parity, and clear naming.
   - **Sends, FX & sidechains:** Consistent send-slot layout, valid send-to-receiver pairing (no dead sends or accidental sidechain feeds), delay/reverb cross-feeding, and redundant filtering traps.
   - **Plugin states & idle hygiene:** Inactive/unbypassed template defaults (avoiding idle CPU/ADC overhead), stray non-zero trims, accidental pre-loaded EQ cuts/boosts, bus compressor sidechain HPF/oversampling settings, and instance naming consistency.
   - **Media & integrity (for sessions with audio):** Check `audit_session(sess)` for missing/broken references, sample rate/bit depth consistency, and `0x0002` offset-directory validity.
3. Present clear, prioritized findings separating definite bugs from intentional workflow choices.

### B. Safe Offline Patching & Batch Modification
1. Confirm the exact edits with the user and consult [references/recipe-schema.md](./references/recipe-schema.md) when authoring a declarative JSON recipe.
2. Save a clean, reproducible recipe JSON file and execute `ptxlib patch <source>.ptx <recipe>.json`.
   - For advanced programmatic transformations not covered by JSON recipes (such as custom clip/MIDI/automation/session-setting edits or bulk procedural derivation), use `PtxSession.open()` / `sess.edit()` / `build_offline_ptx_bytes()` in Python while preserving the same immutability and post-patch verification checks (`verify_directory_0002`, zero new warnings, unchanged source SHA-256).
3. Run `ptxlib diff <source>.ptx <new>.ptx` to confirm only the intended tracks, buses, sends, inserts, groups, or chunks changed.
4. Report the exact new suffixed filename and invite the user to verify it in Pro Tools.

### C. Revision Diffing & Regression Checking
1. Run `ptxlib diff <before>.ptx <after>.ptx` (or `--json` for structured comparison).
2. Summarize track/bus/send/insert/group changes, highlight changed AAX plugin state hashes, and call out any unintended side effects (e.g., altered Solo Safe, unintended pan/volume shifts, or unlinked groups).

### D. Deriving New Template Variants
1. Derive variants (e.g., Lite mixing, Mastering, 96 kHz, Stem Prep, or genre-specific templates) from a verified master `.ptx` using `ptxlib patch` or `PtxSessionEditor` (`remove_tracks`, `clone_insert_from`, `set_session_settings`, `add_bus`, `add_group`, `OfflineNonAudioTrackRequest`).
2. Preserve exact binary AAX `0x1038` plugin states across clones (within-session or from a donor `.ptx`), verify `0x0002` and `ptxlib diff`, and export fresh routing graphs for documentation.

### E. On-Demand Consistency Audit
Only when the user explicitly asks for an audit ("audit", "check consistency", "validate rules"):
1. Run `audit_session(sess)` (from `ptxlib`), check routing/orphan buses/VCA chains/sends, and run `ptxlib plugins <session>.ptx --diffs-only` to surface outlier plugin settings.
2. If the user's current workspace defines custom local rule profiles or helper scripts, honor them; otherwise group findings by severity (`ERROR` / `WARNING` / `INFO`) and discuss which items to fix versus accept.
