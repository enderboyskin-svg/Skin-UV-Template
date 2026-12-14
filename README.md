# Skin UV Template

A single-page tool for Minecraft skin artists. Drop in a 64x64 skin and get every face of every body part, upscaled and ready to use.

- Labeled UV guide with a distinct color for each of the 12 body parts (head, hat, body, jacket, arms, sleeves, legs, pants)
- Cuts a skin into 72 faces (top, bottom, right, front, left, back for each part)
- Downloads each face as a PNG, everything as a ZIP, or a layered PSD (one group per part, one layer per face, plus a hidden UV guide layer)
- Output size: 64x64 (1x), 128x128 (2x), 4096x4096 (64x, perfectly even pixels) or 4000x4000 (62.5x, pixels are slightly uneven because 4000 is not a multiple of 64). At 64x64 and 128x128 the labels are left off the template PNG because the text would be unreadable at that size
- Slim (Alex) and classic (Steve) arms, detected automatically when a skin is loaded
- Black and white interface with a slow, subtle animated gradient (switches with your light or dark system setting, and stops if you prefer reduced motion). Runs entirely in your browser. Your skin is never uploaded anywhere.

## Use it

Open `index.html` in a browser, or host it with GitHub Pages (below). Then:

1. Drag a 64x64 PNG skin into the drop box, or click it to choose a file.
2. Pick the output size and arm type.
3. Download a single face, the ZIP, or the PSD.

The **Download template (PNG)** button works without a skin and gives you the blank labeled UV guide.

## Host it on GitHub Pages

1. Create a new repository and add `index.html`, `README.md` and `LICENSE` at the root.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Face layout

Each part follows the standard 64x64 skin layout. For a part at `(x, y)` with width `w`, depth `d` and height `h`:

| Face   | x          | y     | size  |
|--------|------------|-------|-------|
| top    | x + d      | y     | w x d |
| bottom | x + d + w  | y     | w x d |
| right  | x          | y + d | d x h |
| front  | x + d      | y + d | w x h |
| left   | x + d + w  | y + d | d x h |
| back   | x + 2d + w | y + d | w x h |

Label abbreviations: R = right, L = left, LEG, ARM, PNT = pants, SLV = sleeve, BTM = bottom.

## Notes

- Larger sizes make bigger files. A 4096x4096 PSD can be tens of megabytes and takes a few seconds to build.
- The page loads [JSZip](https://stuk.github.io/jszip/) and [ag-psd](https://github.com/Agamnentzar/ag-psd) from a CDN, and the Press Start 2P and Pixelify Sans fonts from Google Fonts, so it needs an internet connection the first time.
- Not affiliated with Mojang or Microsoft. Minecraft is a trademark of Mojang Synergies AB.

## License

MIT, see `LICENSE`.
