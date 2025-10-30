A guide on how to set up Parfait after installation.

## Recommended changes

Recommended stuff that you should do:

- For transparency to work, use **System theme — auto** as your selected theme in `about:addons`.
	- For **Windows 11 users**, in `about:config`, enable `widget.windows.mica` and set `widget.windows.mica.toplevel-backdrop` to `2` for the window to use **Acrylic** material.
    - Parfait comes with more rounded corners by default. If you want it less rounded, change `parfait.theme.roundness.preset` to `2`.
  - For **Linux users** wanting window transparency, you can use tools like [Blur My Shell](https://extensions.gnome.org/extension/3193/blur-my-shell/) to have window transparency and blur on Firefox.
    - Include `firefox` in the list of applications for the window blur effect. Adjust your blur and sigma levels accordingly.
    - Enable `parfait.bg.transparent` in `about:config` for this to take effect.
  - Using system light mode but want Firefox to be dark? Create `ui.systemUsesDarkTheme` with `1` to **use dark mode without losing transparency**.
- For **Linux users**, enable `widget.gtk.rounded-bottom-corners.enabled` in `about:config` to apply rounded corners to the bottom part of the window.
- If you don't mind losing context menu shortcuts using highlighted letters, set `ui.key.menuAccessKey` to `0` to remove lines under letters in the context menu (optional).
- In the **Customize sidebar** settings, enable the Bookmarks button.
  - Remove all toolbar items and extensions except the Bookmarks button (optional).
- Move the Sidebar button to the top leftmost of the window.
- Refer to [Configuration](Configuration) for a list of all available Parfait preferences.

### URL bar adjustments

For a better look and feel of the address bar, toggle these Firefox preferences in `about:config`:

- `browser.urlbar.trimHttps` → `true`
  - Don't worry, sites without HTTPS will have a red warning icon displayed.
- `browser.urlbar.maxRichResults` → `5`
- `browser.urlbar.suggest.recentsearches` → `false`
- `browser.urlbar.suggest.trending` → `false`
- `browser.urlbar.suggest.quickactions` → `false`

For a more compact results list, you can toggle `parfait.urlbar.results.compact` to `true`.

### What is user.js?

The `user.js` file is a JavaScript file used to set up Firefox with a set of preferences. In Parfait, this is used to set up the theme with the default preferences so that the user can start customizing on top of it. Hence why it is important that it should be included when installing Parfait for the first time.

> [!IMPORTANT]
> Please ensure the `user.js` file is placed in the profile folder. **After the changes are applied, please delete the file beforehand to customize Parfait.**

If you are a little conscious about it, you can open up `user.js` in any text editor to see what it does.