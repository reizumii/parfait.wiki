A comprehensive list of all Parfait preferences that can be changed in `about:config`.

## Common key points

Before configuring Parfait, these key points should hopefully answer some of your concerns.

- **Preferences resetting**: Make sure to delete the `user.js` file in your profile directory before making your own changes.
- **Sidebar size**: As Firefox doesn't have a variable for sidebar width, you have to [choose between five sizes](#sidebar), or [set your own size](Custom-configuration#Sidebar-width) in `custom.css`.
- **Browser background**: Very customizable! From using your accent color, controlling contrast and opacity, and gradients. See the [Background](#background) section.
- **Firefox preferences**: Yes, Parfait supports core preferences like browser density (e.g., compact and touch), and other stuff to an extent.

## Configuration

All preferences listed without an explicit type and value are booleans (`true` or `false`).

All the available Parfait preferences always start with `parfait`.

### General

- `parfait.animations.enabled` - disables Parfait-specific animations.
  - Parfait already adapts to the system setting of reducing motion. If you have reduced motion enabled, ignore this setting.
- `parfait.theme.roundness.preset` - changes the rounded corners in the browser interface.
  - Type: **Number**
  - Values:
    - `0` - automatic (based on operating system)
    - `1` - medium, recommended for macOS and Linux (GNOME).
    - `2` - small, recommended for Windows.
- `parfait.theme.blur.enabled` - enables background blur for elements like the floating sidebar and address bar.
  - Note: This preference might impact your browser performance, and can cause site rendering issues.
  - In addition, some sites might bleed on the rounded edges of the browser container.
- `parfait.theme.borderless` - removes gaps around the browser content.

### Traffic lights

- `parfait.traffic-lights.enabled` - enables macOS-like traffic lights styling for the window buttons and moves it to the left (Windows and Linux only).
- `parfait.traffic-lights.mono` - uses inactive styling for the traffic lights.
  - On macOS, this only works in floating unified sidebar.

### Background

- `parfait.background.accent-color` - uses your system accent color as the browser background.
- `parfait.background.accent-color.opacity` - controls the opacity of your browser background. Higher number means less transparency/more opaque.
  - Type: **Number**
  - Values: `1`, `2`, `3`, `4`
- `parfait.background.accent-color.contrast` - controls the contrast of your browser background. Higher number means more contrast (closer to the target color).
  - Type: **Number**
  - Values: `1`, `2`, `3`, `4`
- `parfait.background.accent-color.gradient` - turns your accent color into a fading gradient.
- `parfait.background.transparent` - makes the browser window transparent. Useful for applying window effects like background blur on Linux.
  - You can also do the same thing with accent color by lowering the opacity value.

### Layout

- `parfait.layout.unified-sidebar` - enables the unified sidebar layout.
  - Moves your address bar to the left and auto-hides the top bar.
  - Floating unified sidebar only moves the traffic lights, sidebar, back, forward, and reload buttons. Support for other toolbar items not planned as this feature is already too hacky to implement in the first place.
- `parfait.layout.unified-sidebar.width.preset` - changes the width of the sidebar in `px`.
  - Type: **Number**
  - Values:
    - `1` (220), `2` (240), `3` (260), `4` (280), `5` (300)

### Toolbar

- `parfait.toolbar.sidebar-gutter` - adds margin between the sidebar button and back, forward, and refresh buttons.
  - Only works when the sidebar button is first in the order (excluding traffic lights).
  - Requires `parfait.layout.unified-sidebar` to be enabled.

### Address bar

- `parfait.urlbar.center-url` - puts the URL in the center.

### Tabs

- `parfait.tabs.groups.fx-colors-on-folders` - uses the tab group colors for the groups.

### New tab

> Note: Only works on the Firefox New Tab page.

- `parfait.new-tab.logo.preset` - changes the logo in the New Tab page.
  - Type: **Number**
  - Values:
    - `0` (hidden), `1` (firefox), `2` (parfait) , `3` (parfait-uwu), `4` (parfait-mono)
- `parfait.new-tab.background.pattern` - enables the ability to use tiled patterns as backgrounds. When enabled, you can upload a custom image that is a tiling pattern and it will repeat as a background.
