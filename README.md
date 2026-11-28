# FM-1 Control Mapper

An interactive schematic of the **M-Vave FM-1** hardware panel for documenting
what every control does in a firmware — page by page.

**Live:** https://yakov.khalinsky.com/fm-1-control-mapper/

The FM-1's controls change meaning from page to page in most firmwares, which
makes them hard to document, hard to explain, and hard to brief to an AI
assistant. This tool puts the whole panel on one page — screen, buttons,
encoders, knobs and the full 27-key bed — and lets you attach a label, a
function description and notes to every control, per page. Every control has a
stable ID (`btn.play`, `enc.algorithm`, `knob.k1`, `key.w3`, …) so humans and
AIs can refer to the same physical control unambiguously.

It is a single static HTML file. No build step, no server, no account.

## Use it

- Click any control to edit what it does on the current page. Assigned
  controls sit lit and labelled; unassigned controls are dim — and still
  clickable. Every one of the 49 controls is editable on every page.
- Add, rename and describe pages to match your firmware's structure.
- **Save JSON** downloads the whole control map as a `.json` file.
  **Load JSON** reads one back (file picker or paste). The JSON file is the
  canonical store — edits also autosave in your browser as a convenience.

## Work with an AI

Three exports/imports are designed for AI-assisted firmware work:

- **AI format** (in the app) shows the JSON schema. Paste it to an AI
  assistant and it can author a valid control map you can load straight in —
  the fastest way to explain an AI-generated UI.
- **AI brief** copies one self-contained text block: the FM-1 layout
  reference (every control, its ID and position), your current assignments,
  and which controls are still free on each page. Paste it into a chat and
  then say things like "put swing on `enc.algorithm` on MAIN".
- **Cheat sheet** renders a clean documentation view grouped by page, with a
  Markdown export for READMEs and wikis.

## Host it with your own map

Serve `index.html` from any static host. To open with your firmware's map
preloaded:

- Put a file named **`control-map.json`** next to `index.html` — a first
  visit loads it automatically; or
- Link with a query parameter: `index.html?map=path/to/your-map.json`.

## Examples

[`examples/melodrum-v1.5.json`](examples/melodrum-v1.5.json) is the complete
control map for [Melodrum](https://github.com/yakovkhalinsky/melodrum-fm1)
v1.5 (96 assignments across 7 pages) — the same map the app ships as its
built-in demo. Load it, or use it as a template for your own firmware.

Five more examples are transcribed from the public documentation of the
most-installed firmwares on [The Firmware Hub](https://thefirmwarehub.com)
(installs from the hub catalogue, 28 Nov 2026). Each link opens the live
mapper with that map loaded:

| Firmware | Author | Version | Installs | Assignments | Map |
|----------|--------|---------|----------|-------------|-----|
| SLOOP | isod89 | 2.8.5 | 15,907 | 463 across 56 pages | [sloop.json](examples/sloop.json) · [open in the mapper](https://yakov.khalinsky.com/fm-1-control-mapper/?map=examples/sloop.json) |
| Skiff | illuminus5 | 2.7.2 | 8,158 | 350 across 42 pages | [skiff.json](examples/skiff.json) · [open in the mapper](https://yakov.khalinsky.com/fm-1-control-mapper/?map=examples/skiff.json) |
| Felucca | Leo Kuroshita (Hügelton) | 1.8.4 | 5,756 | 150 across 19 pages | [felucca.json](examples/felucca.json) · [open in the mapper](https://yakov.khalinsky.com/fm-1-control-mapper/?map=examples/felucca.json) |
| AMB-1 | Charles Vestal | 1.3.2 | 4,820 | 65 across 8 pages | [amb-1.json](examples/amb-1.json) · [open in the mapper](https://yakov.khalinsky.com/fm-1-control-mapper/?map=examples/amb-1.json) |
| FMini-1 | Ruppert | 2.6.0 | 4,355 | 100 across 17 pages | [fmini-1.json](examples/fmini-1.json) · [open in the mapper](https://yakov.khalinsky.com/fm-1-control-mapper/?map=examples/fmini-1.json) |

These five are documentation transcriptions, not official maps: only
behaviour stated in each firmware's own guide/manual is mapped, so
undocumented controls are left free and a few entries carry notes where
the source docs are ambiguous. Corrections from the firmware authors are
very welcome.

## The JSON format

```json
{
  "format": "fm1-control-map",
  "version": 1,
  "name": "My Firmware",
  "firmware": "v1.0",
  "description": "What this firmware is.",
  "pages": [
    { "id": "global", "name": "Global", "description": "Always-on controls." },
    { "id": "main", "name": "MAIN", "description": "The home page." }
  ],
  "assignments": {
    "main": {
      "knob.k1": { "label": "Density", "fn": "How many notes play.", "notes": "Optional." }
    }
  }
}
```

Assignments are keyed by page ID, then by control ID. `label` is the short
text shown on the control; `fn` describes what it does; `notes` is optional.
The app validates files on load and reports anything it doesn't recognise.

## Licence

MIT — see [LICENSE](LICENSE).
