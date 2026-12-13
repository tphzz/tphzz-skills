# Declarative Patch Recipe Schema (`ptxlib patch`, v0.3.x)

Reference for authoring JSON patch recipes executed in a single transactional pass by `ptxlib patch <source>.ptx <recipe>.json`. For direct Python API usage, public namespaces, model fields, and programmatic scripts, see [python-api.md](./python-api.md).

## 1. Single-Pass Execution Order & Safety Guarantees

All top-level keys are optional; **unknown top-level keys are rejected upfront** (and JSON nesting depth is bounded to 128).

**Exact single-pass execution order (`with base_sess.edit() as ed:`):**
1. `add_buses` *(buses created here are immediately available to `add_tracks` and `tracks` in the same recipe!)*
2. `rename_buses`
3. `add_tracks` *(via `ed.add_track(...)` — supports all 8 track types including `"Audio"`, honoring `insert_before` / `insert_after` / `folder_position` and `color` / `color_from_track`)*
4. `window_view`
5. `tracks` *(including `folder` reparenting with contiguity, `move_before` / `move_after`, and `color` / `color_from_track`)*
6. `sends`
7. `inserts`
8. `groups`
9. `reorder_tracks` *(full session bijection enforcing folder contiguity)*
10. `remove_tracks`
11. `deselect_all_tracks` *(runs only when `"deselect_all_tracks": true`)*
12. `slot_a_trim_db` *(applied last via `ed.track(name).set_slot_a_trim(...)`, using post-rename track names)*

**Built-in safety checks in `ptxlib patch`:**
- Refuses unsafe/network output paths, refuses to overwrite the source `.ptx`, and refuses to overwrite any existing derived output (unless `--overwrite-derived` is passed for a non-source path).
- Creates output parent directories safely and writes atomically.
- Verifies `verify_directory_0002(patched).is_valid` and fails if any new parse warnings appear compared to the source file.
- Verifies identical source SHA-256 before and after writing.

## 2. Valid Enum & Literal Values

| Field | Allowed Values |
| --- | --- |
| `add_tracks[].track_type` | `"Audio"`, `"Aux"`, `"Vca"`, `"RoutingFolder"`, `"BasicFolder"`, `"Master"`, `"Midi"`, `"Instrument"` |
| `format` (`add_buses`, `add_tracks`) | `"Mono"`, `"Stereo"`, `"LCR"`, `"Quad"`, `"LCRS"`, `"5.0"`, `"5.1"`, `"7.0"`, `"7.1"`, `"7.1.2"`, `"7.1.4"` (case-insensitive) |
| `tracks[].height` | `"Micro"` (16 px), `"Mini"` (23), `"Small"` (43), `"Medium"` (97), `"Large"` (192), `"Jumbo"` (300), `"Extreme"` (600), or an `int` pixel height |
| `add_tracks[].folder_position` | `"start"` (default when omitted or `null`) or `"end"` — placement inside `parent_folder` when neither `insert_before` nor `insert_after` is given |
| `add_tracks[].insert_before` / `insert_after` | Anchor track name (mutually exclusive). `insert_after` a folder places immediately **after that folder's entire subtree**; anchoring to a track inside a folder inherits its parent folder automatically. |
| `tracks[].folder_position` | `"end"` (default when omitted or `null`) or `"start"` — placement when reparenting via `folder` without `move_before`/`move_after` |
| `tracks[].move_before` / `move_after` | Anchor track name (mutually exclusive; JSON `null` treated as unset). Moving a folder moves its entire contiguous subtree. |
| `color` / `color_index` / `color_from_track` | Mutually exclusive (supported on both `add_tracks[]` and `tracks[]`). `color` accepts palette `int` (`0..63`, `0xFFFE` = none), `#RRGGBB`, `[r, g, b]`, or color name (`"orange"`, `"teal"`, ...); `color_from_track` copies the exact `color_index` from an existing or earlier added track. |
| `window_view.active_window` | `"Edit"`, `"Mix"` |
| `slot` (`sends`, `inserts`, `source_slot`) | `"A"`..`"J"` (case-insensitive) or `0`..`9` |
| `sends[].db` / `tracks[].volume_db` | `float` in dB (`-144.0` represents `-inf`, `0.0` = unity, max `+12.0`) |
| `inserts[].action` | `"state"` (default), `"sidechain"`, `"clone"`, `"remove"` |
| `groups[].action` | `"modify"` (default), `"add"`, `"delete"` |
| `groups[].group_type` | `"Mix/Edit"` (default), `"Edit"`, `"Mix"` |

## 3. Complete JSON Recipe Example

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
    { "name": "BUS-PERC", "format": "Stereo" }
  ],
  "rename_buses": [
    { "old_name": "BUS-OLD", "new_name": "BUS-NEW" }
  ],
  "add_tracks": [
    {
      "track": "PERC",
      "track_type": "RoutingFolder",
      "format": "Stereo",
      "output": "BUS-PERC",
      "insert_after": "DRUMS",
      "color": "orange"
    },
    {
      "track": "VOX-VCA",
      "track_type": "Vca",
      "insert_after": "DRM-VCA",
      "color_from_track": "VOX"
    },
    {
      "track": "FX-VERB",
      "track_type": "Aux",
      "format": "Stereo",
      "parent_folder": "FX",
      "folder_position": "end",
      "output": "MIX-BUS",
      "color_from_track": "FX"
    }
  ],
  "tracks": [
    {
      "track": "LEAD-VOX",
      "rename": "LEAD-VOX",
      "volume_db": 0.0,
      "solo_safe": true,
      "height": "Medium",
      "color_from_track": "VOX",
      "hidden": false,
      "inactive": false,
      "input": "BUS-VOX-IN",
      "output": "BUS-VOX",
      "folder": "VOX",
      "move_before": "BGV-1",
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
  "reorder_tracks": null,
  "remove_tracks": ["UnusedTrack"],
  "cascade_folder_children": false
}
```

## 4. Operation-Specific Notes

- **Positioning & folder contiguity:** Both `add_tracks` (`insert_before`/`insert_after`) and `tracks` (`folder`/`move_before`/`move_after`) maintain Pro Tools' strict folder-contiguity invariant across `0x2519`, `0x2107`, `0x210C`, `0x2587`, `0x2624`, `0x202B`, and `0x2030`. Specifying conflicting `parent_folder`/`folder` and anchor raises `PtxValidationError`.
- **Consistent colors:** Always prefer `color_from_track` (or a verified palette `color` matching the session's scheme) on every `add_tracks` entry rather than leaving new tracks at the uncolored default (`0xFFFE`). `color_from_track` can reference an existing track or an earlier entry in the same `add_tracks` list.
- **`reorder_tracks`:** Optional list of **all** track names in exact desired order (set to `null` or omit when unused). Folder descendants must remain contiguous immediately after their parent folder.
- **`tracks[].input: null`** clears the track input (`No Input`).
- **`tracks[].slot_a_trim_db`** patches a supported Slot A trim plugin (`Avid Trim`, `DMG Audio TrackControl`, or `Process.Audio Protility`) to the requested gain in dB (automatically following renames even across separate `tracks` entries).
- **`groups` `modify`** accepts any combination of `new_name`, `members` (full replacement), `add_members` (append), `remove_members` (remove), `vca` (track name or `null` to unlink), and `active` (`bool`). Both Edit and Mix group tables stay mirrored automatically.
- **`inserts` `clone`** performs byte-exact AAX `0x1038` state cloning within the same session (`source_ptx: null`) or from an external donor `.ptx` (`source_ptx: "donor.ptx"`, resolved relative to the source `.ptx` if relative), remapping `0x1018` plugin indices and resetting cross-session `settings_index` to `0xFFFF` automatically.
- **Operations outside the recipe schema:** Pan (`set_pan`), mute/solo (`set_mute`, `set_solo`), `at_index` placement, importing/relinking audio, clips/subclips/crossfades/MIDI, multi-ruler markers, automation merging, stock plugin insertion (`set_insert`), and sample-rate/bit-depth changes (`set_session_settings`) are done in Python via `PtxSessionEditor`—see [python-api.md](./python-api.md).
