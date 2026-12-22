# Firefox Nova Tweaks

A small set of `userChrome.css` and `userContent.css` tweaks for Firefox's new **Nova** design: smaller corner radii, tighter spacing and a few visual fixes for a more compact, consistent look.

## What it changes

- **Tabs:** smaller corner radius, shorter height and tighter vertical spacing.
- **Toolbar:** smaller corner radii on buttons and the address bar, with matching inner radii.
- **Menus and panels:** menu item corners follow the panel's curve.
- **Internal pages** (`about:` pages such as Settings): matching button radius.

## Installation

1. **Enable custom stylesheets.** Open `about:config`, search for `toolkit.legacyUserProfileCustomizations.stylesheets` and set it to `true`.
2. **Find your profile folder.** Open `about:support` and, next to **Profile Folder**, click **Open Folder** (called **Show in Finder** on macOS).
3. **Create a `chrome` folder** inside the profile folder if there isn't one already.
4. **Copy the files.** Put `userChrome.css` and `userContent.css` into the `chrome` folder. If you already have files with those names, add this project's rules to the end of them instead of replacing them.
5. **Restart Firefox.**

To remove the tweaks, delete the two files (or the rules you added) and restart Firefox.

## License

[MIT](LICENSE)
