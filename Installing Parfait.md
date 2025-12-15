> [!IMPORTANT]
> Before installing this theme, make sure you **read both the installation and post-installation sections thoroughly**. There will be additional user input required in the post-installation section to get the most of Parfait.

## How to install

### Manual installation

1. Download the [latest release of Parfait](https://github.com/reizumii/parfait/archive/refs/heads/master.zip).
2. Type and enter `about:support` in the address bar.
3. Scroll down to the `Profile Folder` section and click `Open Folder`.
4. In your Firefox profile folder, create a new folder named `chrome`.
5. Extract the downloaded ZIP file and navigate its contents.
6. Move the extracted contents to your newly created `chrome` folder.
7. Move out the `user.js` file to your profile folder.
8. Restart Firefox to apply the changes.

> [!IMPORTANT]
> The `user.js` file is important as it is used to set up Parfait with the default preferences. Please ensure it is placed in the profile folder. **After the changes are applied, please delete the file beforehand to start customizing Parfait.**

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

### Install via Git

If you have [Git](https://git-scm.com) installed, you can install Parfait by cloning the repository. This section also assumes you already know where your Firefox profile is located.

Replace `YOUR_PROFILE` with the name of your profile folder.

After you finish typing out the commands, launch Firefox and then delete the `user.js` file in your profile directory.

#### Linux

```sh
cd "~/.mozilla/firefox/YOUR_PROFILE"
git clone https://github.com/reizumii/parfait.git chrome --depth 1
mv chrome/user.js .
```

If you're using **Flatpak** or **Snap** versions of Firefox, replace the `cd` command with:
- Flatpak: `cd "~/.var/app/org.mozilla.firefox/.mozilla/firefox/YOUR_PROFILE"`
- Snap: `cd "~/snap/firefox/common/.mozilla/firefox/YOUR_PROFILE"`

#### macOS

```sh
cd "~/Library/Application Support/Firefox/Profiles/YOUR_PROFILE"
git clone https://github.com/reizumii/parfait.git chrome --depth 1
mv chrome/user.js .
```

#### Windows (cmd)

```cmd
cd /D "%AppData%\Mozilla\Firefox\Profiles\YOUR_PROFILE"
git clone https://github.com/reizumii/parfait.git chrome --depth 1
move chrome\user.js .
```

The upside is that you get the latest changes easily by executing `git pull` inside the `chrome` folder. Your `custom.css` file is also preserved when doing this.

## Required Firefox preferences

Parfait already provides the `user.js` file that enables the necessary preferences and includes its own custom preferences for the theme to work.

But in any case, the following preferences must be enabled in `about:config`.

- `toolkit.legacyUserProfileCustomizations.stylesheets`
- `svg.context-properties.content.enabled`

If these two preferences were to be remain disabled, the theme will not work.