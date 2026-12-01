# Technical Specification: ComfyUI MiniMax H3 Script Writer Suite

## 1. System Architecture & Data Flow
The Script Writer suite consists of three primary interconnected nodes (plus an optional `H3_ReferenceEntry` helper node, alongside standalone `H3SegmentParser` and `SafePreviewImage` utilities in `__init__.py`) that manage a Structured Markdown (`.md`) script file (with legacy `.txt` import support). All Script Writer suite nodes are registered under category `MiniMax_H3/ScriptWriter`.

`[Asset Loaders / H3_ReferenceEntry]` ──► `[1. H3_ReferenceRegistry]` ──► `[2. H3_SegmentOverride]` ──► `[3. H3_ScriptWriter]` ──► `[MiniMax H3 Sampler / Conditioning]`

### Key Design Principles
1. **Single Source of Truth on Save:** `H3_ScriptWriter` owns `script_path`, in-memory multi-segment caching (`cachedAst`), and the `Accept & Save` action, serializing `# HEADER` and all `# SEGMENT <N>` blocks from `H3_ReferenceRegistry`, `H3_SegmentOverride`, and `H3_ScriptWriter` into the script file.
2. **Bidirectional Canvas Sync:** Selecting a segment or updating the registry dynamically synchronizes UI state between `H3_ReferenceRegistry`, `H3_SegmentOverride`, and `H3_ScriptWriter` via LiteGraph JS traversal (Reroute-aware) and the `H3StateSync` event bus.
3. **Diff-Only Segment Persistence:** `H3_SegmentOverride` displays all header assets defaulting to `Inherit`. Only rows whose state differs from `Inherit` or whose LoRA/RefMod weight is customized (`weight_inherited: false`) are serialized under `# SEGMENT <N> -> ## REFERENCES`.

---

## 2. Node Specifications

### Helper Node: `H3_ReferenceEntry` (`MiniMax H3 Reference Entry`)
Optional typed wrapper node producing an `H3_ASSET_ENTRY` payload for explicit typing, custom aliases, direct LoRA selection, or pre-adjusted weights before connecting to `H3_ReferenceRegistry`.
- **Required Widgets:**
  - `asset_type` (COMBO: `["AUTO", "IMAGE", "VIDEO", "AUDIO", "LORA", "REFMOD"]`, default `"AUTO"`).
  - `alias` (STRING).
  - `lora_name` (COMBO: `folder_paths` `loras` list, default `"(none)"`).
  - `strength_model` / `strength_clip` (FLOAT, `-10.0..10.0`, default `1.0`).
  - `weight` (FLOAT, `0.0..2.0`, default `1.0`).
- **Optional Input:**
  - `media` (`"IMAGE,VIDEO,AUDIO,LORA_STACK,REFMOD,H3_REF_MODS"`).
- **Outputs:**
  - `asset_entry` (`H3_ASSET_ENTRY`).

### Node 1: `H3_ReferenceRegistry` (`MiniMax H3 Reference Registry`)
Defines all available project assets and maps 1:1 to `# HEADER -> ## REGISTRY` in the script file.
- **Dynamic Inputs (`DynamicAssetOptionalDict` + JS `onConnectionsChange`):**
  - Accepts unlimited connections (`asset_1`, `asset_2`, ... `asset_N`) of type `"IMAGE,VIDEO,AUDIO,LORA_STACK,REFMOD,H3_REF_MODS,H3_ASSET_ENTRY"`.
  - Connecting a wire automatically spawns the next trailing `asset_<N+1>` input socket and prunes trailing disconnected sockets beyond `maxConnected + 1`.
- **Backing Widget:**
  - `registry_state` (STRING, default `"[]"`, hidden by custom DOM UI) storing the ordered JSON list of slot declarations.
- **Per-Slot Inline DOM Row (per connected input, sorted by `asset_N` index):**
  - **Type Badge:** `IMAGE` / `VIDEO` / `AUDIO` / `LORA` / `REFMOD` (clicking toggles `IMAGE` ↔ `VIDEO` when the upstream socket is an ambiguous image/frame batch).
  - `alias` (STRING): User-typed name (e.g., `Jonathan_Portrait`, `Cabin_Exterior`, `Anamorphic_Lens.safetensors`).
  - `default_active` (BOOLEAN `ON`/`OFF` button): Default ON/OFF state in Header.
  - `default_slot` (COMBO): `["Auto", "@1".."@9"]` for `IMAGE`, `["Auto", "@1".."@3"]` for `VIDEO`/`AUDIO`, disabled for `LORA`/`REFMOD`. Explicit `@N` pins reserve slots in Pass 1; remaining `Auto` entries pack sequentially into the lowest available slots in Pass 2.
  - `strength_model` / `strength_clip` / `weight` (FLOAT, shown only when input type is `LORA` or `REFMOD`).
- **Outputs:**
  - `registry_bus` (`H3_REGISTRY_BUS`): Python dict containing `{"assets": [...]}` with media payloads, aliases, inferred types, default active states, default slots, and default weights.

### Node 2: `H3_SegmentOverride` (`MiniMax H3 Segment Override`)
Populated dynamically from the connected `H3_ReferenceRegistry` (falling back to loaded script `header.registry` metadata when unconnected in the frontend) and synced with the active segment selected in `H3_ScriptWriter`.
- **Inputs & Backing Widget:**
  - `registry_bus` (`H3_REGISTRY_BUS` from `H3_ReferenceRegistry`).
  - `override_state` (STRING, default `"{}"`, hidden by custom DOM UI) storing the pruned JSON diff dictionary.
- **Dynamic Frontend UI (grouped by `IMAGE`, `VIDEO`, `AUDIO`, `LORA`, `REFMOD`):**
  - Each row contains:
    1. **Label:** `<Alias> (Header: ON @1)` / `(Header: OFF Auto)` for media, `<Alias> (Header: ON m=1.00, c=1.00)` for `LORA`, or `<Alias> (Header: ON w=1.00)` for `REFMOD`.
    2. **State Override (COMBO):** `["Inherit", "ON (Auto)", "OFF"]`, plus `@1..@9` for `IMAGE` or `@1..@3` for `VIDEO`/`AUDIO` (no `@N` options for `LORA`/`REFMOD`).
    3. **Weight Override (Sliders, only for `LORA` `-2.0..2.0` / `REFMOD` `0.0..1.5`):** Defaults to header strength. Includes a button labeled `"Inherited"` (disabled) when using header weight or `"Reset"` to revert `weight_inherited` back to `true`.
  - **Header Action Button:** `Reset All to Header Defaults` (clears all overrides back to `Inherit`).
- **Outputs:**
  - `segment_bus` (`H3_SEGMENT_BUS`): Combines `assets` from `registry_bus` with the per-segment `overrides` dictionary.

### Node 3: `H3_ScriptWriter` (`MiniMax H3 Script Writer`)
The master controller that loads/saves the `.md` (or legacy `.txt`) script, manages Draft vs. Production state, compiles the 6-section H3 prompt, patches LoRAs / builds RefMod stacks, and routes final outputs.
- **Optional Inputs:**
  - `segment_bus` (`H3_SEGMENT_BUS` from `H3_SegmentOverride`).
  - `model` (MODEL — if provided, automatically applies active segment LoRAs and outputs patched `MODEL`).
  - `clip` (CLIP — if provided, applies active segment LoRAs and outputs patched `CLIP`).
- **Standard & Hidden Widgets:**
  - `script_path` (STRING): Path to `.md` (or legacy `.txt`) script, validated strictly inside allowed ComfyUI workspace directories.
  - `segment_select` (COMBO): Dynamically populated list of segments (`1: Arrival at the Cabin`, `2: Unlocking the Front Door`, `+ New Segment`). Selecting `+ New Segment` commits edits on the current segment and deep-copies the previous segment (title, duration, seed, cfg, reference overrides, and all 6 prompt sections) into the new segment entry.
  - `segment_title` (STRING) & `duration_sec` (INT, `1..120`, default `8`).
  - `mode` (COMBO: `["Draft", "Production"]`).
  - `seed` (INT, `0..0xFFFFFFFFFFFFFFFF`, with ComfyUI `control_after_generate: False` enforced in backend & frontend).
  - `draft_res` (STRING: `"640x360"`), `prod_res` (STRING: `"1280x720"`).
  - `draft_steps` (INT: `15`), `prod_steps` (INT: `30`), `cfg` (FLOAT: `6.0`).
  - Hidden backing widgets: `run_nonce` (INT, used by `IS_CHANGED` for cache-busting) and the 6 prompt section `STRING` widgets.
- **Prompt Editor UI:**
  - 6 structured textareas with syntax quick-insert chips matching the MiniMax H3 schema:
    1. `subject_definitions`
    2. `summary`
    3. `retention_analysis`
    4. `detailed_description`
    5. `overall_soundscape`
    6. `non_diegetic_music`
  - Live Tag Helper Pill Bar: Displays clickable pills for active media slots (e.g., `<Jonathan_Portrait> → Picture 1`, `<Cabin_Foyer> → Picture 3`; Click inserts `<Alias>`, `Shift+Click` inserts the resolved slot tag such as `<Picture N>`, `<Video N>`, or `<Audio N>`), badges for active `LoRA` and `RefMod` weights, and `⚠ <Alias> is OFF` warning pills if the prompt references an inactive alias.
- **Transport Action Buttons (Frontend JS):**
  1. `Load Script`: Loads/reloads the script from `GET /h3_writer/load_script` and populates the UI.
  2. `Generate Draft`: Sets `mode = "Draft"`, increments `run_nonce`, calls `app.queuePrompt(0, 1)`.
  3. `Retry`: Keeps current `seed` and `mode`, increments `run_nonce`, calls `app.queuePrompt(0, 1)`.
  4. `Retry (Random Seed)`: Generates a new random 50-bit JS-safe seed (`2^50`) into the `seed` widget, sets `mode = "Draft"`, increments `run_nonce`, calls `app.queuePrompt(0, 1)`.
  5. `Accept & Save`:
     - Traverses upstream graph links (across Reroute nodes) to `H3_SegmentOverride` and `H3_ReferenceRegistry`.
     - Extracts metadata and all header asset declarations + default weights from `H3_ReferenceRegistry` (preserving existing header registry entries if disconnected).
     - Commits the active segment's overrides, `segment_title`, `seed`, `cfg`, `duration_sec`, and 6 prompt sections into `cachedAst.segments`.
     - Sends `{ script_path, registry_connected, header, segment, segments }` with the `X-H3-Writer-Token` CSRF header to `POST /h3_writer/save_all` to save the entire script (`# HEADER` and all `# SEGMENT <N>` blocks) atomically to disk.
     - Switches `mode` to `"Production"`.
- **Outputs (26 total):**
  - `clean_prompt` (`STRING`): Compiled 6-section prompt with `<Alias>` tags replaced by resolved `<Picture N>`, `<Video N>`, `<Audio N>` tags.
  - `model` (`MODEL`), `clip` (`CLIP`), `refmod_stack` (`"H3_REF_MODS,REFMOD_STACK,REFMOD"`).
  - `width` (`INT`), `height` (`INT`), `steps` (`INT`), `cfg` (`FLOAT`), `seed` (`INT`), `frame_count` (`INT`: `17k + 5` at 24fps), `duration` (`INT`: segment length in seconds).
  - `ref_image_1` .. `ref_image_9` (`IMAGE`, 9 slots).
  - `ref_video_1` .. `ref_video_3` (`"IMAGE,VIDEO"`, 3 slots, normalizing ComfyUI `VideoInput` objects to `[T, H, W, C]` tensors).
  - `ref_audio_1` .. `ref_audio_3` (`AUDIO`, 3 slots).

---

## 3. Cross-Node Synchronization Protocol (LiteGraph JS)

Implemented via `web/js/h3_state_sync.js` and `web/js/h3_writer_ui.js` (with transparent Reroute traversal via `findUpstreamNode` and `findDownstreamNodes`):

### Event 1: Registry Changed (`H3_ReferenceRegistry` -> `H3_SegmentOverride`)
Whenever a wire is connected/disconnected or an alias/default is edited on `H3_ReferenceRegistry`:
1. `H3_ReferenceRegistry` persists `registry_state`, emits `h3:registry_updated` with `{ registryNodeId, assets }` (each entry containing `slot_name`, `alias`, `type`, `default_active`, `default_slot`, `strength_model`, `strength_clip`, `weight`, `default_weight`), and directly notifies downstream `H3_SegmentOverride` nodes.
2. Connected `H3_SegmentOverride` nodes rebuild their UI rows while preserving existing overrides for matching aliases and recompute live slot previews.

### Event 2: Script Loaded & Segment Switched (`H3_ScriptWriter` -> `H3_SegmentOverride`)
- **On script load / `script_path` change / `Load Script`:** `H3_ScriptWriter` fetches the parsed AST from `GET /h3_writer/load_script` (and refreshes the session CSRF token) and populates `segment_select` and `cachedAst`.
- **When changing `segment_select`:** When `cachedAst` is already in memory, `H3_ScriptWriter` commits edits from the previously active segment into `cachedAst.segments` without re-fetching from disk, populates `segment_title`, `duration_sec`, `seed`, `cfg`, and the 6 prompt boxes for the selected segment (or copies the previous segment on `+ New Segment`), traverses upstream via `findUpstreamNode(node, "segment_bus", "H3_SegmentOverride")`, and calls `overrideNode.applySegmentState(segData.references, cachedAst.header.registry)`.
- `H3_SegmentOverride` resets to `Inherit`, then applies the segment's overrides (`ON (Auto)`, `OFF`, `@N`, and custom LoRA/RefMod floats).

### Event 3: Live Slot Preview (`H3_SegmentOverride` -> `H3_ScriptWriter`)
Whenever the user toggles an override, resets weights, or changes a `@N` slot in `H3_SegmentOverride`:
1. `H3_SegmentOverride` executes JS `resolveSegmentSlots` (matching Python `resolve_segment_assets` 1:1), emits `h3:slot_preview_updated` with `{ overrideNodeId, resolved }`, and pushes `resolved` (`{ slotMap, activePills, activeLoras, activeRefmods, allAliases }`) downstream to `H3_ScriptWriter`.
2. `H3_ScriptWriter` updates its Live Tag Helper Pill Bar immediately (including `⚠ <Alias> is OFF` warnings) before running any generation.

---

## 4. Markdown Serialization Format for LoRAs, RefMods & Slot Overrides

When `Accept & Save` writes to the `.md` file, it serializes `# HEADER` and all `# SEGMENT <N>` blocks canonically as follows:

```markdown
# HEADER
## METADATA
draft_res: 640x360
prod_res: 1280x720
draft_steps: 15
prod_steps: 30
cfg: 6.0

## REGISTRY
[IMAGE] @1 | Jonathan_Portrait | true
[IMAGE] @2 | Jonathan_Coat | true
[IMAGE] @3 | Cabin_Exterior | true
[IMAGE] auto | Cabin_Foyer | false
[IMAGE] auto | Brass_Latch_Closeup | false
[VIDEO] @1 | Step_Climb_Cam | true
[VIDEO] auto | Door_Glide_Cam | false
[AUDIO] @1 | Jonathan_Gravelly | true
[LORA] auto | Anamorphic_Lens.safetensors | true | model=0.75, clip=0.75
[REFMOD] auto | Depth_Control | false | weight=1.00

# SEGMENT 2
## SETTINGS
title: Unlocking the Front Door
duration: 10
seed: 89412301923
cfg: 6.0

## REFERENCES
# Only differences from HEADER are saved here:
Cabin_Exterior: false
Cabin_Foyer: @3
Step_Climb_Cam: false
Door_Glide_Cam: @1
Anamorphic_Lens.safetensors: true | model=0.50, clip=0.50
Depth_Control: true | weight=0.85

## PROMPT
subject_definitions:
...
```
