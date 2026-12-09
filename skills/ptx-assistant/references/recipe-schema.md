# Declarative Patch Recipe Schema (`ptxlib patch`)

Reference for authoring JSON patch recipes executed by `ptxlib patch <source>.ptx <recipe>.json`. For direct Python API usage, model field names, and programmatic scripts, see [python-api.md](./python-api.md).

## 1. Execution Order & Safety Guarantees

All top-level keys are optional; **unknown top-level keys are rejected upfront**.

**Exact execution order:**
1. `add_tracks` (via `build_offline_ptx_bytes`, preserving source `sample_rate` and `bit_depth`)
2. `add_buses`
3. `rename_buses`
4. `window_view`
5. `tracks`
6. `sends`
7. `inserts`
8. `groups`
9. `remove_tracks`
10. `deselect_all_tracks` (runs inside step 1 when `add_tracks` is non-empty, or via `patch_deselect_all_tracks` after step 9 when `add_tracks` is empty)
11. `slot_a_trim_db` (applied last via `patch_slot_a_trim_gains`, using post-rename track names)

**Built-in safety checks in `ptxlib patch`:**
- Refuses to overwrite the source `.ptx` or any existing output file (unless `--overwrite-derived` is passed for a non-source path).
- Creates output parent directories automatically and writes atomically.
- Verifies `verify_directory_0002(patched).is_valid` and fails if any new parse warnings appear compared to the source file.
- Verifies identical source SHA-256 before and after writing.

## 2. Valid Enum & Literal Values

| Field | Allowed Values |
| --- | --- |
| `add_tracks[].track_type` | `"Aux"`, `"Vca"`, `"RoutingFolder"`, `"BasicFolder"`, `"Master"`, `"Midi"`, `"Instrument"` |
| `format` (`add_buses`, `add_tracks`) | `"Mono"`, `"Stereo"`, `"LCR"`, `"Quad"`, `"LCRS"`, `"5.0"`, `"5.1"`, `"7.0"`, `"7.1"`, `"7.1.2"`, `"7.1.4"` (case-insensitive) |
| `tracks[].height` | `"Micro"` (16 px), `"Mini"` (23), `"Small"` (43), `"Medium"` (97), `"Large"` (192), `"Jumbo"` (300), `"Extreme"` (600), or an `int` pixel height |
| `tracks[].color` / `color_index` | Pro Tools palette index (`int`, e.g. `0..63`, `0xFFFE` = default/none) or `#RRGGBB` / `(r, g, b)` for `tracks[].color` (`add_tracks[].color_index` requires an `int`) |
| `window_view.active_window` | `"Edit"`, `"Mix"` |
| `slot` (`sends`, `inserts`, `source_slot`) | `"A"`..`"J"` (case-insensitive) or `0`..`9` |
| `sends[].db` | `float` in dB (`-144.0` represents `-inf`, `0.0` = unity, max `+12.0`) |
| `tracks[].volume_db` | `float` in dB (`-144.0` represents `-inf`, `0.0` = unity, max `+12.0`) |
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

## 4. Operation-Specific Notes

- **`tracks[].input: null`** clears the track input (`No Input`).
- **`tracks[].slot_a_trim_db`** patches a supported Slot A trim plugin (`Avid Trim`, `DMG Audio TrackControl`, or `Process.Audio Protility`) to the requested gain in dB. If a track is also renamed in the same entry, the post-rename name is targeted automatically.
- **`groups` `modify`** accepts any combination of `new_name`, `members` (full replacement), `add_members` (append), `remove_members` (remove), `vca` (track name or `null` to unlink), and `active` (`bool`). Both Edit and Mix group tables stay mirrored automatically.
- **`inserts` `clone`** performs byte-exact AAX `0x1038` state cloning within the same session (`source_ptx: null`) or from an external donor `.ptx` (`source_ptx: "donor.ptx"`, resolved relative to the source `.ptx` if relative), remapping `0x1018` plugin indices and resetting cross-session `settings_index` to `0xFFFF` automatically.
- **Note on operations outside the recipe schema:** Pan (`set_pan`), mute/solo (`set_mute`, `set_solo`), stock plugin insertion (`set_insert`), clips/fades/MIDI, tempo/meter/markers, automation lanes, and sample-rate/bit-depth changes (`set_session_settings`) are done in Python via `PtxSessionEditor`—see [python-api.md](./python-api.md).
