# mwc-2026-12-28-what-your-gift-card-buys

My Wine Canada, The Edit, send 2026-12-28 ("Got a gift card?").

- `raw/`: Shopify product images as downloaded 2026-12-21 (20 Bees gift pack, Moraine 3-bottle bundle, Holland Marsh 6-bottle gift pack, gift card banners).
- `pack-groups/`: each pack photo run through `scripts/pack_group.py` (one group per pack, transparent).
- `email/`: the pack groups flattened onto the email card colour #FAF5F8 (the card they sit on), so no client shows the matte.
- `hero/`: the three pack groups side by side on white, 1200x620. Real bottles only, no generated scene.

## 2027-01-12 rebuild: one pick per gift card amount

- `raw/2027-01-amounts/`: Shopify photos of the nine single bottles, downloaded 2026-12-28.
- `email/malivoire-trio.png`, `creekside-trio.png`, `moraine-reserve-trio.png`: three bottles from one winery each, cut out (row-span alpha) and set on #FAF5F8.
- `hero/gift-card-amounts-hero-1200.jpg`: 20 Bees pair plus the three trios on white. Real bottles only.
- `hero/gift-card-amounts-hero-life-1200.jpg`: the same 11 real bottles on a Higgsfield winter-table scene (job b7d3a981, no bottles generated; raw in `raw/2027-01-amounts/scene/`).
- `hero/gift-card-malivoire-winter-table-1200.jpg` (used): three real Malivoire bottles on the Higgsfield winter-table scene, scaled to the wine glasses. The 11-bottle lifestyle version was rejected.
- 2026-12-28 v3: one section per card amount. `email/malivoire-100.png`, `creekside-150.png`, `moraine-200.png`; hero `hero/gift-card-malivoire-100-winter-table-1200.jpg` (Estate Chardonnay, Courtney Gamay, Rosé Moira on the winter table).
- 2026-12-28 v4: `email/creekside-150-four.png` (4 bottles) and `email/moraine-200-six.png` (6 bottles).
- 2026-12-28 v6: `email/moraine-basket-200.png`, Moraine 6-pack Basket product photo on the card colour.
