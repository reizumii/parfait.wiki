A guide on how to set up Parfait after installation.

## Suggested changes

Some stuff that you can do to get the most of Parfait:

- For those who want window transparency, use **System theme — auto** as your selected theme in `about:addons`.
	- **Windows 11**: In `about:config`, enable `widget.windows.mica` and set `widget.windows.mica.toplevel-backdrop` to `2` for the window to use Acrylic material.
  - **macOS**: Enable `parfait.background.transparent` or lower your accent color opacity in `about:config`.
  - **Linux**: Use extensions like [Blur My Shell](https://extensions.gnome.org/extension/3193/blur-my-shell/) to have window transparency and blur on Firefox.
    - Include `firefox` in the list of applications for the window blur effect. Adjust your window blur and opacity accordingly.
    - Enable `parfait.background.transparent` in `about:config`, or lower your accent color opacity for this to take effect.
- **Linux**: Enable `widget.gtk.rounded-bottom-corners.enabled` in `about:config` to apply rounded corners to the bottom part of the window.
- **Windows**: Enable `widget.windows.uwp-system-colors.highlight-accent` in `about:config` to apply your system accent color to text selection highlight.
- **Windows 11**: Enable `widget.windows.pip-decorations.enabled` in `about:config` to make the Picture-in-Picture window rounded.
- If you don't mind losing context menu shortcuts using highlighted letters, set `ui.key.menuAccessKey` to `0` in `about:config` to remove lines under letters in the context menu (optional).
- Refer to [Configuration](Configuration) for a list of all available Parfait preferences for further customization.

### Floating URL bar adjustments

For a better look and feel of the floating URL bar, toggle these Firefox preferences in `about:config`:

- `browser.urlbar.suggest.recentsearches` → `false`
- `browser.urlbar.suggest.trending` → `false`
- `browser.urlbar.suggest.quickactions` → `false`

If you want less search results with bigger spacing, set `browser.urlbar.maxRichResults` to `5`.

### Unified sidebar adjustments

This layout is best experienced with the following adjustments:

- The navigation bar can be improved under the following conditions:
  - The first toolbar buttons are arranged in this order: sidebar, back, forward, and reload (Firefox defaults).
  - Placing the sidebar button first creates a clean gap between the navigation buttons.
  - Toolbar items obscured by the browser content also fade out, creating a seamless animation.
- For the floating bookmarks toolbar, set its visibility option to **Always Show**.
