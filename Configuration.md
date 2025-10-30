A comprehensive list of all Parfait preferences that can be set in `about:config`.

## Common key points

Before configuring Parfait, these key points should hopefully answer some of your concerns.

- **Preferences resetting**: Make sure to delete the `user.js` file in your profile directory before making your own changes.
- **Sidebar size**: As Firefox doesn't have a variable for sidebar width, you have to [choose between five sizes](#sidebar), or set your own size in `custom.css`.
- **Vertical tabs layouts**: Supports most layouts except right sidebar. Reason is due to technical difficulties of implementing it.
- **Browser background**: Very customizable! From using your accent color, controlling contrast and opacity, and gradients. See the [Background](#background) section.
- **Animations**: Parfait comes with a sweet (suite) of animations. If you don't like them, you can toggle `parfait.animations.enabled` to `false`.
- **Firefox Themes**: Yes, third-party themes and theme extensions like [Adaptive Tab Bar Colour](https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-colour/) are supported. Do note that using any of these will override your background preferences.
- **Firefox preferences**: Yes, Parfait supports core preferences like browser density (e.g., compact and touch), and other stuff to an extent.
- **Linux Window Blur**: Yes, Parfait also offers support for window blurring like [Blur My Shell](https://extensions.gnome.org/extension/3193/blur-my-shell/) for GNOME or [Better Blur](https://github.com/taj-ny/kwin-effects-forceblur) for KDE. Simply enable `parfait.bg.transparent`, or lower the opacity of your accent color background.

## Configuration

All preferences listed without an explicit type and value are booleans (`true` or `false`).

To disable a feature or revert it to default, simply delete the preference or (boolean) set it to `false`.

### General

- `parfait.theme.roundness.preset` - changes the rounded corners in the browser interface.
  - Type: **Number**
  - Values:
    - `1` - medium, recommended for macOS.
    - `2` - small, recommended for Windows.
- `parfait.animations.enabled` - disables Parfait-specific animations.
  - Parfait already adapts to the system setting of reducing motion. If you have reduced motion enabled, ignore this setting.
- `parfait.theme.lwt.alt` - enables Firefox themes to support vertical tabs.
  - Note: Only works for select themes. Best for animated themes.
  - On Linux, this will ignore the window rounded corners or make the entire browser transparent depending on the theme. Only solution is to have the compositor handle the rounded corners instead of the app itself.

### Window

- `parfait.window.borderless` - removes gaps around the browser content.
  - Note: You will lose the ability to activate the top bar using the separation gap when using the unified sidebar... except in compact mode.
- `parfait.window.browser-view-shadow` - disable this preference to hide the shadow around the browser content. Works best with `parfait.window.borderless`.

### Traffic lights

> [!NOTE]
> Ignore this section if you are on macOS.

- `parfait.traffic-lights` - enables macOS-like traffic lights styling for the window buttons and moves it to the left.
- `parfait.traffic-lights.mono` - uses inactive styling for the traffic lights.
  - On macOS, this only works in floating unified sidebar.

### Background

- `parfait.bg.accent-color` - uses your system accent color as the browser background.
- `parfait.bg.opacity` - controls the opacity of your browser background. Higher number means less transparency/more opaque.
  - Type: **Number**
  - Values: `1`, `2`, `3`, `4`
- `parfait.bg.contrast` - controls the contrast of your browser background. Higher number means more contrast (closer to the target color).
  - Type: **Number**
  - Values: `1`, `2`, `3`, `4`
- `parfait.bg.gradient` - turns your accent color into a fading gradient.
- `parfait.bg.transparent` - makes the browser window transparent. Useful for applying window effects like background blur on Linux.
  - You can also do the same thing with accent color by lowering the opacity value.

### Sidebar

- `parfait.sidebar.width.preset` - changes the width of the sidebar in `px`.
  - Type: **Number**
  - Values:
    - `1` (220), `2` (240), `3` (260), `4` (280), `5` (300)
- `parfait.sidebar.acrylic` - enables background blur for the sidebar.
  - This preference might impact the browser performance.

### Toolbar

- `parfait.toolbar.unified-sidebar` - enables the unified sidebar layout.
  - Moves your address bar to the left and auto-hides the top bar.
  - Floating unified sidebar only moves the traffic lights, sidebar, back, forward, and reload buttons. Support for other toolbar items not planned as this feature is already too hacky to implement in the first place.
- `parfait.toolbar.sidebar-gutter` - adds margin between the sidebar button and back, forward, and refresh buttons.
  - Only works when the sidebar button is first in the order (excluding traffic lights).

### Address bar

- `parfait.urlbar.url.center` - puts the URL in the center.
- `parfait.urlbar.search-mode.glow` - enables the glowing effect when switching search modes.
- `parfait.urlbar.results.compact` - makes the search results compact.

### Tabs

- `parfait.tabs.groups.color` - uses the tab group colors for the groups.

### New tab

> Note: Only works on the Firefox New Tab page.

- `parfait.new-tab.logo` - changes the logo in the New Tab page.
  - Type: **Number**
  - Values:
    - `0` (hidden), `1` (firefox), `2` (main) , `3` (uwu)
- `parfait.new-tab.bg.pattern` - enables the ability to use tiled patterns as backgrounds. When enabled, you can upload a custom image that is a tiling pattern and it will repeat as a background.