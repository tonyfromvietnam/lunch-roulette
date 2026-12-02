# Adding or changing lunch spots

All spots live in the `SPOTS` array in `index.html`:

```js
// name, icon, walk (min), price 1-3, tier 0-5
['Pret','sandwich',2,1,0],
```

| Field | Meaning |
|---|---|
| name | Shown on the card |
| icon | One of the illustrations below |
| walk | Minutes on foot from Liverpool Street station |
| price | 1 = under £10, 2 = £10–20, 3 = £20+ |
| tier | 0 Desk lunch · 1 Quick bite · 2 Proper lunch · 3 Treat · 4 Big spender · 5 Golden ticket |

## Available icons
`sandwich` `crisps` `sushi` `bowl` `wrap` `salad` `burger` `curry` `bagel` `steak` `stall` `croissant` `waffle` `ticket`

New icon? Add a `<symbol id="yourname" viewBox="0 0 64 64">…</symbol>` to the SVG sprite at the top of `<body>`.

## Changing the odds
Edit `w` in the `TIERS` array. Weights don't need to add up to 100 — they're relative.

## Tips
- Keep each tier stocked with at least 2 spots so the reel looks varied.
- Walk times are approximate — check them with the team.
