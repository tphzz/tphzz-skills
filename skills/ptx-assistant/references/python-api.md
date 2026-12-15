# `ptxlib` Python API Reference (v0.3.1)

Verified namespace layout, field names, method signatures, decoder output schemas, and copy-pasteable patterns for `ptxlib 0.3.x`.

## 1. Public Namespaces (`v0.3.0` Package Organization)

`ptxlib 0.3.0` organizes internal implementation into private subpackages (`_core`, `_parsing`, `_patching`, `_writing`). **Always import from the four curated public namespaces only:**

| Namespace | Contents |
| --- | --- |
| `ptxlib` | High-level entry points (`PtxSession`, `PtxSessionEditor`, `PtxSessionBuilder`, `PtxSessionSpec`, `PtxPatchBuilder`, `PtxBuffer`), typed domain models, units & exact timecode helpers (`samples_to_timecode_exact`, `timecode_to_samples_exact`, `format_timecode`), routing graph & HTML exporters, plugin decoders (`decode_plugin_insert`, `register_plugin_decoder`, `insert_state_hash`), media/BWF/placeholder helpers (`relink_check`, `get_relink_write_status`, `generate_missing_audio`, `read_bwf_metadata`, `clone_protools_wav`, `write_placeholder_wav`, `write_placeholder_aiff`), and diagnostics (`audit_session`, `diff_ptx_sessions`, `diff_ptx_chunks`, `verify_directory_0002`, `rebuild_directory_0002`). |
| `ptxlib.constants` | Format lookup tables and palettes (`PT12_COLOR_PALETTE`, `COLOR_NAME_MAP`, `TRACK_FORMAT_MAP`, `TRACK_HEIGHT_MAP`, `TRACK_HEIGHT_PRESET_PX`, `FPS_CODE_MAP`, `FPS_EXACT_RATIOS`, `PAN_DEPTH_CODE_MAP`, `PAN_DEPTH_DB_TO_CODE`, `VALID_PROTOOLS_PAN_DEPTHS`, `STOCK_AVID_PLUGINS`, `SLOT_A_TRIM_SPECS`, `VALID_PROTOOLS_SAMPLE_RATES`, `VALID_PROTOOLS_BIT_DEPTHS`). |
| `ptxlib.patches` | Standalone validated bytes-to-bytes `patch_*` functions (`patch_add_tracks`, `patch_move_track`, `patch_reorder_tracks`, `patch_slot_a_trim_gains`, `patch_import_audio`, `patch_relink_clip`, `patch_add_automation_point`, `patch_clone_insert`, `apply_atomic_ptx_patch`, etc.). *(Prefer `with sess.edit() as ed:` for multi-step edits.)* |
| `ptxlib.lowlevel` | Binary Z-chunk codecs, crypto (`decrypt_ptx`, `decrypt_pt_legacy`, `encrypt_ptx`), `atomic_write_bytes`, `0x0002` index builders, low-level AAX `0x1038` container readers (`extract_insert_state_containers`, `decode_vc2_xml`, `parse_vc2_xml_params`, `decode_zip_json`, `decode_ffbs_payload`, `decode_insert_parameters`), `PtxBuffer`, and chunk serializers/mutators. |

## 2. Opening & Inspecting a Session (`PtxSession`)

```python
from ptxlib import PtxSession

sess = PtxSession.open("MixTemplate.ptx")                       # PT 10+ (.ptx/.ptxt)
legacy = PtxSession.open("OldSession.ptf", allow_legacy=True)   # PT 5-9 (.pts/.pt5/.ptf)
# Also: PtxSession.from_bytes(raw_bytes, allow_legacy=False)
```

### `PtxSession` Attributes
| Attribute | Type | Notes |
| --- | --- | --- |
| `info` | `PtxSessionInfo` | Session metadata (sample rate, bit depth, tempo, timecode, window view) |
| `tracks` | `list[PtxTrack]` | Ordered tracks (`Audio`, `Aux`, `RoutingFolder`, `BasicFolder`, `Vca`, `Master`, `Midi`, `Instrument`, `Video`) |
| `signal_paths` / `io_paths` | `list[PtxSignalPath]` | Buses and hardware I/O paths (`kind`: `"input" \| "output" \| "bus"`) |
| `groups` | `list[PtxGroup]` | Mix and Edit groups |
| `plugins` | `list[PtxPluginInfo]` | Session plugin registry |
| `audio_files` / `clips` / `fades` | `list[...]` | Referenced audio files, whole-file clips, fades |
| `marker_rulers` / `markers` | `list[PtxMarkerRuler]` / `list[PtxMarker]` | Multi-marker rulers & memory locations |
| `tempo_events` / `meter_events` / `key_signatures` | `list[...]` | Tempo map, meter map, key signatures |
| `warnings` | `list[str]` | Non-fatal parser warnings |

### Key `PtxSession` Methods
- `track(name_or_index: str | int) -> PtxTrack` / `track_by_name(name: str) -> PtxTrack | None` / `track_by_uuid(uuid_str) -> PtxTrack | None`
- `iter_tracks(*, track_types=None, include_hidden=True, include_inactive=True, folder=None, recursive=False) -> list[PtxTrack]`
- `bus(name: str) -> PtxSignalPath` / `signal_path_by_name(name: str) -> PtxSignalPath | None`
- `group(name, kind="edit") -> PtxGroup` / `groups_for_track(track_or_name, *, active_only=False)` / `vcas_for_track(track_or_name) -> list[PtxTrack]`
- `find_inserts(*, plugin_name=None, manufacturer_4cc=None, bundle_id=None, active_only=False, include_bypassed=True) -> list[tuple[PtxTrack, PtxInsert]]`
- `marker(name_or_number) -> PtxMarker` / `markers_for_ruler(ruler: str | int) -> list[PtxMarker]`
- `folder_tree()` / `routing_matrix()` / `io_configuration()` / `effective_track_volume_db(...)` / `effective_send_volume_db(...)` / `is_track_audible(...)`
- `resolve_audio_events(track_or_name, *, playlist=None, expand_compounds=True, attach_fades=True, trim_overlaps=False, include_muted=True, target_sample_rate=None)`
- `resolve_midi_events(track_or_name, *, absolute_ticks=True, include_muted=True, expand_compounds=True, max_loop_expansions=1024)`
- `audit() -> PtxSessionAudit` / `relink_check(search_dir=None, *, search_dirs=(), allow_external_paths=False) -> PtxRelinkReport`
- `relink_write_status(track, start_sample, *, clip_name=None) -> PtxRelinkWriteStatus`
- `generate_missing_audio(output_dir=None, *, search_dirs=(), mode="silence", frequency_hz=1000.0, gain_db=-18.0, dry_run=False, overwrite=False) -> PtxGeneratedAudioReport`
- `routing_graph(*, include_sends=True, include_sidechains=True, include_vcas=False, include_folders=False, include_hardware_outputs=True) -> PtxRoutingGraph`
- `to_routing_html(*, title=None, include_sends=True, include_sidechains=True, include_vcas=True, include_folders=True, include_hardware_outputs=True, default_view="main", focus_tracks=None) -> str`
- `to_mermaid(...)` / `to_graphml(...)` / `to_routing_json(...)` / `to_dict()` / `to_json(indent=2)`
- `edit(*, save_to=None, catalog=None, preset_library=None) -> PtxSessionEditor`

## 3. Exact Model Field Reference

- **`PtxSessionInfo`:** `file_path`, `protools_version`, `sample_rate`, `bit_depth`, `audio_format_name` (`"WAV"|"AIFF"`), `is_interleaved`, `pan_depth_db` (`-2.5|-3.0|-4.5|-6.0|None`), `pan_depth_code`, `tempo_bpm`, `frame_rate_label`, `is_drop_frame`, `start_timecode`, `session_length_timecode`, `main_counter_format`, `edit_mode`, `edit_tool`, `loop_playback`, `record_mode`, `conductor_enabled`, `active_window` (`"Edit"|"Mix"|""`), `edit_scroll_y`, `is_legacy`
- **`PtxTrack`:**
  - Identity/layout: `index`, `name`, `uuid_hex`, `track_type`, `format`, `channel_count`, `is_folder`, `is_folder_open`, `parent_folder_name`, `parent_folder_uuid`, `child_track_names`, `timebase`, `comment`
  - Appearance/state: `color_index`, `color_rgb` (`(r,g,b) | None`), `track_height_px`, `track_height_name`, `is_hidden`, `is_inactive`, `is_selected`
  - Routing: `input_path`, `main_output`, `additional_outputs`, `is_output_active` *(each ref is `PtxSignalPathRef` with `.name`, `.kind`, `.uuid_hex`)*
  - Mixer: `volume_db` (`<= -140.0` = `-inf`), `pan_left` (`-100..+100`), `pan_right` (`-100..+100`), `lfe_db`, `is_muted`, `is_soloed`, `is_solo_safe`, `is_record_enabled`, `is_input_monitor`, `automation_mode`, `user_delay_samples`
  - Inserts/sends/groups/VCAs: `inserts`, `sends`, `slot_a_trim` (`SlotATrimInfo | None`), `groups`, `vca_group_name`, `vca_controlled_tracks`
  - Media/automation: `clips`, `fade_placements`, `midi_clips`, `alternate_playlists`, `volume_automation`, `mute_automation`, `pan_left_automation`, `pan_right_automation`
- **`PtxInsert`:** `slot` (`"A".."J"`), `slot_index` (`0..9`), `plugin_name`, `bundle_id`, `fourcc`, `is_active`, `is_bypassed`, `sidechain` (`PtxSignalPathRef | None`), `state` (`PtxPluginState | None` with `.subchunks`, `.subchunk(fourcc)`, `.controls`, `.raw_bytes`), `multi_mono`, `settings_index`, `settings_file`
- **`PtxSend`:** `slot`, `slot_index`, `destination` (`PtxSignalPathRef`), `volume_db`, `is_muted`, `is_pre_fader`, `is_active`, `pan_left`, `pan_right`, `follow_main_pan`
- **`PtxGroup`:** `index`, `name`, `kind` (`"edit"|"mix"`), `group_type` (`"Edit"|"Mix"|"Mix/Edit"`), `id_letter`, `is_edit_active`, `is_mix_active`, `color_index`, `vca_track_name`, `member_names`, `attributes`
- **`PtxMarker` & `PtxMarkerRuler`:** `PtxMarker` has `number`, `name`, `start_sample`, `end_sample`, `start_seconds`, `location`, `track_name`, `ruler_id`, `ruler_name`, `comments`, `color_index`, `color_rgb`; `PtxMarkerRuler` has `ruler_id`, `name`, `is_populated`
- **`PtxRoutingGraph`:** `session_name`, `sample_rate`, `nodes` (`PtxRoutingNode`), `edges` (`PtxRoutingEdge`: `source_id`, `target_id`, `kind`, `bus_name`, `slot`, `volume_db`, `is_pre_fader`, `is_muted`, `is_active`, `plugin_name`), `orphan_buses`, `stage_order`
- **`PtxSessionAudit`:** `automated_volume_tracks`, `automated_pan_tracks`, `automated_mute_tracks`, `automated_send_tracks`, `automated_plugin_tracks`, `dynamic_clip_gain_tracks`, `warped_tracks`, `ara_tracks`, `muted_clip_count`, `compound_clip_count`, `alternate_playlist_tracks`, `external_audio_files`, `unused_audio_files`, `has_tempo_changes`, `has_meter_changes`, `parser_warnings`
- **`PtxDirectoryCheckResult`:** `is_valid`, `is_exact`, `stored_entry_count`, `rebuilt_entry_count`, `differences`
- **`PtxRelinkReport` / `PtxRelinkWriteStatus` / `PtxGeneratedAudioReport`:**
  - `PtxRelinkReport`: `ok`, `checked_files`, `matched_files`, `issues` (`PtxRelinkIssue`: `filename`, `kind`, `detail`)
  - `PtxRelinkWriteStatus`: `supported`, `code`, `reason`, `track_name`, `clip_index`, `audio_file_index`
  - `PtxGeneratedAudioReport`: `output_dir`, `created_files`, `skipped_existing`, `skipped_unsupported`, `dry_run`

## 4. Single-Pass Fluent Editing (`PtxSessionEditor`, `TrackEditor`, `ClipEditor`)

In `v0.3.0`, `PtxSessionEditor` has **full write parity**—you can add all 8 track types, create buses, position/reorder tracks, clone inserts, import/relink audio, edit clips/automation/markers, and set Slot A trim all inside a single `with sess.edit() as ed:` transaction.

### `PtxSessionEditor`
- **Track creation (all return `TrackEditor`):**
  - `ed.add_track(name, *, track_type="Audio", format=None, channels=None, output=None, folder=None, before=None, after=None, at_index=None, folder_position="end", color=None, is_folder_open=True)`
  - Convenience wrappers: `add_audio_track(...)`, `add_aux_track(...)`, `add_routing_folder(...)`, `add_basic_folder(...)`, `add_vca_track(...)`, `add_master_track(...)`, `add_midi_track(...)`, `add_instrument_track(...)`
- **Track access, positioning & removal:**
  - `ed.track(name_or_index) -> TrackEditor`
  - `ed.move_track(track, *, before=None, after=None, folder=UNSET, folder_position="end") -> Self`
  - `ed.reorder_tracks(ordered_tracks) -> Self` *(full session bijection enforcing folder contiguity)*
  - `ed.remove_tracks(tracks, *, cascade_folder_children=False) -> Self`
  - `ed.deselect_all_tracks() -> Self`
- **Buses, groups, markers, clips & timing:**
  - `ed.add_bus(name, *, format="Stereo", create_subpaths=True) -> BusHandle` / `ed.rename_bus(old_name, new_name)`
  - `ed.add_group(name, tracks, *, group_type="Mix/Edit", vca=None, active=True, attributes=None)` / `ed.modify_group(name, *, new_name=None, tracks=None, add_tracks=None, remove_tracks=None, vca=UNSET, group_type=None, active=None)` / `ed.delete_group(name)`
  - `ed.add_marker(name, *, at, comment="", color=None, ruler=0)` / `ed.delete_marker(number_or_name)`
  - `ed.create_subclip(source_clip, new_name, *, source_offset=0, length, sync_point=0)` / `ed.rename_clips(renames)`
  - `ed.set_tempo(...)` / `ed.set_meter(...)` / `ed.set_key_signature(...)` / `ed.set_timecode(fps=..., pull=...)` / `ed.set_transport(...)` / `ed.set_window_view(active_window=..., edit_scroll_y=...)` / `ed.set_session_settings(..., pan_depth_db=-3.0)` *(valid `pan_depth_db`: `-2.5`, `-3.0`, `-4.5`, `-6.0`)*
- **Output:** `ed.to_bytes() -> bytes` / `ed.save(output_path) -> PtxPatchResult` *(never pass the source path!)*

### `TrackEditor` & `ClipEditor`
- **Mixer & appearance:** `rename(new_name)`, `set_volume(db)`, `set_pan(left, right=None, *, overwrite_automation=False)`, `set_mute(bool)`, `set_solo(bool)`, `set_solo_safe(bool)`, `set_hidden(bool)`, `set_inactive(bool)`, `set_height(height)`, `set_color(color)`, `set_timebase(timebase)`, `set_user_delay(samples)`
- **Routing, folders & positioning:** `set_input(bus)`, `clear_input()`, `set_output(bus, *, additional=None)`, `set_folder(folder)`, `set_folder_open(bool)`, `move_before(anchor)`, `move_after(anchor)`
- **Sends & inserts:** `set_send(slot, bus=None, *, db=None, pre_fader=None, muted=None, inactive=None, pan_left=None, pan_right=None, overwrite_automation=False)`, `clear_send(slot)`, `set_insert(slot, plugin, *, preset=None, params=None, gain_db=None, sidechain_bus=None, multi_mono=False, bypassed=False, active=True)`, `set_insert_param(slot, param_name, value)`, `set_insert_state(slot, *, bypassed=None, active=None)`, `set_insert_sidechain(slot, sidechain_bus)`, `clone_insert_from(slot, source_track, source_slot, *, source_session=None, copy_sidechain=True, sidechain_bus=None, copy_automation=False, active=None, bypassed=None)`, `remove_insert(slot)`, `set_slot_a_trim(gain_db, *, activate_if_inactive=True, unbypass_if_bypassed=False, allow_auto_insert=True, preferred_plugin_id="auto", allow_donorless_synthesis=False)`
- **Media, playlists & automation:** `import_audio(audio_path, *, at=0, clip_name=None, source_offset=0, length=None, spot_to_bwf=False, session_dir=None)`, `add_playlist(playlist_name)`, `add_crossfade(*, at, length, pre_length=None, link="equal_power")`, `add_volume_node(at, db, *, timebase=None)`, `create_empty_clip_group(name, *, start, end)`, `group_clips(*, start, end, name)`, `dissolve_clip_group(name_or_start)`, `automate_volume/mute/pan/send/plugin(..., merge=False)`
- **`ClipEditor` (`tr.clip_at(position)`):** `set_gain(gain_db)`, `automate_gain(points, *, timebase="Samples", merge=False)`, `set_mute`, `set_color`, `set_loop`, `set_fade_in`, `set_fade_out`, `split(at)`, `split_with_crossfade(at, *, length, pre_length=None, link="equal_power")`, `keep_regions(regions, *, names=None)`, `relink_to(*, source_audio_path, new_audio_path, ...)`, `move_to`, `trim`, `duplicate_to`, `delete`

### Synthesis & Bundles (`PtxSessionBuilder`)
- Build fresh sessions programmatically (`PtxSessionBuilder(sample_rate=48000, bit_depth=24, tempo=120.0, pan_depth_db=-3.0)`) or round-trip declarative specs via `PtxSessionBuilder.from_spec(spec)` / `builder.to_spec()`.
- Export a self-contained session folder (`<dir>/<name>.ptx` + `Audio Files/`): `builder.save_bundle(output_dir, *, session_name=None, copy_audio=True)`.

## 5. AAX `0x1038` Plugin State Decoders

`decode_plugin_insert(ins: PtxInsert) -> dict[str, Any]` (in `ptxlib`) returns one of:
- **FabFilter Pro-Q 4 (`"decoder": "proq4"`):** `preset`, `instance_name`, `active_band_count`, `bands` (`[{band, enabled, freq_hz, gain_db, q_norm, shape, slope, placement, dynamic_range_db, ext_sidechain}]`)
- **SSL 4K E (`"decoder": "ssl_4ke"`):** `preset`, `key_params`, `all_params`
- **SSL Native Bus Compressor 2 (`"decoder": "ssl_bc2"`):** `preset`, `params` (includes `Attack_label`, `Release_label`, `Ratio_label`)
- **DMG Audio TrackLimit (`"decoder": "tracklimit"`):** `ceiling_db`, `parameters`, `controls`
- **Generic fallback (`"decoder": "generic"`):** `stock_parameters`, `subchunks`, `control_count`, `vc2_params`, `zip_json`, `ffbs_floats`

Supporting helpers:
- Top-level `ptxlib`: `insert_state_hash(ins, *, length=8)`, `register_plugin_decoder(name, fn)`, `unregister_plugin_decoder(name)`, `list_registered_plugin_decoders()`
- Low-level `ptxlib.lowlevel`: `extract_insert_state_containers(ins)`, `decode_vc2_xml(raw)`, `parse_vc2_xml_params(raw)`, `decode_zip_json(raw)`, `decode_ffbs_payload(raw)`, `decode_insert_parameters(ins)`

## 6. Copy-Pasteable Patterns

### Pattern A: Routing, Solo Safe, Pan & VCA Nesting Inspection
```python
from ptxlib import PtxSession

sess = PtxSession.open("Template.ptx")
graph = sess.routing_graph(include_sends=True, include_sidechains=True, include_vcas=True)
print("Orphan buses:", graph.orphan_buses)

for t in sess.tracks:
    out = t.main_output.name if t.main_output else "-"
    vcas = [v.name for v in sess.vcas_for_track(t)]
    if len(vcas) > 1:
        print(f"MULTI-VCA: {t.name} controlled by {vcas}")
    if t.track_type in ("Aux", "RoutingFolder") and not t.is_solo_safe:
        print(f"NOT SOLO-SAFE: {t.name} ({t.track_type}) -> {out}")
    if t.format == "Stereo" and (t.pan_left != -100 or t.pan_right != 100):
        print(f"NON-WIDE STEREO PAN: {t.name} pan=({t.pan_left}, {t.pan_right})")
```

### Pattern B: Safe Single-Pass Programmatic Patch (Immutable Source + Full Verification)
```python
from collections import Counter
import hashlib
from pathlib import Path
from ptxlib import PtxSession, verify_directory_0002
from ptxlib.lowlevel import atomic_write_bytes

src = Path("Template.ptx")
dst = src.with_name(f"{src.stem}_updated{src.suffix}")
assert dst.resolve() != src.resolve() and not dst.exists()

before_sha = hashlib.sha256(src.read_bytes()).hexdigest()
sess = PtxSession.open(src)
orig_warnings = list(sess.warnings)

with sess.edit() as ed:
    bus = ed.add_bus("BUS-PERC", format="Stereo")
    perc = ed.add_routing_folder(
        "PERC", format="Stereo", after="DRUMS", output=bus, color=sess.track("DRUMS").color_index,
    )
    perc.set_solo_safe(True)
    ed.track("MIX-BUS").set_slot_a_trim(-1.0)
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
from ptxlib import PtxInsert, register_plugin_decoder
from ptxlib.lowlevel import decode_vc2_xml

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
