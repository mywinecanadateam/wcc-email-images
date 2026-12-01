# MWC 12 Days of Canadian Wine, December 2026

Images for My Wine Canada's advent emails (Dec 1-12, 2026), hosted here so Klaviyo can use them by raw URL.
Lineup source: `working-docs/mwc-advent-calendar-2026.md` in the brain repo ("The bundles" table).

- `heroes/` the 12 Higgsfield hero scenes (label-checked), `day-NN-hero-1200.jpg`.
- `packs/` real bottle photos, bottom-aligned, in the doc's order. Every bottle is the same height (see "Bottle scale" below).
- `packs/_needs-decision/` Day 5 Bench 1775 packs: built with 2018-label photos of Red Meritage and Cabernet Franc (the listings sell 2020). Not for use until someone decides.
- `bottle-shots/` transparent cutouts, `<vintage>-<wine>.png`; `bottle-shots-raw/` the photos as served, with `images-manifest.json` (source URL, label check, cutout method, mismatches, reuse).

## Bottle scale (updated 2026-12-01)

Every bottle in a pack is the same height, including 375 mL, 200 mL and 500 mL bottles (Adriana, 2026-12-01: shrunk half bottles "look odd"). State the bottle size in the email text instead. `bottle_scale_in_packs` in `bottle-shots-raw/images-manifest.json` records the same rule.

The packs were rebuilt with this rule and match the images on Shopify:

- `packs/<day>-<winery>-3-pack-site.png` and `packs/<day>-<winery>-6-pack-site.png`: 1000x1500 on white, the MWC bundle main image. Day 4 has a 3-pack site image only.
- `packs/<day>-<winery>-6-pack-email.png`: transparent, 920 px wide, the 6-pack row for emails.
- `packs/<day>-<winery>-6-pack.png`: now the same image as `-6-pack-email.png`, so old emails that use this name show the new version.
- `packs/<day>-<winery>-3-pack.png`: the old 3-pack files, left unchanged.
- `packs/_needs-decision/` (Day 5 Bench 1775) is unchanged and still waits on 2020-label photos.
