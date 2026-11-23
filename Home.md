<div align="center">

<p><img src="img/logo.png" alt="Parfait logo" width="220" /></p>

Welcome to the **Parfait Wiki**! A very comprehensive guide to learn more about my personal Firefox theme ^^

</div>

## Features

### Unified sidebar layout

All toolbar items and tabs in one sidebar, giving you more vertical space.

<p>
	<picture>
		<source media="(prefers-color-scheme: light)" srcset="wiki/img/layout-unified-sidebar.webp">
		<source media="(prefers-color-scheme: dark)" srcset="wiki/img/layout-unified-sidebar-dark.webp">
		<img alt="Mockup of the unified sidebar layout">
	</picture>
</p>

> In additon, the bookmarks toolbar becomes a floating, auto-hiding toolbar that appears when hovering near the bottom edge of the browser window.

> Unified sidebar layout is optional and [can be disabled anytime](Configuration#layout).

### One-line horizontal layout

Your navigation buttons and tabs in one seamless bar, for more vertical space.

<p>
	<picture>
		<source media="(prefers-color-scheme: light)" srcset="wiki/img/layout-oneline.webp">
		<source media="(prefers-color-scheme: dark)" srcset="wiki/img/layout-oneline-dark.webp">
		<img alt="Mockup of the oneline layout">
	</picture>
</p>

### Robust layout support

Supports most layout options except right vertical layout.

<p>
	<picture>
		<source media="(prefers-color-scheme: light)" srcset="wiki/img/layout-toolbars.webp">
		<source media="(prefers-color-scheme: dark)" srcset="wiki/img/layout-toolbars-dark.webp">
		<img alt="Mockup of supported toolbar layouts">
	</picture>
</p>

> To get the floating sidebar, enable the option `Hide tabs and sidebar` in Firefox sidebar settings.

> Layouts in the third column is only possible by [disabling the unified sidebar preference](Configuration#layout).

### Make it yours

Go even further by overriding Parfait's root variables with `custom.css` to customize the theme to your heart's content. To get started, see [Custom configuration](Custom-configuration).

## Notes

- Parfait is an opinionated theme, and may not be for everyone
- Sidebar width is fixed, but you can change it using a [preset](Configuration#sidebar) or [set your own width](Custom-configuration#Sidebar-width)
  - Note: It can be freely resized if unified sidebar layout is disabled
- Tested on Windows, with occasional Linux and macOS testing

## Mirrors

Parfait is also available as a mirror repository on [Codeberg](https://codeberg.org/reizumi/parfait).
