# Liverpool Street Lunch Drop

Case-opening style roulette for deciding lunch around Liverpool Street. Hit **Open Case**, the reel spins, and wherever the gold line stops is lunch.

## How it works
- 20 spots split into 6 rarity tiers: Desk Lunch → Quick Bite → Proper Lunch → Treat Yourself → Big Spender → ★ Golden Ticket.
- Base odds: 50 / 26 / 14 / 7 / 2.6 / 0.4%. Odds re-normalise when filters empty a tier.
- Filters: budget (£ / ££ / £££) and max walk time from the station.
- **Veto and reroll** removes that spot for the session and spins again.
- Today's drop history is kept in the browser (localStorage), resets daily.
- Space bar spins. Sound via Web Audio; respects reduced-motion.

## Run
Single static file, no build. Open `index.html` in a browser, or host on GitHub Pages / Netlify.

## Edit the spots
Change the `SPOTS` array in `index.html`: `[name, food, walkMinutes, price 1-3, tier 0-5]`. Tier weights live in `TIERS`.
