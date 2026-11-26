# Tasks Lucide Icons

Replaces the emoji markers rendered by the Obsidian Tasks plugin with clean Lucide SVG icons and custom colors in Live Preview, Reading View, and sidebars.

## Features

- Built-in mappings for Tasks date emojis, priorities, recurrence, task ID, edit/postpone icons, and checkbox statuses.
- Custom regex rules: replace matched text with a Lucide icon, or wrap it in a CSS class for your own snippets.
- Icon picker with built-in Lucide icon IDs and adjustable colors.
- Optional **Mute completed tasks** mode to fade completed task rows.
- Settings are live: changes re-render visible task rows without a reload.
- Does not modify the Tasks plugin or your Markdown; it only restyles rendered task rows.

## Usage / Requirements

Enable the plugin, then open **Settings → Tasks Lucide Icons**. Core emoji mappings are preloaded and can be toggled or recolored. Add custom rules for your own emoji or regex patterns. The plugin is designed for Markdown task lines rendered by the Obsidian Tasks plugin. No desktop-only requirement.

## Installation

### Install with BRAT (recommended)

1. Install and enable **BRAT** (`Obsidian42 - BRAT`) from **Settings → Community plugins → Browse**.
2. Open the Command Palette (`Cmd/Ctrl + P`) and run **BRAT: Add a beta plugin for testing**.
3. Paste `https://github.com/ms3056/tasks-lucide-icons`.
4. Leave the version on **Latest version** and click **Add Plugin**.
5. Go to **Settings → Community plugins**, refresh if needed, and enable **Tasks Lucide Icons**.

### Manual installation

Download `main.js`, `manifest.json`, and `styles.css` (if present) from the [latest GitHub release](https://github.com/ms3056/tasks-lucide-icons/releases), copy them into `<Vault>/.obsidian/plugins/tasks-lucide-icons/`, then enable **Tasks Lucide Icons** in **Settings → Community plugins**.

## License & Attribution

This plugin is licensed under the [MIT License](./LICENSE). It bundles Lucide icon paths; see [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md) for the upstream Lucide ISC license and the Feather-derived MIT notice.
