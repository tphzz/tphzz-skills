# Declarative Patch Recipe Schema & `ptxlib` API Reference

Reference for authoring JSON patch recipes executed by `ptxlib patch` and for direct Python use of [`ptxlib`](https://github.com/tphzz/ptxlib).

## 1. Declarative JSON Recipe Schema (`ptxlib patch`)

All top-level keys are optional; unknown keys are rejected upfront.

**Execution order:**
`add_tracks` (preserving source `sample_rate` and `bit_depth`) → `add_buses` → `rename_buses` → `window_view` → `tracks` → `sends` → `inserts` → `groups` → `remove_tracks` → `deselect_all_tracks` → `slot_a_trim_db` (applied last via `patch_slot_a_trim_gains`, using post-rename track names).

```json
{
  "suffix": "short-slug",
  "description": "Human-readable summary of this revision.",
  "deselect_all_tracks": true,
  "window_view": {
    "active_window": "Edit",
    "edit_scroll_y": 0
  },
  "add_buses": [
    { "name": "BUS-NEW", "format": "Stereo" }
  ],
  "rename_buses": [
    { "old_name": "BUS-OLD", "new_name": "BUS-NEW" }
  ],
  "add_tracks": [
    {
      "track": "VOX-VCA",
      "track_type": "Vca",
      "parent_folder": "VOX",
      "color_index": 35
    },
    {
      "track": "FX-VERB",
      "track_type": "Aux",
      "format": "Stereo",
      "output": "MIX-BUS",
      "color_index": 41
    }
  ],
  "tracks": [
    {
      "track": "LEAD-VOX",
      "rename": "LEAD-VOX",
      "volume_db": 0.0,
      "solo_safe": true,
      "height": "Medium",
      "color": 34,
      "hidden": false,
      "inactive": false,
      "input": "BUS-VOX-IN",
      "output": "BUS-VOX",
      "folder": "VOX",
      "slot_a_trim_db": 0.0
    }
  ],
  "sends": [
    {
      "track": "GTR-BUS",
      "slot": "F",
      "bus": "BUS-VERB",
      "db": -144.0,
      "pre_fader": false,
      "muted": false,
      "inactive": false
    },
    { "track": "DRUM-BUS", "slot": "B", "clear": true }
  ],
  "inserts": [
    { "action": "state", "track": "GTR-BUS", "slot": "H", "bypassed": false, "active": false },
    { "action": "sidechain", "track": "BASS-BUS", "slot": "E", "sidechain_bus": null },
    {
      "action": "clone",
      "track": "KEYS-BUS",
      "slot": "J",
      "source_track": "GTR-BUS",
      "source_slot": "J",
      "source_ptx": null,
      "copy_sidechain": false,
      "active": false,
      "bypassed": false
    },
    { "action": "remove", "track": "VOX-BUS", "slot": "E" }
  ],
  "groups": [
    {
      "action": "modify",
      "name": "GRP-BASS",
      "new_name": "BASS-VCA",
      "vca": "BASS-VCA",
      "members": ["BASS-DI", "BASS-AMP"]
    },
    {
      "action": "add",
      "name": "GRP-VOX",
      "members": ["LEAD-VOX", "BGV-1"],
      "group_type": "Mix/Edit",
      "vca": "VOX-VCA",
      "active": false
    },
    { "action": "delete", "name": "GRP-OLD" }
  ],
  "remove_tracks": ["UnusedTrack"],
  "cascade_folder_children": false
}
```

### Recipe Semantics & Safety Guarantees
- **Immutability guard:** `ptxlib patch` refuses to overwrite the source `.ptx` or an existing derived output (unless `--overwrite-derived` is passed for a non-source file), creates parent directories automatically, and verifies identical source SHA-256 after writing.
- **Warning diffing:** Post-patch validation fails on any `0x0002` offset-directory mismatch or any newly introduced parse warning compared to the source file.
- **`groups` `modify`:** Supports `members` (full replacement), `add_members` (append), `remove_members` (remove), `new_name`, `vca`, and `active`. Both Edit and Mix group tables stay mirrored automatically.
- **`inserts` `clone`:** Byte-exact AAX `0x1038` state cloning within the same session (`source_ptx: null`) or from an external donor `.ptx` (`source_ptx: "donor.ptx"`), remapping `0x1018` plugin indices and resetting cross-session `settings_index` to `0xFFFF` automatically.

## 2. Public `ptxlib` Python API Summary

- **Session Open & Inspection:** `PtxSession.open(path)`, `PtxSession.from_bytes(raw)`, `audit_session(sess)`, `verify_directory_0002(path_or_bytes)`, `diff_ptx_chunks(a, b)`, `preflight_relink(sess, search_dirs)`.
- **Routing Graphs & Visualizations:** `sess.routing_graph(...)`, `sess.to_mermaid(...)`, `sess.to_graphml(...)`, `sess.to_routing_json(...)`, `sess.to_routing_html(...)`, `export_routing_html(...)`, `build_routing_html_payload(...)` (structured JSON schema for web/Pyodide UIs).
- **AAX `0x1038` Container Readers & Plugin Decoders:** `ins.state.subchunks`, `ins.state.subchunk(fourcc)`, `extract_insert_state_containers(ins)`, `decode_vc2_xml(raw)`, `parse_vc2_xml_params(raw)`, `decode_zip_json(raw)`, `decode_ffbs_payload(raw)`, `decode_insert_parameters(ins)`, `decode_plugin_insert(ins)`, `register_plugin_decoder(name, fn)`, `unregister_plugin_decoder(name)`, `list_registered_plugin_decoders()`, `insert_state_hash(ins)`.
- **Surgical Mutation & Offline Writing:** `sess.edit()` (`PtxSessionEditor`: `add_bus`, `rename_bus`, `add_group`, `modify_group`, `delete_group`, `remove_tracks`, `set_window_view`, `set_session_settings`, `track(...).rename/set_volume/set_pan/set_solo_safe/set_height/set_color/set_hidden/set_inactive/set_input/clear_input/set_output/set_folder/set_send/clear_send/set_insert_state/set_insert_sidechain/clone_insert_from/remove_insert`), `build_offline_ptx_bytes` (`OfflinePtxWriteRequest`, `OfflineNonAudioTrackRequest`), `patch_deselect_all_tracks`, and `patch_slot_a_trim_gains`.

## 3. Extending Plugin State Decoders

`ptxlib.plugin_decoders` ships built-in decoders for **FabFilter Pro-Q 4**, **SSL 4K E**, **SSL Native Bus Compressor 2**, and **DMG Audio TrackLimit**, plus a generic `0x1038` container fallback and a thread-safe runtime registry:

```python
from ptxlib import PtxInsert, decode_vc2_xml, register_plugin_decoder

def decode_my_plugin(ins: PtxInsert) -> dict[str, object]:
    sc = ins.state.subchunk("juce") if ins.state else None
    return {"decoder": "my_plugin", "xml": decode_vc2_xml(sc.raw_bytes) if sc else None}

register_plugin_decoder("My Plugin", decode_my_plugin)
```

To contribute a new built-in decoder upstream, add it to `ptxlib/src/ptxlib/plugin_decoders.py` with unit tests in `ptxlib/tests/test_plugin_decoders.py`.
