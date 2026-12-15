# Adding or changing lunch spots

All spots live in the `SPOTS` array in `index.html`:

```js
// name, photo key, fallback icon, walk, price, tier, must order, recommended by, map link
['Three Uncles','threeuncles','bowl',4,2,2,'Three roast meats on rice','','https://share.google/wAewac6rry2eKTQdw'],
```

| Field | Meaning |
|---|---|
| name | Shown on the card |
| photo key | Loads `img/<key>.jpg`. Add the key to the `PHOTOS` set too |
| fallback icon | Drawn illustration used when there's no photo (list below) |
| walk | Minutes on foot from Liverpool Street station, shown on the result (not a filter) |
| price | 1 = under £10, 2 = £10–20, 3 = £20+, shown as £ symbols on the result (not a filter) |
| tier | 0 Desk lunch · 1 Quick bite · 2 Proper lunch · 3 Treat · 4 Big spender |
| must order | The dish shown on the result |
| recommended by | Who recommends it, shown under the dish, e.g. `Noah's recommendation` or `Team favourite` |
| map link | Google Maps link for the exact listing. Leave `''` to fall back to a name search |

## Adding a photo
1. Use a photo you're allowed to publish: your own, or an openly licensed one (Wikimedia Commons, Unsplash, Pexels).
2. Resize to ~600px wide, save as `img/<key>.jpg`.
3. Add `<key>` to the `PHOTOS` set in `index.html`.
4. Credit it in `docs/CREDITS.md` (author, licence, link).

Don't use photos from restaurants' websites, Instagram or Google Maps without permission.

## Available icons
`sandwich` `crisps` `sushi` `bowl` `wrap` `salad` `burger` `curry` `bagel` `steak` `stall` `croissant` `waffle` `chicken` `coffee` `pasta` `ticket`

New icon? Add a `<symbol id="yourname" viewBox="0 0 64 64">…</symbol>` to the SVG sprite at the top of `<body>`.

## Odds
Every spot has the same chance, so adding a spot lowers everyone else's odds slightly. To weight a place more heavily, list it twice.

## Tips
- Walk times are approximate - check them with the team.
