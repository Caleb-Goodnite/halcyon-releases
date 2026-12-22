# Halcyon OS website

A static page: `index.html` and `style.css`, no build step and no scripts. Preview it with
`python -m http.server -d docs` from the top of this repo.

It is served by Vercel (project `halcyon-os`, root directory `docs`, production branch `main`), at
`https://halcyon-os.vercel.app/`. That is separate from `https://caleb-goodnite.github.io/halcyon/`,
which serves Software Update to installed computers.

## After a new release

The download buttons always go to the latest release. In `index.html`, update:

1. The version and size under the first download button.
2. The checksum section: the file name in each command and the SHA-256.
3. The version and release date in the footer.
4. The "Before you install version 1.5" note and the link to it under the first download button.
   Remove both once a release has the installer fix.

## Where the artwork comes from

- `img/desktop-*.webp`, `img/share.png`: `screenshot.png` from this repo.
- `icons/`: Halcyon's own icons, drawn by `assets/generate.py` in the `halcyon` repo.
- `img/half-dome*`: Halcyon's wallpapers, resized, CC BY-SA 4.0 (credited in the footer).
- `fonts/`: Inter, the desktop's typeface, under the SIL Open Font License (`OFL.txt`).
