# `ptxlib` Python API Reference (v0.2.0)

Verified field names, method signatures, decoder output schemas, and copy-pasteable patterns for `ptxlib`.

## 1. Opening & Inspecting a Session (`PtxSession`)

```python
from ptxlib import PtxSession

sess = PtxSession.open("MixTemplate.ptx")   # or PtxSession.from_bytes(raw_bytes)
```

### `PtxSession` Attributes
| Attribute | Type | Notes |
| --- | --- | --- |
| `info` | `PtxSessionInfo` | Session metadata (sample rate, bit depth, tempo, timecode, window view) |
| `tracks` | `list[PtxTrack]` | Ordered tracks (Audio, Aux, RoutingFolder, BasicFolder, Vca, Master, Midi, Instrument, Video) |
| `signal_paths` | `list[PtxSignalPath]` | All buses and I/O paths (`kind`: `"input" \| "output" \| "bus"`) |
| `io_paths` | `list[PtxSignalPath]` | Hardware I/O paths (`0x1022`) |
| `groups` | `list[PtxGroup]` | Mix and Edit groups |
| `plugins` | `list[PtxPluginInfo]` | Session plugin registry |
| `audio_files` | `list[PtxAudioFile]` | Referenced audio files |
| `clips` / `fades` / `markers` | `list[...]` | Whole-file clips, fades, memory-location markers |
| `tempo_events` / `meter_events` / `key_signatures` | `list[...]` | Tempo map, meter map, key signatures |
| `warnings` | `list[str]` | Non-fatal parser warnings |

### Key `PtxSession` Methods
- `track(name_or_index: str | int) -> PtxTrack` (raises `PtxNotFoundError`) / `track_by_name(name: str) -> PtxTrack | None`
- `iter_tracks(*, track_types: set[str] | None = None, include_hidden: bool = True, include_inactive: bool = True, folder: str | None = None, recursive: bool = False) -> list[PtxTrack]`
- `bus(name: str) -> PtxSignalPath` / `signal_path_by_name(name: str) -> PtxSignalPath | None`
- `group(name: str, kind: str = "edit") -> PtxGroup` / `group_by_name(name: str, kind: str = "edit") -> PtxGroup | None`
- `groups_for_track(track_or_name, *, active_only: bool = False) -> list[PtxGroup]`
- `vcas_for_track(track_or_name) -> list[PtxTrack]`
- `find_inserts(*, plugin_name: str | None = None, manufacturer_4cc: str | None = None, bundle_id: str | None = None, active_only: bool = False, include_bypassed: bool = True) -> list[tuple[PtxTrack, PtxInsert]]`
- `folder_tree() -> list[PtxFolderNode]` / `routing_matrix() -> dict[str, Any]`
- `effective_track_volume_db(track_or_name, at_seconds: float = 0.0, *, include_vca: bool = True) -> float | None`
- `effective_send_volume_db(track_or_name, send_slot: str | int, at_seconds: float = 0.0) -> float | None`
- `is_track_audible(track_or_name, at_seconds: float = 0.0, *, include_vca: bool = True) -> bool`
- `resolve_audio_events(track_or_name, *, playlist=None, expand_compounds=True, attach_fades=True, trim_overlaps=False, include_muted=True)`
- `resolve_midi_events(track_or_name, *, absolute_ticks=True, include_muted=True)`
- `audit() -> PtxSessionAudit` / `relink_check(search_dir=None, *, search_dirs=(), allow_external_paths=False) -> PtxRelinkReport`
- `routing_graph(*, include_sends=True, include_sidechains=True, include_vcas=False, include_folders=False, include_hardware_outputs=True) -> PtxRoutingGraph`
- `to_routing_html(*, title=None, include_sends=True, include_sidechains=True, include_vcas=True, include_folders=True, include_hardware_outputs=True, default_view="main", focus_tracks=None) -> str`
- `to_mermaid(*, direction="LR", group_by_stage=True, include_sends=True, include_sidechains=True, include_vcas=False, include_folders=False, show_bus_labels=False, focus_tracks=None) -> str`
- `to_graphml(...) -> str` / `to_routing_json(...) -> str` / `to_dict() -> dict[str, Any]` / `to_json(indent=2) -> str`
- `edit(*, save_to=None, catalog=None, preset_library=None) -> PtxSessionEditor`

## 2. Exact Model Field Reference

### `PtxSessionInfo`
`file_path`, `protools_version`, `sample_rate`, `bit_depth`, `audio_format_name` (`"WAV"|"AIFF"`), `is_interleaved`, `tempo_bpm`, `frame_rate_label`, `is_drop_frame`, `start_timecode`, `session_length_timecode`, `main_counter_format`, `edit_mode`, `edit_tool`, `loop_playback`, `record_mode`, `conductor_enabled`, `active_window` (`"Edit"|"Mix"|""`), `edit_scroll_y`

### `PtxTrack`
- **Identity & layout:** `index: int`, `name: str`, `uuid_hex: str`, `track_type: str` (`"Audio"`, `"Aux"`, `"RoutingFolder"`, `"BasicFolder"`, `"Vca"`, `"Master"`, `"Midi"`, `"Instrument"`, `"Video"`), `format: str` (`"Mono"`, `"Stereo"`, `"5.1"`, ...), `channel_count: int`, `is_folder: bool`, `is_folder_open: bool`, `parent_folder_name: str`, `parent_folder_uuid: str`, `child_track_names: list[str]`, `timebase: str`, `comment: str`
- **Appearance & state:** `color_index: int`, `color_rgb: tuple[int, int, int] | None`, `track_height_px: int | None`, `track_height_name: str`, `is_hidden: bool`, `is_inactive: bool`, `is_selected: bool`
- **Routing:** `input_path: PtxSignalPathRef | None`, `main_output: PtxSignalPathRef | None`, `additional_outputs: list[PtxSignalPathRef]`, `is_output_active: bool` *(use `.name` on `PtxSignalPathRef`)*
- **Mixer:** `volume_db: float | None` (`<= -140.0` = `-inf`), `pan_left: int | None` (`-100..+100`), `pan_right: int | None` (`-100..+100`), `lfe_db: float | None`, `is_muted: bool`, `is_soloed: bool`, `is_solo_safe: bool`, `is_record_enabled: bool`, `is_input_monitor: bool`, `automation_mode: str`, `user_delay_samples: int`
- **Inserts, sends, groups, VCAs:** `inserts: list[PtxInsert]`, `sends: list[PtxSend]`, `slot_a_trim: SlotATrimInfo | None`, `groups: list[str]`, `vca_group_name: str | None`, `vca_controlled_tracks: list[str]`
- **Clips & automation:** `clips: list[PtxClipPlacement]`, `fade_placements`, `midi_clips`, `alternate_playlists`, `volume_automation`, `mute_automation`, `pan_left_automation`, `pan_right_automation`

### `PtxSignalPathRef` & `PtxSignalPath`
- `PtxSignalPathRef`: `name: str`, `kind: str` (`"input"|"output"|"bus"`), `uuid_hex: str`, `ptsl_index: int | None`
- `PtxSignalPath`: `index: int`, `name: str`, `kind: str`, `is_stereo: bool`, `channel_count: int`, `uuid_hex: str`, `is_active: bool`, `is_subpath: bool`, `parent_name: str`, `subpaths: list[str]`, `mapped_to_output: bool`, `output_mappings: list[str]`

### `PtxInsert`, `PtxPluginState`, `PtxPluginStateChunk`, `SlotATrimInfo`
- `PtxInsert`: `slot: str` (`"A".."J"`), `slot_index: int` (`0..9`), `plugin_index: int | None`, `plugin_name: str`, `bundle_id: str`, `fourcc: str`, `is_active: bool`, `is_bypassed: bool`, `sidechain: PtxSignalPathRef | None`, `state: PtxPluginState | None`, `automation: list`, `multi_mono: bool`, `settings_index: int | None`, `settings_file: str`
- `PtxPluginState`: `manufacturer_4cc: str`, `product_4cc: str`, `plugin_type_4cc: str`, `state_type_4cc: str`, `state_label: str`, `payload_size: int`, `payload_b64: str`, `controls: dict[str, int | float]`, `subchunks: list[PtxPluginStateChunk]`, property `raw_bytes: bytes`, method `subchunk(chunk_type_4cc: str) -> PtxPluginStateChunk | None`
- `PtxPluginStateChunk`: `chunk_type_4cc: str`, `label: str`, `flags: int`, `payload_size: int`, `payload_b64: str`, property `raw_bytes: bytes`
- `SlotATrimInfo`: `plugin_id: str`, `plugin_name: str`, `gain_db: float`, `min_db: float`, `max_db: float`, `is_active: bool`, `is_bypassed: bool`, `is_clean_donor: bool`

### `PtxSend` & `PtxGroup`
- `PtxSend`: `slot: str`, `slot_index: int`, `destination: PtxSignalPathRef`, `volume_db: float | None`, `is_muted: bool`, `is_pre_fader: bool`, `is_active: bool`, `pan_left: int | None`, `pan_right: int | None`, `lfe_db: float | None`, `follow_main_pan: bool`
- `PtxGroup`: `index: int`, `name: str`, `kind: str` (`"edit"|"mix"`), `group_type: str` (`"Edit"|"Mix"|"Mix/Edit"`), `id_number: int`, `id_letter: str`, `is_edit_active: bool`, `is_mix_active: bool`, `color_index: int`, `vca_track_index: int | None`, `vca_track_name: str | None`, `member_indices: list[int]`, `member_names: list[str]`, `follow_globals: bool`, `attributes: PtxGroupAttributes | None`

### `PtxRoutingGraph`, `PtxSessionAudit`, `PtxSessionDiff`, `PtxDirectoryCheckResult`
- `PtxRoutingGraph`: `session_name: str`, `sample_rate: int | None`, `nodes: tuple[PtxRoutingNode, ...]`, `edges: tuple[PtxRoutingEdge, ...]`, `orphan_buses: tuple[str, ...]`, `stage_order: tuple[int, ...]`
  - `PtxRoutingNode`: `node_id`, `name`, `track_index`, `track_type`, `role`, `format`, `channel_count`, `parent_folder`, `stage_depth`, `volume_db`, `is_muted`, `is_inactive`, `is_solo_safe`, `color_index`, `color_rgb`, `insert_count`, `send_count`
  - `PtxRoutingEdge`: `source_id`, `target_id`, `kind` (`"main"|"send"|"sidechain"|"vca"|"folder"`), `bus_name`, `slot`, `volume_db`, `is_pre_fader`, `is_muted`, `is_active`, `plugin_name`
- `PtxSessionAudit` (returned by `sess.audit()` or `audit_session(sess)`): `automated_volume_tracks`, `automated_pan_tracks`, `automated_mute_tracks`, `automated_send_tracks`, `automated_plugin_tracks`, `dynamic_clip_gain_tracks`, `warped_tracks`, `ara_tracks`, `muted_clip_count`, `compound_clip_count`, `alternate_playlist_tracks`, `external_audio_files`, `unused_audio_files`, `has_tempo_changes`, `has_unparsed_tempo_ramps`, `has_meter_changes`, `parser_warnings`
- `PtxSessionDiff` (returned by `diff_ptx_sessions(sess_a, sess_b)`): `is_equal`, `info_changes`, `added_tracks`, `removed_tracks`, `changed_tracks`, `added_buses`, `removed_buses`, `added_markers`, `removed_markers`, `tempo_changed`, `meter_changed`, `key_signatures_changed`
- `PtxDirectoryCheckResult` (returned by `verify_directory_0002(path_or_bytes)`): `is_valid: bool`, `is_exact: bool`, `stored_entry_count: int`, `rebuilt_entry_count: int`, `differences: tuple[str, ...]`
- `PtxChunkDiff` (returned by `diff_ptx_chunks(raw_a, raw_b)`): `tag: int`, `status: "added"|"removed"|"modified"`, `before_size: int`, `after_size: int`, `delta_bytes: int`

## 3. Fluent Editing (`PtxSessionEditor`, `TrackEditor`, `ClipEditor`)

### `PtxSessionEditor` (from `with sess.edit() as ed:`)
- `ed.track(name_or_index: str | int) -> TrackEditor`
- `ed.add_bus(name: str, *, format: str = "Stereo", create_subpaths: bool = True) -> BusHandle`
- `ed.rename_bus(old_name: str, new_name: str) -> Self`
- `ed.add_group(name: str, tracks: Sequence[TrackEditor | TrackRef], *, group_type: str = "Mix/Edit", vca: TrackEditor | TrackRef | None = None, active: bool = True, attributes: PtxGroupAttributes | None = None) -> Self`
- `ed.modify_group(name: str, *, new_name=None, tracks=None, add_tracks=None, remove_tracks=None, vca=UNSET, group_type=None, active=None) -> Self`
- `ed.delete_group(name: str) -> Self`
- `ed.move_track(track, *, before=None, after=None, folder=UNSET, folder_position="end") -> Self` *(moves folder subtrees together; updates both linear order and `0x210C`)*
- `ed.reorder_tracks(ordered_tracks: Sequence[TrackEditor | TrackRef]) -> Self` *(full session bijection enforcing folder contiguity)*
- `ed.remove_tracks(tracks: Sequence[TrackEditor | TrackRef], *, cascade_folder_children: bool = False) -> Self`
- `ed.deselect_all_tracks() -> Self`
- `ed.set_window_view(*, active_window: str | None = None, edit_scroll_y: int | None = None) -> Self`
- `ed.set_tempo(tempo: float | Sequence, *, conductor: bool | None = None) -> Self`
- `ed.set_meter(numerator: int, denominator: int) -> Self` / `ed.set_key_signature(key, *, bar: int = 1) -> Self`
- `ed.add_marker(name: str, *, at: TimeSpec, comment: str = "", color=None) -> Self` / `ed.delete_marker(number_or_name) -> Self`
- `ed.set_session_settings(*, sample_rate=None, bit_depth=None, audio_format=None, is_interleaved=None, fps_code=None, edit_mode=None, edit_tool=None, loop_playback=None, record_mode=None, ...) -> Self`
- `ed.to_bytes() -> bytes` / `ed.save(output_path: str | Path) -> PtxPatchResult` *(never pass the source path!)*

### `TrackEditor` (from `ed.track(...)`)
- `rename(new_name: str)`, `set_volume(db: float)`, `set_pan(left: int, right: int | None = None, *, overwrite_automation: bool = False)` *(integer `-100..+100`)*
- `set_mute(muted=True)`, `set_solo(soloed=True)`, `set_solo_safe(solo_safe=True)`
- `set_hidden(hidden=True)`, `set_inactive(inactive=True)`, `set_height(height: str | int)`, `set_color(color: int | str | tuple[int,int,int])`
- `set_input(bus: BusHandle | str | None)`, `clear_input()`, `set_output(bus: BusHandle | str | None, *, additional=None)`
- `set_folder(folder: TrackEditor | str | None)`, `set_folder_open(is_open=True)`, `move_before(anchor)`, `move_after(anchor)`, `set_timebase(timebase: str)`, `set_user_delay(samples: int)`
- `set_send(slot: str | int, bus=None, *, db=None, pre_fader=None, muted=None, inactive=None, pan_left=None, pan_right=None, overwrite_automation=False)`, `clear_send(slot)`
- `set_insert(slot, plugin, *, preset=None, params=None, gain_db=None, sidechain_bus=None, multi_mono=False, bypassed=False, active=True)`
- `set_insert_param(slot, param_name: str, value)`, `set_insert_state(slot, *, bypassed=None, active=None)`, `set_insert_sidechain(slot, sidechain_bus)`, `remove_insert(slot)`
- `clone_insert_from(slot, source_track, source_slot, *, source_session=None, copy_sidechain=True, sidechain_bus=None, copy_automation=False, active=None, bypassed=None)`
- `automate_volume(points, *, timebase=None)` / `automate_mute(points)` / `automate_pan(points, *, right=False)` / `automate_send(slot, parameter, points)` / `automate_plugin(slot, param_id, points)`
- `clip_at(position) -> ClipEditor` (`set_gain`, `automate_gain`, `set_mute`, `set_color`, `set_loop`, `set_fade_in`, `set_fade_out`, `split`, `move_to`, `trim`, `duplicate_to`, `delete`)

### Adding New Non-Audio Tracks with Exact Positioning (`build_offline_ptx_bytes`)
`PtxSessionEditor` edits/moves existing tracks; to **add** Aux, VCA, RoutingFolder, BasicFolder, Master, Midi, or Instrument tracks at exact positions, use `build_offline_ptx_bytes` with `insert_before`, `insert_after`, or `parent_folder_name` + `folder_position` (`"start"` | `"end"`):
```python
from ptxlib import OfflineNonAudioTrackRequest, OfflinePtxWriteRequest, build_offline_ptx_bytes

req = OfflinePtxWriteRequest(
    sample_rate=sess.info.sample_rate or 48000,
    bit_depth=sess.info.bit_depth or 24,
    extra_tracks=(
        OfflineNonAudioTrackRequest(
            track_name="PERC", track_type="RoutingFolder", track_format="Stereo",
            insert_after="DRUMS", color_index=sess.track("DRUMS").color_index,
        ),
        OfflineNonAudioTrackRequest(
            track_name="VOX-VCA", track_type="Vca",
            insert_after="DRM-VCA", color_index=sess.track("VOX").color_index,
        ),
        OfflineNonAudioTrackRequest(
            track_name="FX-VERB", track_type="Aux", track_format="Stereo",
            parent_folder_name="FX", folder_position="end",
            output_bus_name="MIX-BUS", color_index=sess.track("FX").color_index,
        ),
    ),
    deselect_all_tracks=True,
)
new_raw, _write_result = build_offline_ptx_bytes(src_path.read_bytes(), req)
```
Standalone buffer/bytes helpers are also exported: `patch_move_track(raw, track_ref, *, before=None, after=None, folder=UNSET, folder_position="end")` and `patch_reorder_tracks(raw, ordered_track_refs)`.

## 4. AAX `0x1038` Plugin State Decoders

`decode_plugin_insert(ins: PtxInsert) -> dict[str, Any]` returns one of these shapes:
- **FabFilter Pro-Q 4 (`"decoder": "proq4"`):** `preset`, `instance_name`, `active_band_count`, `bands` (`[{band, enabled, freq_hz, gain_db, q_norm, shape, slope, placement, dynamic_range_db, ext_sidechain}]`)
- **SSL 4K E (`"decoder": "ssl_4ke"`):** `preset`, `key_params` (25 key console params), `all_params` (`dict[str, str]`)
- **SSL Native Bus Compressor 2 (`"decoder": "ssl_bc2"`):** `preset`, `params` (all params plus `Attack_label`, `Release_label`, `Ratio_label`)
- **DMG Audio TrackLimit (`"decoder": "tracklimit"`):** `ceiling_db`, `parameters`, `controls`
- **Generic fallback (`"decoder": "generic"`):** `stock_parameters`, `subchunks` (`[{fourcc, label, size}]`), `control_count`, `vc2_params`, `zip_json`, `ffbs_floats`

Supporting helpers:
- `insert_state_hash(ins, *, length=8) -> str` (SHA-256 across all `0x1038` subchunks, or `"none"`)
- `extract_insert_state_containers(ins)` → dict with keys `subchunks`, `controls`, `vc2_xml`, `vc2_params`, `zip_json`, `ffbs`
- Low-level decoders: `decode_vc2_xml(raw)`, `parse_vc2_xml_params(raw)`, `decode_zip_json(raw)`, `decode_ffbs_payload(raw)` (`.version`, `.floats`, `.trailer`), `decode_insert_parameters(ins)`
- Custom runtime registry: `register_plugin_decoder(plugin_name, fn)`, `unregister_plugin_decoder(plugin_name)`, `list_registered_plugin_decoders()`

## 5. Copy-Pasteable Patterns

### Pattern A: Quick Routing, Solo Safe, Pan & VCA Nesting Inspection
```python
from ptxlib import PtxSession

sess = PtxSession.open("Template.ptx")
graph = sess.routing_graph(include_sends=True, include_sidechains=True, include_vcas=True)
print("Orphan buses:", graph.orphan_buses)

for t in sess.tracks:
    out = t.main_output.name if t.main_output else "-"
    inp = t.input_path.name if t.input_path else "-"
    vcas = [v.name for v in sess.vcas_for_track(t)]
    if len(vcas) > 1:
        print(f"MULTI-VCA: {t.name} controlled by {vcas}")
    if t.track_type in ("Aux", "RoutingFolder") and not t.is_solo_safe:
        print(f"NOT SOLO-SAFE: {t.name} ({t.track_type}) -> {out}")
    if t.format == "Stereo" and (t.pan_left != -100 or t.pan_right != 100):
        print(f"NON-WIDE STEREO PAN: {t.name} pan=({t.pan_left}, {t.pan_right})")
```

### Pattern B: Safe Programmatic Patch (Immutable Source + Full Verification)
```python
from collections import Counter
import hashlib
from pathlib import Path
from ptxlib import PtxSession, atomic_write_bytes, verify_directory_0002

src = Path("Template.ptx")
dst = src.with_name(f"{src.stem}_updated{src.suffix}")
assert dst.resolve() != src.resolve() and not dst.exists()

before_sha = hashlib.sha256(src.read_bytes()).hexdigest()
sess = PtxSession.open(src)
orig_warnings = list(sess.warnings)

with sess.edit() as ed:
    ed.track("MIX-BUS").set_solo_safe(True).set_pan(-100, 100)
    patched = ed.to_bytes()

chk = verify_directory_0002(patched)
assert chk.is_valid, chk.differences[:3]
new_warnings = list((Counter(PtxSession.from_bytes(patched).warnings) - Counter(orig_warnings)).elements())
assert not new_warnings, new_warnings

atomic_write_bytes(dst, patched)
assert hashlib.sha256(src.read_bytes()).hexdigest() == before_sha
print(f"Wrote {dst} (source sha256={before_sha[:12]} unchanged)")
```

### Pattern C: Registering a Custom Plugin State Decoder
```python
from ptxlib import PtxInsert, decode_vc2_xml, register_plugin_decoder

def decode_my_plugin(ins: PtxInsert) -> dict[str, object]:
    sc = ins.state.subchunk("juce") if ins.state else None
    return {"decoder": "my_plugin", "xml": decode_vc2_xml(sc.raw_bytes) if sc else None}

register_plugin_decoder("My Plugin", decode_my_plugin)
```

### Pattern D: Inspect Track Order, Folder Boundaries & Color Palette Before Planning
```python
from ptxlib import PtxSession

sess = PtxSession.open("Template.ptx")
for t in sess.tracks:
    hex_col = f"#{t.color_rgb[0]:02x}{t.color_rgb[1]:02x}{t.color_rgb[2]:02x}" if t.color_rgb else "-"
    parent = t.parent_folder_name or "(top-level)"
    print(f"{t.index:3d}  {t.track_type:<13}  {t.name:<18}  parent={parent:<14}  color={t.color_index} ({hex_col})")
```
