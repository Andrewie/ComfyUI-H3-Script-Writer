# ComfyUI-H3-Script-Writer

A ComfyUI custom node suite for authoring, managing, and rendering multi-segment **MiniMax H3** video production scripts (`.md`, plus legacy `.txt` import).

Designed around an interactive **Draft → Review → Accept & Save → Production** loop, the suite lets you define a project-wide pool of reference assets once, override active assets and weights per segment, write structured 6-section H3 prompts with semantic `<Alias>` tags that automatically compile to `<Picture N>`, `<Video N>`, and `<Audio N>`, and save all edits across every segment back to a human-readable Markdown script file on disk.

---

## Nodes Included

| Node | Display Name | Category | Purpose |
| :--- | :--- | :--- | :--- |
| `H3_ReferenceRegistry` | **MiniMax H3 Reference Registry** | `MiniMax_H3/ScriptWriter` | Project-wide dynamic registry (`asset_1`..`asset_N` unlimited sockets) for `IMAGE`, `VIDEO`, `AUDIO`, `LORA`, and `REFMOD` assets with semantic `<Alias>` names, default ON/OFF states, default slot assignments (`Auto`, `@1`..`@9` for images, `@1`..`@3` for video/audio), and default LoRA/RefMod weights. |
| `H3_ReferenceEntry` | **MiniMax H3 Reference Entry** | `MiniMax_H3/ScriptWriter` | Optional typed wrapper node for explicitly tagging an upstream `IMAGE`, `VIDEO`, `AUDIO`, `LORA_STACK`, `REFMOD`, or `H3_REF_MODS` input (or picking a local LoRA) with an alias and weight before feeding into the Registry. |
| `H3_SegmentOverride` | **MiniMax H3 Segment Override** | `MiniMax_H3/ScriptWriter` | Per-segment override matrix. Inherits defaults from the Registry and lets you toggle any asset (`Inherit`, `ON (Auto)`, `OFF`, or `@1`..`@9` / `@1`..`@3` for media) or override LoRA/RefMod weights for the active segment. |
| `H3_ScriptWriter` | **MiniMax H3 Script Writer** | `MiniMax_H3/ScriptWriter` | Master `.md` / legacy `.txt` script loader and Markdown saver, 6-section H3 prompt editor with clickable live `<Alias> → Slot` tag pills, transport buttons (`Load Script`, `Generate Draft`, `Retry`, `Retry (Random Seed)`, `Accept & Save`), automatic LoRA patching (`model`/`clip`), `refmod_stack` assembly, and deterministic output routing. |
| `H3SegmentParser` | **MiniMax H3 Segment Parser** | `MiniMax_H3/Utils` | Standalone parser node for disk-referenced `.txt` segment scripts or inline segment text. |
| `SafePreviewImage` | **Safe Preview Image** | `MiniMax_H3/Utils` | Preview image node that safely ignores `None` (unconnected/inactive) image slots without crashing. |

---

## Key Features

- **Semantic `<Alias>` Tag Compilation**: Write `<Jonathan_Portrait>` or `<Cabin_Foyer>` inside any of the 6 H3 prompt sections (`subject_definitions`, `summary`, `retention_analysis`, `detailed_description`, `overall_soundscape`, `non_diegetic_music`). Active assets resolve into contiguous hardware slots (`ref_image_1..9`, `ref_video_1..3`, `ref_audio_1..3`) and compile `<Alias>` tags into `<Picture 1..9>`, `<Video 1..3>`, and `<Audio 1..3>`.
- **Live Tag Helper Pill Bar**: Shows active references and their resolved slot numbers in real time (`<Jonathan_Portrait> → Picture 1`). Click any pill to insert `<Alias>` (or `Shift+Click` to insert the resolved slot tag such as `<Picture N>`, `<Video N>`, or `<Audio N>`); warning pills highlight any `<Alias>` referenced in the prompt that is currently `OFF`.
- **Two-Pass Deterministic Slot Packing**:
  - **Pass 1**: Explicit pinned overrides and defaults (`@1`..`@9` for images, `@1`..`@3` for video/audio).
  - **Pass 2**: Any collided `@N` pins, followed by Header `Auto` defaults, followed by Segment `ON (Auto)` overrides, packed sequentially into the lowest remaining open slots.
- **Draft vs. Production Workflow**:
  - **Generate Draft**: Sets `mode = "Draft"`, increments `run_nonce` (bypassing ComfyUI cache), and queues generation at `draft_res` (e.g. `640x360`) and `draft_steps` (e.g. `15`).
  - **Retry / Retry (Random Seed)**: Keeps the current seed/mode or rolls a new JS-safe 50-bit random seed in Draft mode and increments `run_nonce`.
  - **Accept & Save**: Saves the entire script (`# HEADER` and all `# SEGMENT <N>` blocks, including multi-segment edits, overrides, seeds, titles, durations, and prompts) to disk and switches `mode` to `Production` (`prod_res`, `prod_steps`).
- **Copy on `+ New Segment`**: Selecting `+ New Segment` in the segment dropdown automatically copies the previous segment (title, duration, seed, CFG, reference overrides, and all 6 prompt sections) as the starting point for the next scene.
- **MiniMax H3 Frame Grid Snapping**: Automatically computes `frame_count` snapped to the MiniMax H3 valid frame grid (`17k + 5` at 24 fps, e.g. `8s → 192 frames`, `10s → 243 frames`) alongside a raw `duration` (`INT` seconds) output.

---

## Installation

Clone this repository into your `ComfyUI/custom_nodes/` folder:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/Andrewie/ComfyUI-H3-Script-Writer.git
```

Restart ComfyUI and refresh your browser tab. No additional Python packages are required beyond standard ComfyUI dependencies.

---

## Repository Contents

- [`__init__.py`](./__init__.py) — ComfyUI node mappings, web extension export, and standalone `H3SegmentParser` / `SafePreviewImage` nodes.
- [`h3_script_core.py`](./h3_script_core.py) — Markdown and legacy `.txt` AST parser, Markdown serializer, slot resolver, prompt compiler, Script Writer node classes, and local `/h3_writer/*` endpoints.
- [`web/js/h3_state_sync.js`](./web/js/h3_state_sync.js) — Frontend state bus, Reroute-aware graph link traversal, and JS slot resolution mirror.
- [`web/js/h3_writer_ui.js`](./web/js/h3_writer_ui.js) — Custom LiteGraph DOM interfaces for Registry, Segment Override, and Script Writer.
- [`example_script.md`](./example_script.md) — Complete 3-segment example script in canonical `.md` format for `H3_ScriptWriter`.
- [`example_script.txt`](./example_script.txt) — Complete 3-segment example script in legacy `.txt` format for `H3SegmentParser` and legacy import.
- [`prompt_guidelines.md`](./prompt_guidelines.md) — MiniMax H3 prompt architecture and reference syntax guide.
- [`DEVELOPMENT_SPECIFICATION.md`](./DEVELOPMENT_SPECIFICATION.md) — Technical architecture specification.
- [`LICENSE`](./LICENSE) — MIT License.

---

## License

Released under the [MIT License](./LICENSE).
