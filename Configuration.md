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

- `parfait.theme.roundness.preset` - changes the rounded corners in the browser interface.
  - Type: **Number**
  - Values:
    - `0` - automatic (based on operating system)
    - `1` - medium, recommended for macOS and Linux (GNOME).
    - `2` - small, recommended for Windows.
- `parfait.theme.blur.enabled` - enables background blur for elements like the floating sidebar and address bar.
  - Note: This preference might impact your browser performance.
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

### Toolbar

- `parfait.toolbar.sidebar-avatar` - turns the Customize Sidebar icon button into your Firefox Account avatar.
  - Requires a Firefox account signed in to your profile for it to work.
  - This is a visual change, clicking it still opens the Customize Sidebar panel.

### Layout

- `parfait.layout.unified-sidebar` - enables the unified sidebar layout.
  - Moves your address bar to the left and auto-hides the top bar.
  - Floating unified sidebar only moves the traffic lights, sidebar, back, forward, and reload buttons. Support for other toolbar items not planned as this feature is already too hacky to implement in the first place.
- `parfait.layout.unified-sidebar.width.preset` - changes the width of the sidebar in `px`.
  - Type: **Number**
  - Values:
    - `1` (220), `2` (240), `3` (260), `4` (280), `5` (300)

### Address bar

- `parfait.urlbar.center-url` - puts the URL in the center.

### New tab

> Note: Only works on the Firefox New Tab page.

- `parfait.new-tab.logo` - changes the logo in the New Tab page.
  - Type: **String**
  - Values:
    - `firefox` - default Firefox logo
    - `parfait` - Parfait main logo
    - `parfait-mono` - Parfait logo in the style of Firefox's old wordmark
    - `parfait-uwu` - Parfait logo but cute
    - `firefox-logo-mono` - Only the fox logo but black and white
- `parfait.new-tab.background.pattern` - enables the ability to use tiled patterns as backgrounds. When enabled, you can upload a custom image that is a tiling pattern and it will repeat as a background.
