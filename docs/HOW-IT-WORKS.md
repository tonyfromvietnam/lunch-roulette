# How it works

## The roll
1. The app builds the **eligible pool**: every spot, minus anything vetoed this session. There are no budget or walk filters.
2. It picks one spot at random. **Every eligible spot has exactly the same chance** (1 ÷ spots in the draw). Tiers don't affect the odds; they only colour the cards.

The winner is decided *before* the animation starts. The reel just shows it.

## The reel
- 72 cards are generated; the winner is placed at card 62.
- The strip slides with an ease-out curve over ~6 seconds and stops at a random point inside the winning card, so near-misses look real.
- A soft tick plays each time a card passes the line; a chime plays on landing.
- With *reduce motion* turned on in the OS, the spin takes 0.7 s.

## The map link
Each spot carries its own Google Maps link. The **Map** button on the result opens that exact listing; a spot without a link falls back to a Google Maps search for its name near Liverpool Street.

## Storage
- The last 6 drops for **today** are kept in the browser's `localStorage` (key `lunchdrop`) and reset the next day.
- Nothing is sent anywhere. No accounts, no tracking, no server.

## Tech
Single static `index.html`: plain HTML/CSS/JS, inline SVG illustrations (photos when added to `img/`), Web Audio for sound, Google Fonts (Urbanist, matching pivotalpartners.io). Works offline apart from fonts.
