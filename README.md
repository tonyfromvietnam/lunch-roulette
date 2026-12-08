# Lunch Drop - Liverpool Street

Can't decide on lunch? Spin the reel. Wherever the line stops, that's lunch - with a must-order dish and a map link to the exact spot.

Styled after the [Pivotal Partners](https://pivotalpartners.io/) site: white, black, Urbanist, thin rules.

![Lunch Drop desktop](docs/screenshot.png)

## Play
- **Live:** https://tonyfromvietnam.github.io/lunch-roulette/ (once GitHub Pages is on - see below)
- **Local:** open `index.html` in any browser. No install, no build.

## How it works
1. Hit **Spin** (or press Space).
2. Don't like it? **Spin again** removes it for this session and spins again.

**Every spot has the same chance.** All 15 spots are always in the draw, that's 6.7% each. There are no budget or walk filters; price and walk time are shown on the result as information only. The odds line under the reel shows the live figure as spots are spun away.

Colours are just labels for the kind of lunch:

| Colour | Label | Examples |
|---|---|---|
| ⚪ | Desk lunch | Tesco, M&S, Greggs |
| 🔵 | Quick bite | Chipotle, Tortilla, Honi Poke |
| 🟣 | Proper lunch | Three Uncles, Nando's |
| 🩷 | Treat | Moshi Moshi Sushi |
| 🔴 | Big spender | The Ivy City Garden |

More detail: [docs/HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md)

## Photos and dishes
- Every spot has a real photo in `img/<key>.jpg`, listed in the `PHOTOS` set. Photos come from Wikimedia Commons and Flickr under Creative Commons licences, each credited in [docs/CREDITS.md](docs/CREDITS.md). A spot without a photo shows a drawn illustration instead.
- "Must order" picks are house signatures and popular staples from each place's own menu. Sources: [docs/SOURCES.md](docs/SOURCES.md).
- Restaurant-owned photos (Instagram, Google Maps, their websites) are **not** used: they're copyrighted and this repo is public.
- The **Map** button opens the exact Google listing saved for each spot.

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
