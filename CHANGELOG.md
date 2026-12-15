# Changelog

## 0.8.0 - 2026-12-15
- Each result now shows who recommends it, under the must-order dish (e.g. "Noah's recommendation", "Team favourite").
- Removed The Ivy City Garden.
- 26 spots in the draw, 3.8% each.
- Pages deploy fixed: separate build and deploy jobs with a retry.

## 0.7.0 - 2026-12-14
- Removed McDonald's and Spitalfields Market.
- Added 14 spots: Two Roosters, Bleecker Burger, The Salad Project, The Lord Aberconway, atis, Farmer J, Garbanzos, SushiDog, Dumpling Shack, Birley, Smokoloko BBQ, Pret A Manger, Austin Friars Balls Brothers, Franco Manca. Each has a real photo and its Google listing as the Map link.
- 27 spots in the draw, 3.7% each.

## 0.6.0 - 2026-12-08
- Removed the budget and walk-time filters. All 15 spots are always in the draw at 6.7% each; price and walk time now show on the result as information only.
- Removed the Pivotal Partners logo from the header.

## 0.5.0 - 2026-12-08
- Real photos for all 15 spots in `img/`, from Wikimedia Commons and Flickr under Creative Commons licences (see docs/CREDITS.md). Illustrations remain as the fallback for any future spot without a photo.

## 0.4.0 - 2026-12-08
- Replaced all 20 spots with 15 Liverpool Street picks: Three Uncles, Nando's, Mesi Cafe, The Ivy City Garden, Chipotle, Tortilla, McDonald's, Tesco, Spitalfields Market, M&S, Greggs, Honi Poke, Coco di Mama, Moshi Moshi Sushi, Assenheims 56.
- The Map button now opens each spot's exact Google listing.
- Removed the Golden ticket.
- Walk times set from routed walking minutes from Liverpool Street station; prices from each listing's price-per-person range.
- New chicken, coffee and pasta icons. "Must order" picks are now house signatures and popular staples (see docs/SOURCES.md).

## 0.3.0 - 2026-12-02
- Restyled to match pivotalpartners.io: white and black, Urbanist, thin rules, square corners.
- Equal odds: every spot in the draw has the same chance. Tiers are colour labels only.
- Photo support: drop `img/<key>.jpg` in and list the key in `PHOTOS`. Illustrations show until then.
- "Must order" dish per spot from published reviews, with rating where available.

## 0.2.0 - 2026-12-02
- Light, chill redesign: Liverpool Street skyline header, illustrated food cards, minimal text.
- Live odds shown as coloured dots; recent drops shown as icons.
- "Nah, again" veto and reroll.
- GitHub Pages deploy workflow and docs.

## 0.1.0 - 2026-12-02
- First prototype: case-opening reel, 6 rarity tiers, budget and walk filters.
