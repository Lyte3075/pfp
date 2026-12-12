# Lyte profile picture

This repository provides one stable profile-picture URL. Use the SVG directly wherever the site accepts SVGs:

```
https://lyte3075.github.io/pfp/pfp.svg
```

The raw GitHub URL is also available:

```
https://raw.githubusercontent.com/Lyte3075/pfp/main/pfp.svg
```

## Update the picture

Keep the filename **pfp.svg**. Edit or replace that file on the `main` branch; every place using its stable URL will pick up the new image after its cache refreshes.

The included `index.html` is a simple preview page at:

```
https://lyte3075.github.io/pfp/
```

## Turn on GitHub Pages

1. Open the repository’s **Settings** → **Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/(root)` folder, then save.
4. Wait for GitHub to publish the site, then use the URLs above.

## Notes

- Some apps do not allow SVG profile pictures. For those, export the same artwork to PNG and keep a separate stable `pfp.png` URL.
- Services may cache profile images. If a service does not refresh promptly, re-upload the image there or, only if necessary, use a versioned URL such as `pfp.svg?v=2`.
- The SVG intentionally contains no script or remote image dependency, so it works consistently when embedded.
