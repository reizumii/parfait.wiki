Parfait also offers the ability to make your own configuration using the `custom.css` file. Preferences made here will override the built-in variables, and you have to be careful when making these changes.

To properly override a variable, the `!important` keyword is defined at the end to prioritize it over anything else.

## Creating custom.css

To get started, we should first create the `custom.css` file.

1. Type and enter `about:support` in the address bar.
2. Scroll down to the `Profile Folder` section and click `Open Folder`.
3. Go to the `chrome` folder and then the `parfait` folder.
4. Create a file named `custom.css`.
5. Open `custom.css` in any text editor and start editing.

The `custom.css` file is not part of the Parfait repository and will persist through updates regardless of what installation method you choose.

## Sample configuration

Here's a sample `custom.css` file, so you can understand what the variables do.

```css
:root {
  --pf-accent-color: #f8a8bc !important; /* changes the accent color */
  --pf-border-radius: 12px !important; /* changes the rounded corners */
  --pf-sidebar-width: 240px !important; /* changes the sidebar width */

  /* insert the variables here */
}
```

## Common methods

I'll be listing down methods that I think you will likely put first in the `custom.css` file.

### Colors

#### Browser background

> Modifying this will ignore opacity and contrast settings. For a better solution, edit the `--pf-accent-color` variable instead.

To set your own browser background color, use this variable:

```css
--pf-browser-bgcolor: [color] !important;
```

#### Accent color

```css
--pf-accent-color: #f8a8bc !important;
```

#### Background opacity and contrast

Change the `%` values with your own.

```css
--pf-browser-opacity: 50% !important;
--pf-browser-contrast: 25% !important;
```

#### Gradient background

```css
--pf-bg-gradient-1: #f8a8bc !important;
--pf-bg-gradient-2: #a75a6d !important;
```

### Corner radius

Change the `px` values with your own.

```css
--pf-border-radius: 12px !important;
--pf-border-radius-medium: 8px !important;
--pf-border-radius-small: 4px !important;
--pf-browser-radius: 4px !important;
```

### Sidebar width

> [!WARNING]
> Minimum sidebar width should be at least `210px` if you have traffic lights option enabled or on macOS. Any value below this will displace toolbar items or visually break the sidebar.

Change the `px` value with your own.

```css
--pf-sidebar-width: 250px !important;
```

### Traffic light colors

> Note: Only works on Windows and Linux.

Change the HEX color values with your own.

```css
--pf-titlebar-min: #febc2e !important;
--pf-titlebar-max: #28c840 !important;
--pf-titlebar-close: #ff5f57 !important;
```

## Advanced stuff

The above section only covers a small section of the root variables available in Parfait. For further customization, you can take a look at the `variables.css` file inside the `components` folder for a list of all variables, and apply them in `custom.css`.