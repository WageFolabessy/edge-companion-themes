# Horizon Companion Themes

Ten static Manifest V3 browser chrome themes for Microsoft Edge matched to the presets in [edge-minimal-newtab](https://github.com/WageFolabessy/edge-minimal-newtab). Each theme aligns the frame, tab strip, toolbar, and omnibox colors with its corresponding New Tab preset so there is no pure `#000000` or `#FFFFFF` glare at the top edge of the browser.

## Available themes

### Dark

- `dusk` — Dusk Horizon
- `obsidian` — Warm Charcoal
- `espresso` — Roast Espresso
- `forest` — Deep Moss
- `fjord` — Deep Fjord
- `mist` — Midnight Slate

### Light

- `warm-paper` — Warm Paper
- `cool-mist` — Cool Mist
- `sage-linen` — Sage Linen
- `warm-stone` — Warm Stone

## Installation in Microsoft Edge

1. Open `edge://extensions` in Microsoft Edge.
2. Enable **Developer mode** in the left sidebar.
3. Click **Load unpacked** and select one preset folder inside this repository (for example, `dusk`).
4. Edge keeps one active browser theme at a time. To switch presets, load another preset folder or remove the active companion theme under `edge://settings/appearance`.

> If you run Edge on Windows while keeping this repository inside WSL2, load the preset folder using its Windows UNC path (for example, `\\wsl.localhost\Ubuntu\home\<username>\...\edge-companion-themes\dusk`) or copy the selected preset folder to a local Windows directory.

## Notes

Chromium writes a `Cached Theme.pak` file inside an unpacked theme directory at runtime. That file is ignored via `.gitignore` so local browser caches stay out of version control.
