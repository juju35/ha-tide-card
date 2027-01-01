# Changelog

## 1.0.6 - 2027-01-01

### Fixes
- **`animations: false`** stops everything that moves in the card: its transitions too, and what still moved outside the illustrated header. Its states and its buttons stay.

### Performance
- The JavaScript files of the release are minified: they are about a quarter smaller, so dashboards download and read them faster. Nothing else changes.

## 1.0.5 - 2026-12-27

### Fixes
- With the classic header (`illustration: false`), a page scrolled to its end no longer moves up when the card is drawn again.
- When a value changes, the card is updated in place instead of being written again: hover, focus, scroll and animations are kept.

## 1.0.4 - 2026-12-26

### Fixes
- The dashboard no longer jumps back up when the card is drawn again.

## 1.0.3 - 2026-12-13

### Fixes
- Mini card: `illustration: false` now applies to the collapsed view too. Only the expanded view honoured it: the collapsed card kept the illustrated header. It now shows the plain compact header — the trend badge, the port, the coefficient and the next tide line — and the zoom button works as before.

## 1.0.2 - 2026-12-10

### Fixes
- Translations: a card built while its language file was loading, before being attached to the page (masonry view, cached view, cold start of the iOS app), is redrawn once the file is in instead of staying in English. A file that fails to load is fetched again (after 1, 2, 4, 8 then 16 s), and the language picked in Home Assistant is fetched as soon as the card loads, along with the page's.
- Visual editor: option labels and choices are translated again once the language's file is in.
- High and low water tiles: 10 px corner radius, like the tiles of the other ha-* cards.

## 1.0.1 - 2026-12-10

### Fixes
- Status pill: placed again whenever the card's width changes, even by a fraction of a pixel. The width was rounded, so a card crossing a CSS breakpoint by a quarter of a pixel kept the old placement, the title cut beside the label.
- Status pill: a title or a label cut by less than a pixel is now seen — their whole widths are measured from their text (fractional), not from the whole-pixel scroll and client widths.

## 1.0.0 - 2026-11-27

### Features
- First version: `custom:tide-card` and `custom:tide-mini-card`.
- The curve of the day with the time and height now, the high and low waters as tiles (the next one outlined), the coefficients of the coming 7 days with spring tides in amber.
- Illustrated header: a sea whose level follows the tide, drifting waves, a lighthouse that shines by night (dark theme).
- Adapters for Marées France (tides, measured water levels and coefficients from its websocket commands), NOAA Tides (core and the Flight-Lab / jshufro fork), World Tides (core and custom), UKHO Tides and Norwegian Tide, and a manual `mapping` for anything else.
- Visual editor for both cards, 22 languages.
