# UI Style Studio

A browser tool for designing consistent buttons, form controls, cards, messages, dialogs, tabs and tables and handing them to [Claude Code](https://claude.com/claude-code). Adjust the settings, check the live preview, then copy one export that contains the rules, the CSS and HTML examples.

**Live page:** https://blex01000001.github.io/ui-style-studio/

![UI Style Studio with the table preview on top, the component list and settings in the middle and the export at the bottom](docs/screenshot.png)

The controls and the exported instructions are in Traditional Chinese. The preview text can be switched between Chinese and English.

## Features

- **Fourteen components:** buttons (按鈕), toggle switches (開關), segmented buttons (分段按鈕), text inputs (輸入框), selects (下拉選單), checkboxes and radio buttons (勾選框與單選鈕), sliders (滑桿), cards (卡片), badges (標籤), alerts and toasts (提示訊息), progress bars (進度條), dialogs (對話框), tabs (頁籤) and tables (表格), each with its own settings, presets and export.
- **Three button types:** primary, secondary and danger, each with its own colors.
- **Separate colors** for on and off switches, for selected and unselected options and tabs, for normal and invalid fields, and for each type of badge, alert and progress bar.
- **Live preview:** the states of each component, such as hover, focus, error and disabled, plus three sizes, on light and dark backgrounds.
- **Adjustable styles:** text, size, spacing, border, corner radius, colors, shadow and interaction effects.
- **Presets:** six built-in styles per component, and you can save your own.
- **Three exports:** full instructions for Claude Code, CSS only, or JSON settings that can be imported again later.

## Usage

1. Open the [live page](https://blex01000001.github.io/ui-style-studio/), choose a component (元件), and pick a preset (預設風格).
2. Choose a setting group and adjust it on the right. In the color section (顏色), choose which button type or state you are editing.
3. Keep the 完整說明 tab selected and click 複製 to copy.
4. Paste the result into Claude Code in the project you want to style.

Each component is exported on its own. The export asks Claude Code to save the CSS as its own file, such as `buttons.css` or `inputs.css`, load it once for the whole site, and move the existing elements to the new classes. To change the style later, export again and replace the whole file.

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

### Text input and select classes

Both work the same way. Replace `input` with `select` in every class name for a select.

| Class | Purpose |
| --- | --- |
| `input` | The `<input>` or `<textarea>` itself |
| `input-field` | Wrapper around the label, the field and its message |
| `input-label`, `input-hint`, `input-error` | Label, help text and error message |
| `input-sm`, `input-lg` | Small and large sizes |

`aria-invalid="true"` on the field turns on the error colors.

```html
<div class="input-field">
  <label class="input-label" for="phone">Phone</label>
  <input class="input" type="tel" id="phone" aria-invalid="true" aria-describedby="phone-error">
  <p class="input-error" id="phone-error">Enter 10 digits</p>
</div>
```

### Checkbox and radio button classes

| Class | Purpose |
| --- | --- |
| `checkbox`, `radio` | The native checkbox or radio button |
| `check-label` | Label that holds the control and its text |
| `check-group`, `check-legend` | `<fieldset>` and `<legend>` of a group |
| `check-sm`, `check-lg` | Small and large sizes, added to the label |

```html
<label class="check-label"><input class="checkbox" type="checkbox" name="agree">I agree</label>
```

### Slider classes

The filled part of the track follows `--slider-pos`, a number from 0 to 1. The export includes the short script that keeps it up to date.

| Class | Purpose |
| --- | --- |
| `slider` | The native range input |
| `slider-field` | Wrapper around the label, the value and the slider |
| `slider-label`, `slider-value` | Label and current value |
| `slider-sm`, `slider-lg` | Small and large sizes |

```html
<div class="slider-field">
  <label class="slider-label" for="volume">Volume</label>
  <output class="slider-value" for="volume">60</output>
  <input class="slider" type="range" id="volume" min="0" max="100" value="60">
</div>
```

### Card classes

| Class | Purpose |
| --- | --- |
| `card` | The card itself |
| `card-link` | Added to an `<a class="card">` when the whole card is one link |
| `card-media` | Full-width image, always the first element in the card |
| `card-title`, `card-text`, `card-footer` | Title, text and bottom row |
| `card-sm`, `card-lg` | Small and large sizes |

```html
<a class="card card-link" href="/events/market">
  <img class="card-media" src="market.jpg" alt="Market stalls by the river" width="640" height="360">
  <h3 class="card-title">Weekend market</h3>
  <p class="card-text">Starts Saturday at 10:00</p>
</a>
```

### Badge classes

Every badge uses `badge` plus one type.

| Class | Purpose |
| --- | --- |
| `badge-neutral`, `badge-info`, `badge-success`, `badge-warning`, `badge-danger` | Types |
| `badge-dot` | Shows a dot before the text |
| `badge-sm`, `badge-lg` | Small and large sizes |

```html
<span class="badge badge-success badge-dot">Paid</span>
```

### Alert and toast classes

Every alert uses `alert` plus one type. The CSS adds the icons. The export includes a short script that shows and closes toasts.

| Class | Purpose |
| --- | --- |
| `alert-info`, `alert-success`, `alert-warning`, `alert-danger` | Types |
| `alert-body`, `alert-title`, `alert-text` | Wrapper around the text, title and text |
| `alert-close` | Close button |
| `alert-sm`, `alert-lg` | Small and large sizes |
| `toast`, `toast-region` | A floating alert, and the one container that holds them |

```html
<div class="alert alert-danger" role="alert">
  <div class="alert-body">
    <p class="alert-title">Upload failed</p>
    <p class="alert-text">The file is over 10 MB. Compress it and try again.</p>
  </div>
  <button class="alert-close" type="button" aria-label="Close"></button>
</div>
```

### Progress bar classes

Leave out `value` when the progress is unknown, and the bar shows a moving block instead.

| Class | Purpose |
| --- | --- |
| `progress` | The native `<progress>` element |
| `progress-success`, `progress-danger` | Finished and failed |
| `progress-field`, `progress-label`, `progress-value` | Wrapper, label and progress text |
| `progress-sm`, `progress-lg` | Small and large sizes |

```html
<div class="progress-field">
  <label class="progress-label" for="upload">Uploading photos</label>
  <span class="progress-value">60%</span>
  <progress class="progress" id="upload" max="100" value="60"></progress>
</div>
```

### Dialog classes

A dialog is a native `<dialog>` opened with `showModal()`. The export includes a short script that opens it from `data-modal-open` buttons and closes it from `data-modal-close` buttons.

| Class | Purpose |
| --- | --- |
| `modal` | The `<dialog>` itself |
| `modal-header`, `modal-body`, `modal-footer` | Title row, scrolling content and button row |
| `modal-title`, `modal-close` | Title and close button |
| `modal-sm`, `modal-lg` | Small and large sizes |

```html
<button class="btn btn-danger" type="button" data-modal-open="delete-project">Delete project</button>

<dialog class="modal" id="delete-project" aria-labelledby="delete-project-title">
  <div class="modal-header">
    <h2 class="modal-title" id="delete-project-title">Delete this project?</h2>
    <button class="modal-close" type="button" aria-label="Close" data-modal-close></button>
  </div>
  <div class="modal-body"><p>Its 12 files are deleted too. You cannot undo this.</p></div>
  <div class="modal-footer">
    <button class="btn btn-secondary" type="button" data-modal-close autofocus>Cancel</button>
    <button class="btn btn-danger" type="button">Delete</button>
  </div>
</dialog>
```

### Tab classes

The export includes the script that switches the content by mouse and keyboard.

| Class | Purpose |
| --- | --- |
| `tabs` | Wrapper around the tabs and their content |
| `tabs-list`, `tab` | Row of tabs, and one tab |
| `tabs-panel` | Content of one tab |
| `tabs-sm`, `tabs-lg` | Small and large sizes, added to the wrapper |

```html
<div class="tabs">
  <div class="tabs-list" role="tablist" aria-label="Project">
    <button class="tab" type="button" role="tab" id="tab-overview" aria-controls="panel-overview" aria-selected="true">Overview</button>
    <button class="tab" type="button" role="tab" id="tab-members" aria-controls="panel-members" aria-selected="false" tabindex="-1">Members</button>
  </div>
  <div class="tabs-panel" role="tabpanel" id="panel-overview" aria-labelledby="tab-overview" tabindex="0">8 tasks done this week</div>
  <div class="tabs-panel" role="tabpanel" id="panel-members" aria-labelledby="tab-members" tabindex="0" hidden>5 members</div>
</div>
```

### Table classes

A row is highlighted while its `table-check` checkbox is checked. `aria-sort` on the header sets the direction of the sort arrow; sorting itself stays in your project.

| Class | Purpose |
| --- | --- |
| `table-wrap` | Wrapper with the border, which scrolls sideways when the table is too wide |
| `table` | The `<table>` itself |
| `table-num` | Right-aligned number column |
| `table-sort` | Sort button inside a header |
| `table-check` | Checkbox that selects the row |
| `table-empty` | Message shown when there is no data |
| `table-sm`, `table-lg` | Small and large sizes |

```html
<div class="table-wrap">
  <table class="table" aria-label="Orders">
    <thead><tr><th scope="col">Order</th><th class="table-num" scope="col">Amount</th></tr></thead>
    <tbody><tr><th scope="row">1042</th><td class="table-num">4,200</td></tr></tbody>
  </table>
</div>
```

### Good to know

- The font setting only affects the preview. The exported CSS inherits the font of your project.
- Your current settings and saved styles are stored in this browser only. Copy the JSON settings (JSON 設定) to back them up or move them to another browser.

## Development

The whole tool is one file, `index.html`, with no dependencies to install and no build step. Open it in a browser to run it locally. Preview fonts load from Google Fonts, so the preview uses fallback fonts when you are offline.

To add a component, write an object like `BUTTON`, `SWITCH` or `SEGMENTED` in `index.html` and list it in `COMPONENTS`. The comment above them describes each field. Text inputs and selects share their settings and rules through `fieldComponent`, and badges and alerts share the palettes in `TONES`. A component can list others in `uses` to show them in its preview, as dialogs do with buttons.

GitHub Pages publishes the site from the root of the `main` branch.
