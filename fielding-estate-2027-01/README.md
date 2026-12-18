# Fielding Estate, January 2027

Bottle photos come from Fielding's own spec sheets (Drive folder "Fielding spec sheets", 2026-11-12), not from a photo shoot.
The labels in those photos showed older vintages (2022 Riesling, 2023 Winemaker's Red, 2023 Cabernet Franc), so the last digit of the vintage was retouched to match the lineup (2023 Riesling, 2024 Winemaker's Red, 2024 Cabernet Franc). `bottle-shots-raw/` holds the unretouched files. Replace them if Fielding sends current-vintage photos.
`pack-groups/email/3-bottle-mixed.png` is the Members 3-Bottle Mixed bundle used in the December Wine Education Readers email.

## 2026-12-09 update: website photos for the winery page
11 bottle cutouts in `bottle-shots/` now cover the page's slots. Sources: the product pages on fieldingwines.com (800x878 px, bottle about 560 to 760 px tall, enlarged 2x with Lanczos to reach the cutout standard), except 2024 Cabernet Franc and 2024 Winemaker's Red, which stay as the spec-sheet photos above (higher resolution).
- 2023 Estate Bottled Riesling and 2024 Estate Pinot Grigio: real labels of the right vintage (both sold out on the site). The Riesling replaces the earlier retouched 2022 photo; `bottle-shots-raw/2023-estate-riesling.png` is still that old file.
- 2025 Lot 17 Riesling: photo of the 2019 bottle, label year edited 2019 to 2025 (team decision, 2026-12-09). Original and retouched files are in `bottle-shots-raw/`.
- 2025 Sauvignon Blanc: same method (2019 photo, year edited to 2025), retouched JPG in `bottle-shots-raw/`; no cutout yet because it has no slot on the page.
- 2025 Rose: `prepare_cutouts.py` flags a white halo; it is the bottle's real white capsule, checked on grey, not backdrop.
- 2023 Pinot Noir (Lowrey): the website photo shows a 2022 label, so the year was edited 2022 to 2023 (team decision, 2026-12-09), same method as the others. Original and retouched JPGs are in `bottle-shots-raw/`.
- `bottle-shots/email/*` and `pack-groups/` are older and were not rebuilt.
- `hero-building.jpg`: the winery building, 2000x1125, cropped from the photo the team supplied.

## 2026-12-09 (later): real 2024 Winemaker's Red photo
Fielding's Drive Winery Pictures folder holds a real studio photo of the 2024 Rock Pile Winemaker's Red (`09302026 Fielding 0017.png`, transparent, label reads 2024). It replaces the retouched spec-sheet photo in `bottle-shots/`; the old file is `bottle-shots-raw/2024-winemakers-red-retouched-from-spec-sheet.png`. `tasting-room-toast.jpg` (from `01102024 fielding 0077.jpg`) is a tasting-room photo from the same folder.

## 2026-12-09 (cards): four more cutouts
`2024-rock-pile-pinot-noir`, `nv-sparkling-brut`, `2025-estate-chardonnay` (website photos, enlarged 2x) and `2025-sauvignon-blanc` (the 2019 photo with the label year edited to 2025, outline traced by hand because clear glass blends with the white backdrop). Every lineup wine now has a bottle.

## 2026-12-18 (Gifts cards): three bottles
- `2024-rock-pile-pinot-gris`: team photo, real 2024 label, cut out as is.
- `2025-rock-pile-chardonnay`: cut out of the team's Rock Pile lineup photo (`bottle-shots-raw/rock-pile-lineup-photo-2024-labels.jpg`). The label read 2024; the year was retouched to 2025 (team decision, 2026-12-18). The label confirms the appellation, VQA Lincoln Lakeshore. Replace when Heidi sends the real 2025 photo.
- `2024-malbec`: team photo of the 2022 label (Glenlake Vineyard, VQA Niagara Lakeshore); the year was retouched 2022 to 2024 (team decision, 2026-12-18). Original: `bottle-shots-raw/2024-malbec-original-2022-label.png`. Replace when Heidi sends the real 2024 photo.

## 2026-12-18: Syrah colour fix
The 2023 Syrah (Lowrey Vineyard) cutout had a blue-grey cast: grey label and blue-black glass next to the cream labels and warm dark glass of the other bottles. Colour-corrected: white balance set on the blank label (now warm off-white) and the glass shadows pulled to a warm dark. Same outline and pixels otherwise. Original: `bottle-shots-raw/2023-syrah-original-blue-cast.png`.

## 2026-12-18: Riesling 2023, silver sticker removed
The 2023 Estate Bottled Riesling photo carried a physical "Silver, National Wine Awards of Canada" sticker (the 2025 medal), next to the card's printed Gold 2026. The sticker was removed from the cutout (area rebuilt from the mirrored left edge of the bottle) so the card shows only the current Gold. Original: `bottle-shots-raw/2023-estate-riesling-original-silver-sticker.png`.
