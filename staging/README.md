# Staging EN / USD — upload notes

This folder is the **English + USD** staging artifact for Hostinger.

## Upload path

Upload the contents of this folder to the Hostinger staging docroot:

```text
public_html/staging/
```

So that `staging/index.html` becomes:

```text
public_html/staging/index.html
→ https://staging.madrigalpetart.com/
```

Do **not** overwrite the live Spanish / COP site at `public_html/` (apex / www).

## What to upload

For a typical Hostinger File Manager pass:

1. Upload `staging/index.html` to `public_html/staging/index.html` (replace the existing file).
2. Optionally upload `staging/memorial.html` → `public_html/staging/memorial.html` (partner short path).
3. Assets (logo, about photo, galleries) are referenced from the live site (`https://www.madrigalpetart.com/...`), so you usually only need to replace the HTML unless you are also refreshing media.

No Hostinger credentials are stored in this repo. Deploy manually from hPanel / File Manager / FTP.

## Partner / memorial landing (optional upload)

[`memorial.html`](memorial.html) is a **short path** for pet-loss / memorial partners and future soft outreach (not the full 8-section brochure). Same constraints: EN + USD ranges only, `noindex,nofollow`, plum/rose brand, calm tone. Upload is optional until partners/ads are ready; journey docs stay in-repo for the PR.

## Staging requirements baked into this build

- `noindex,nofollow`
- Yellow staging banner: “Staging preview — not the live site…”
- English copy + **USD ranges only** (portraits typically $550–$2,000; sculptures from $150)
- No COP SKU price table
- FAQ markup + `FAQPage` + `LocalBusiness` JSON-LD
- WhatsApp floating CTA + contact form

## Live vs staging split

| Surface | Path in repo | Hostinger target |
|--------|---------------|------------------|
| Live Spanish / COP | `/index.html` (repo root) | `public_html/` |
| Staging EN / USD | `/staging/index.html` | `public_html/staging/` |
| Partner short path | `/staging/memorial.html` | `public_html/staging/memorial.html` (optional) |

## User journey (search → lead)

See [`USER-JOURNEY.md`](USER-JOURNEY.md) for the mermaid flowchart (plus rendered [`user-journey.png`](user-journey.png) / [`user-journey.svg`](user-journey.svg)) covering discovery → on-page sections → pricing/FAQ decisions → WhatsApp / email / form → lead at `contacto@` / WhatsApp. Intended public EN journey; staging remains noindex until cutover.

Upload note: the journey markdown/diagrams are **docs for the PR** — they do not need to be uploaded to Hostinger `public_html/staging` unless you want them public.
