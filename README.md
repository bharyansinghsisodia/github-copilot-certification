# GitHub Copilot certificate page demo

A responsive, dependency-free front-end recreation inspired by the supplied screenshot. It is an unofficial visual demo, not a Microsoft page and not a real credential issuer or verification service.

## Run it

1. Extract the ZIP.
2. Keep the `images` folder beside `index.html`.
3. Open `index.html` in a modern browser.

No build step or package installation is required.

## Files

- `index.html` - page structure, navigation, certificate layout, and copy.
- `styles.css` - responsive layout, desktop zoom proportions, colors, and image sizing.
- `script.js` - editable recipient and credential display values.
- `images/copilot-badge-demo.svg` - decorative shield artwork used in both badge positions.
- `images/signature-sample.svg` - original sample signature illustration. It is not a real person's signature.

## Customize

Edit the `credential` object near the top of `script.js` to change the displayed name, dates, and identifiers. Replace the two SVG files in `images/` with image files you own or are authorized to use, keeping the same filenames or updating their `src` values in `index.html`.

## Status and verification

The page shows `Active` and `Online Verifiable` as illustrative UI labels only. No live Microsoft credential check is performed. To represent an actual credential, use the official credential share/verification URL and the status returned by Microsoft. Do not use the demo badge or sample signature to imply official issuance.
