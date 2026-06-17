> [!IMPORTANT]
> Before installing this theme, make sure you **read both the installation and post-installation sections thoroughly**. There will be additional user input required in the post-installation section to get the most of Parfait.

## How to install

### Manual installation

**[🔽 Click here to download Parfait](https://github.com/reizumii/parfait/archive/refs/heads/master.zip)**

> The provided download link always grabs the latest Parfait commit

<details>
  <summary><b>Visual version (click to expand)</b></summary>
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./img/manual-install.webp">
    <source media="(prefers-color-scheme: dark)" srcset="./img/manual-install-dark.webp">
    <img alt="Visual walkthrough of Parfait's manual installation method">
  </picture>
  <sub>Right-click on the image to open it in a new tab if the text looks too small on your display</sub>
  <hr>
</details>

1. Type and enter `about:support` in the address bar.
2. Scroll down to the `Profile Folder` row and click `Open Folder`.
3. In your Firefox profile folder, create a new folder named `chrome`.
4. Extract the downloaded ZIP file and navigate its contents.
5. Move the extracted contents to your newly created `chrome` folder.
6. Move out the `user.js` file to your profile folder.
7. Restart Firefox to apply the changes.
8. After Firefox has loaded, delete the `user.js` file.
9. Enjoy Parfait! 🎉

> [!IMPORTANT]
> For theme updates, simply follow the same steps except for the `user.js` part to prevent overwriting your Parfait configuration.

### Install as a module

If you are using a set of `@import` and want to preserve your custom CSS, follow the [manual installation guide](#manual-installation) up to step 4. And then, copy the `parfait` folder into your `chrome` folder, and in your `userChrome.css` file, add the following line:

```css
@import "parfait/parfait.css";
```

And in your `userContent.css`, add the following line:

```css
@import "parfait/pages.css";
```

This method should preserve some of your CSS modifications while applying the theme.

> [!TIP]
> If you want your custom modifications to be prioritized, simply put the `@import` line for Parfait at the top and your modifications at the bottom.

> [!WARNING]
> If you are using this method and have issues, please do not file an issue unless it can be reproduced only with this theme enabled.

### Install via Git

If you have [Git](https://git-scm.com) installed, you can install Parfait by cloning the repository. Before doing so, you must first locate your Firefox profile folder:

1. In Firefox, type and enter `about:support` in the address bar.
2. Scroll down to the `Profile Folder` section and click `Open Folder`.
3. In your profile folder, right-click on an empty area to open the profile folder in the terminal.

And follow the commands below based on your operating system.

#### Linux / macOS

```sh
git clone https://github.com/reizumii/parfait.git chrome --depth 1
mv chrome/user.js .
```

#### Windows (PowerShell)

```ps
git clone https://github.com/reizumii/parfait.git chrome --depth 1
Move-Item chrome/user.js .
```

After this, restart Firefox and then delete the `user.js` file.

The upside is that you get the latest changes easily by executing `git pull` inside the `chrome` folder. Your `custom.css` file is also preserved when doing this.

## Required Firefox preferences

Parfait already provides the `user.js` file that enables the necessary preferences for the theme to work.

But in any case, the following preferences must be enabled in `about:config`.

- `toolkit.legacyUserProfileCustomizations.stylesheets`
- `svg.context-properties.content.enabled`

If these two preferences were to be remain disabled, the theme will not work.
