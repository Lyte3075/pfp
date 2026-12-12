# Lyte3075's profile picture

This repository provides stable URLs for Lyte3075’s current GitHub profile picture.

## URLs

**Most compatible — use this when a service accepts an image URL:**

```
https://github.com/Lyte3075.png?size=512
```

GitHub keeps that URL pointed at the account’s current avatar, so it changes automatically when the GitHub profile picture changes.

**SVG wrapper:**

```
https://raw.githubusercontent.com/Lyte3075/pfp/main/pfp.svg
```

The wrapper embeds the GitHub avatar URL, so browsers that support external images inside SVGs will also show the current GitHub avatar. It intentionally never needs editing.

The included `index.html` preview will be available at the following URL after GitHub Pages is enabled:

```
https://lyte3075.github.io/pfp/
```

## Important compatibility note

Some services block an SVG from loading an image hosted on another site. For a profile-photo field, use the direct GitHub image URL above; it is the most reliable way to always show the current GitHub avatar. Services can still cache profile images, so their refresh timing is outside this repository’s control.

## Turn on GitHub Pages

1. Open the repository’s **Settings** → **Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/(root)` folder, then save.
4. Wait for GitHub to publish the site.
