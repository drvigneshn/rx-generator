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

## Allergies
Blank prints "Not recorded". "No known allergies" prints only when the doctor ticks the box (`pNka`).
Never infer a negative allergy history from an empty field.

## A dose belongs to one patient and weight
Saved brands never store a dose. Templates drop doses on load, except local treatment (skin, eye, ear, inhaler)
and adult templates loaded for an adult. Each medicine keeps `wt`; `doseIssue()` flags it when the weight changes.

## Child doses for liquids
`CHILD_DOSE` copies Dose Companion (`drvigneshn/dose`); change doses there first. `parseLiquid()` reads each
ingredient's own strength and gives no dose if any part is unknown. Liquids without a checked dose, and all
tablets, capsules and sachets, stay blank unless the age is 18 or over. Check a brand's strength against the carton before adding it to `BRANDS`.

## Home instructions (English / Tamil)
Switched off: the button (`#hoBtn`) is `hidden` until the Tamil wording is reviewed.
`HO`, `HO_VAL`, `HO_UNIT` and `HO_SIGNS` in `index.html` hold the fixed phrases as `[English, Tamil]`.
Typed text outside those lists prints as typed and is flagged on screen. A medicine with a missing or
ambiguous dose or frequency prints "ask the clinic". Have a Tamil-reading clinician check any wording change.

## Data & storage
Everything (doctor profiles, signatures, saved prescriptions, templates) is
stored only in the browser's local storage on the device in use. Nothing is
uploaded anywhere.

## Disclaimer
For use by a registered medical practitioner. Not a substitute for clinical
judgment.
