# Chicago 2027

Trip page for Chicago, **January 21 – 24, 2027**.

Live at <https://justinediaz099-dotcom.github.io/chicago-2027/>

## Editing it

Everything is one self-contained file: `docs/index.html`. No build step, no
`npm install` — open it by double-click to preview changes locally.

All trip content lives in the data constants at the top of the `<script>` block,
between the `TRIP DATA` banner and `end of editable data`:

| Constant | What it holds |
| --- | --- |
| `TRIP` | Title, year, start/end dates, `departureInstant` for the countdown |
| `FLIGHTS` | One object per leg. `[]` renders an empty state instead of fake rows |
| `STAYS` | One object per hotel/rental. `[]` renders an empty state |
| `TRAVELERS` | `[]` hides the "Who's going" section entirely |
| `DAYS` | One object per date; `items: []` renders the day as wide open |

Commented-out templates are left in `FLIGHTS` and `STAYS` — uncomment and fill.

Itinerary item icons come from `type`: `flight`, `food`, `coffee`, `bar`,
`museum`, `show`, `game`, `walk`, `train`, `tour`, `shop`, `hotel`, `drive`,
`rest`, `event`.

## Publishing

GitHub Pages serves from the `/docs` folder on `main`, so pushing is deploying.
First build after a push takes ~30–45 seconds.

## Photo credit

Hero and background photo: *Chicago skyline at sunrise* by
[Daniel Schwen](https://commons.wikimedia.org/wiki/File:Chicago_sunrise_1.jpg),
licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0).
The license requires the credit stay visible — it's in the page footer and the
hero corner. Keep it if you swap the image.
