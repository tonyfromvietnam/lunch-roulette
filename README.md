# Lunch Drop — Liverpool Street

Can't decide on lunch? Spin the reel. Wherever the line stops, that's lunch — with a photo, the dish reviewers rate most, and a map link.

Styled after the [Pivotal Partners](https://pivotalpartners.io/) site: white, black, Urbanist, thin rules.

![Lunch Drop desktop](docs/screenshot.png)

## Play
- **Live:** https://tonyfromvietnam.github.io/lunch-roulette/ (once GitHub Pages is on — see below)
- **Local:** open `index.html` in any browser. No install, no build.

## How it works
1. Pick your budget (£ / ££ / £££) and max walk time.
2. Hit **Spin** (or press Space).
3. Don't like it? **Spin again** removes it for this session and spins again.

**Every spot has the same chance.** With all 20 spots in the draw, that's 5% each. Filters shrink the draw, and the odds line under the reel shows the live figure.

Colours are just labels for the kind of lunch:

| Colour | Label | Examples |
|---|---|---|
| ⚪ | Desk lunch | Pret, Itsu, Tesco meal deal |
| 🔵 | Quick bite | Spitalfields Market, Bleecker |
| 🟣 | Proper lunch | Dishoom, Gunpowder, Beigel Bake |
| 🩷 | Treat | Hawksmoor, Blacklock, Ottolenghi |
| 🔴 | Big spender | Sushisamba, Duck & Waffle |
| 🟡 | Golden ticket | You pick, someone else pays |

More detail: [docs/HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md)

## Photos and reviews
- The app loads a photo from `img/<key>.jpg` for any spot listed in the `PHOTOS` set, and shows a drawn illustration otherwise. **Photos aren't added yet.** They'll come from Wikimedia Commons under open licences, each credited in `docs/CREDITS.md`.
- "Must order" picks come from published reviews (The Infatuation, Time Out, Condé Nast Traveler, The Guardian, Tripadvisor). Sources: [docs/SOURCES.md](docs/SOURCES.md).
- Restaurant-owned photos (Instagram, Google Maps, their websites) are **not** used: they're copyrighted and this repo is public.

## Add or change spots
See [docs/ADDING-SPOTS.md](docs/ADDING-SPOTS.md). One line per place.

## Turn on GitHub Pages (one-time)
1. Repo → **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Push to `main`. The workflow in `.github/workflows/pages.yml` deploys it.

## Project layout
```
index.html                  # the whole app (HTML + CSS + JS, no dependencies)
docs/SOURCES.md             # where each must-order pick comes from
docs/HOW-IT-WORKS.md        # odds, reel mechanics, storage
docs/ADDING-SPOTS.md        # how to edit the lunch list
docs/screenshot*.png        # README images
.github/workflows/pages.yml # auto-deploy to GitHub Pages
CHANGELOG.md
```

<img src="docs/screenshot-mobile.png" alt="Lunch Drop on mobile" width="260">
