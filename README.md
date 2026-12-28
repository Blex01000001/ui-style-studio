# UI Style Studio

A browser tool for designing consistent buttons, toggle switches and segmented buttons and handing them to [Claude Code](https://claude.com/claude-code). Adjust the settings, check the live preview, then copy one export that contains the rules, the CSS and HTML examples.

**Live page:** https://blex01000001.github.io/ui-style-studio/

![Button Style Studio with the segmented button preview on top, the component list and settings in the middle and the export at the bottom](docs/screenshot.png)

The controls and the exported instructions are in Traditional Chinese. The preview text can be switched between Chinese and English.

## Features

- **Three components:** buttons (按鈕), on/off toggle switches (開關) and segmented buttons (分段按鈕) for picking one of a few joined options, each with its own settings, presets and export.
- **Three button types:** primary, secondary and danger, each with its own colors.
- **Separate colors** for on and off switches, and for selected and unselected options.
- **Live preview:** default, hover, pressed, focus and disabled states, plus three sizes, on light and dark backgrounds.
- **Adjustable styles:** text, size, spacing, border, corner radius, colors, shadow and interaction effects.
- **Presets:** six built-in styles per component, and you can save your own.
- **Three exports:** full instructions for Claude Code, CSS only, or JSON settings that can be imported again later.

## Usage

1. Open the [live page](https://blex01000001.github.io/ui-style-studio/), choose a component (元件), and pick a preset (預設風格).
2. Choose a setting group and adjust it on the right. In the color section (顏色), choose which button type or state you are editing.
3. Keep the 完整說明 tab selected and click 複製 to copy.
4. Paste the result into Claude Code in the project you want to style.

Each component is exported on its own. The export asks Claude Code to save the CSS as `buttons.css`, `switches.css` or `segmented.css`, load it once for the whole site, and move the existing elements to the new classes. To change the style later, export again and replace the whole file.

### Button classes

Every button uses `btn` plus one type. Add a size class only when needed.

| Class | Purpose |
| --- | --- |
| `btn-primary` | The most important action, such as Save |
| `btn-secondary` | Supporting actions, such as Cancel |
| `btn-danger` | Destructive actions, such as Delete |
| `btn-sm`, `btn-lg` | Small and large sizes |

```html
<button class="btn btn-primary" type="submit">Save</button>
<button class="btn btn-secondary btn-sm" type="button">Cancel</button>
<button class="btn btn-danger" type="button" disabled>Delete</button>
```

### Toggle switch classes

A switch is a native checkbox, so it works in forms and with the keyboard without any script.

| Class | Purpose |
| --- | --- |
| `switch` | The switch itself |
| `switch-label` | Label that holds the switch and its text |
| `switch-sm`, `switch-lg` | Small and large sizes |

```html
<label class="switch-label">
  <input class="switch" type="checkbox" role="switch" checked>
  Autosave
</label>
```

### Segmented button classes

Use radio buttons to pick a value. To switch the content shown below, use `role="tablist"` with `<button role="tab">` options instead; the export covers both.

| Class | Purpose |
| --- | --- |
| `segmented` | Wrapper around the options |
| `segmented-item` | One option |
| `segmented-sm`, `segmented-lg` | Small and large sizes, added to the wrapper |

```html
<div class="segmented" role="radiogroup" aria-label="Range">
  <label class="segmented-item"><input type="radio" name="range" value="day" checked>Day</label>
  <label class="segmented-item"><input type="radio" name="range" value="week">Week</label>
</div>
```

### Good to know

- The font setting only affects the preview. The exported CSS inherits the font of your project.
- Your current settings and saved styles are stored in this browser only. Copy the JSON settings (JSON 設定) to back them up or move them to another browser.

## Development

The whole tool is one file, `index.html`, with no dependencies to install and no build step. Open it in a browser to run it locally. Preview fonts load from Google Fonts, so the preview uses fallback fonts when you are offline.

To add a component, write an object like `BUTTON`, `SWITCH` or `SEGMENTED` in `index.html` and list it in `COMPONENTS`. The comment above them describes each field.

GitHub Pages publishes the site from the root of the `main` branch.
