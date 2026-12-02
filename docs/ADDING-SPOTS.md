# Adding or changing lunch spots

All spots live in the `SPOTS` array in `index.html`:

```js
// name, photo key, fallback icon, walk, price, tier, must order, review note
['Bleecker Burger','bleecker','burger',6,2,1,'Bacon cheeseburger','Time Out ★★★★★'],
```

| Field | Meaning |
|---|---|
| name | Shown on the card |
| photo key | Loads `img/<key>.jpg`. Add the key to the `PHOTOS` set too |
| fallback icon | Drawn illustration used when there's no photo (list below) |
| walk | Minutes on foot from Liverpool Street station |
| price | 1 = under £10, 2 = £10–20, 3 = £20+ |
| tier | 0 Desk lunch · 1 Quick bite · 2 Proper lunch · 3 Treat · 4 Big spender · 5 Golden ticket |
| must order | The dish shown on the result |
| review note | Optional rating line, e.g. `The Infatuation 8.0` |

## Adding a photo
1. Use a photo you're allowed to publish: your own, or an openly licensed one (Wikimedia Commons, Unsplash, Pexels).
2. Resize to ~600px wide, save as `img/<key>.jpg`.
3. Add `<key>` to the `PHOTOS` set in `index.html`.
4. Credit it in `docs/CREDITS.md` (author, licence, link).

Don't use photos from restaurants' websites, Instagram or Google Maps without permission.

## Available icons
`sandwich` `crisps` `sushi` `bowl` `wrap` `salad` `burger` `curry` `bagel` `steak` `stall` `croissant` `waffle` `ticket`

New icon? Add a `<symbol id="yourname" viewBox="0 0 64 64">…</symbol>` to the SVG sprite at the top of `<body>`.

## Odds
Every spot has the same chance, so adding a spot lowers everyone else's odds slightly. To weight a place more heavily, list it twice.

## Tips
- Walk times are approximate — check them with the team.
