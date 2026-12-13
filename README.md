# Rx Companion

Offline prescription generator for physicians — a single-page app, no build
step (plain HTML/CSS/JS). Part of the [PediaOS](https://pediaos.com) family,
built for use by all physicians (not pediatrics-specific).

## Live site
https://rx.pediaos.com

## Files
- `index.html` — the whole app (doctor profiles, patient details, medicine
  formulary with autocomplete + dose auto-calc, prescription preview, print/PDF).
- `manifest.webmanifest` — PWA manifest (name, icons, theme color).
- `sw.js` — service worker (offline cache). Cache name `rx-vX.Y.Z` — bump it
  whenever `index.html` or its assets change, so installed users get updates.
- `icon-32.png`, `icon-180.png`, `icon-192.png`, `icon-512.png` — app icons.
- `.nojekyll` — tells GitHub Pages to serve the site as-is (no Jekyll processing).
- `CNAME` — custom domain (`rx.pediaos.com`).

## Data & storage
Everything (doctor profiles, signatures, saved prescriptions, templates) is
stored only in the browser's local storage on the device in use. Nothing is
uploaded anywhere.

## Disclaimer
For use by a registered medical practitioner. Not a substitute for clinical
judgment.
