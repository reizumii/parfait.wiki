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
- Ensure that the sidebar button is first in the order (excluding traffic lights) to add a gap between the navigation buttons, and for a seamless auto-hide.
- Refer to [Configuration](Configuration) for a list of all available Parfait preferences for further customization.

### Floating URL bar adjustments

For a better look and feel of the floating URL bar, toggle these Firefox preferences in `about:config`:

- `browser.urlbar.suggest.recentsearches` → `false`
- `browser.urlbar.suggest.trending` → `false`
- `browser.urlbar.suggest.quickactions` → `false`

If you want less search results with bigger spacing, set `browser.urlbar.maxRichResults` to `5`.
