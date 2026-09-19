# Rx Generator

Offline prescription generator for pediatric/general practice — a single-page
app, no build step (plain HTML/CSS/JS, like a self-contained tool).

## Live site
https://drvigneshn.github.io/rx-generator/ (once GitHub Pages is enabled —
Settings → Pages → Source: `main` branch, `/` root)

## Files
- `index.html` — the whole app (doctor profiles, patient details, medicine
  formulary with autocomplete + dose auto-calc, prescription preview, print/PDF).
- `.nojekyll` — tells GitHub Pages to serve the site as-is (no Jekyll processing).

## Data & storage
Everything (doctor profiles, signatures, saved prescriptions, templates) is
stored only in the browser's local storage on the device in use. Nothing is
uploaded anywhere.

## Disclaimer
For use by a registered medical practitioner. Not a substitute for clinical
judgment.
