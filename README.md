# 🎰 Lunch Drop — Liverpool Street

Can't decide on lunch? Spin the reel. Wherever the red line stops, that's lunch.

![Lunch Drop desktop](docs/screenshot.png)

## Play
- **Live:** https://tonyfromvietnam.github.io/lunch-roulette/ (once GitHub Pages is on — see below)
- **Local:** open `index.html` in any browser. No install, no build.

## How it works
1. Pick your budget (£ / ££ / £££) and max walk time.
2. Hit **Spin** (or press Space).
3. Don't like it? **Nah, again** removes it for this session and spins again.

Rarer tiers are pricier and further away:

| Tier | Odds | Examples |
|---|---|---|
| ⚪ Desk lunch | 50% | Pret, Itsu, Tesco meal deal |
| 🔵 Quick bite | 26% | Spitalfields Market, Bleecker |
| 🟣 Proper lunch | 14% | Dishoom, Beigel Bake |
| 🩷 Treat | 7% | Hawksmoor, Blacklock |
| 🔴 Big spender | 2.6% | Sushisamba, Duck & Waffle |
| 🟡 Golden ticket | 0.4% | You pick, someone else pays |

More detail: [docs/HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md)

## Add or change spots
See [docs/ADDING-SPOTS.md](docs/ADDING-SPOTS.md). One line per place.

## Turn on GitHub Pages (one-time)
1. Repo → **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Push to `main`. The workflow in `.github/workflows/pages.yml` deploys it.

## Project layout
```
index.html                  # the whole app (HTML + CSS + JS, no dependencies)
docs/HOW-IT-WORKS.md        # odds, reel mechanics, storage
docs/ADDING-SPOTS.md        # how to edit the lunch list
docs/screenshot*.png        # README images
.github/workflows/pages.yml # auto-deploy to GitHub Pages
CHANGELOG.md
```

<img src="docs/screenshot-mobile.png" alt="Lunch Drop on mobile" width="260">
