# Bin Day Card

A Home Assistant dashboard card that answers one question at a glance: **which bins do I put out tonight?**

![Bin Day Card](images/example-en.png)

- A big banner on top: *Put out tonight: Organic and Plastic*, in the colour of the bin. On collection day it switches
  to *Collection today* until the pickup time, then to the next collection.
- One tile per bin with the days left. The bins you need now are in full colour; the others are dimmed, so your eye
  goes straight to what matters.
- A strip with the next 14 days, today outlined. Two collections on the same day share the square diagonally.
- No animations, works at phone width, follows your light or dark theme.

| Collection tomorrow | On a phone |
|---|---|
| ![Italian, put out tonight](images/example-it.png) | ![Phone width](images/example-phone.png) |

## Requirements

- Home Assistant 2024.8 or newer.
- Collection dates in Home Assistant. The easiest source is the
  [Waste Collection Schedule](https://github.com/mampfes/hacs_waste_collection_schedule) integration, which supports
  hundreds of collection services: the card reads its calendar. Any other calendar works too, as long as each event
  title names the waste type.

## Installation

### Marketplace (Home Assistant 2026.11 and newer)

Open **Settings → Marketplace**, search for **Bin Day Card** and install it. The dashboard resource is added for you. Reload the page in the browser afterwards.
If the card does not show up in the search, add it by link instead: choose **Add from link** and paste
`https://github.com/AldebaranPrimo/bin-day-card`.

### HACS (before 2026.11)

In HACS, search for **Bin Day Card** and download it. Alternatively, HACS → three dots → **Custom repositories** → add
`https://github.com/AldebaranPrimo/bin-day-card` with type **Dashboard**, then download **Bin Day Card**.

### Manual

Copy `bin-day-card.js` to `/config/www/`, then add a dashboard resource (Settings → Dashboards → three dots →
Resources) with URL `/local/bin-day-card.js` and type **JavaScript module**.

## Configuration

The shortest configuration has no options at all. The card finds the calendar of Waste Collection Schedule (the first
`calendar.waste_collection_schedule…` entity, otherwise the first calendar of the integration), creates one bin per
event title and guesses colours and icons from the names:

```yaml
type: custom:bin-day-card
```

Usually you will want your own names, colours and order:

```yaml
type: custom:bin-day-card
calendar: calendar.waste_collection_schedule_my_town
bins:
  - name: Organic
    match: [Organic, Organic Waste]   # the event titles in the calendar, if different from the name
    color: "#6e3a1a"
    icon: mdi:food-apple-outline
  - name: Plastic & cans
    match: [Packaging, Recycling]
    color: "#1e6fd9"
  - name: Paper
    match: [Paper, Paper & Cardboard]
    color: "#ffd500"
  - name: Garden
    match: [Green waste, Garden waste]
  - name: General waste
    color: "#4a4e55"
```

### Waste Collection Schedule 3.0

Version 3.0 of the integration renames most waste types to standard names in the Home Assistant language (for example
*Recycling*, *Paper & Cardboard*, *Organic Waste*, or *Differenziata*, *Carta e cartone*, *Organico* in Italian).
After updating, check `match` and `name` of your bins: a title written with the old name no longer finds its dates.
The right name is the one you read in the calendar (open the calendar entity, or the Calendar page of Home Assistant).
Alternatively, give the type its old name again with the `alias` option of the integration. New entries of the
integration are also named after their title (`calendar.my_town` instead of `calendar.waste_collection_schedule_…`):
the card still finds them without options.

### Card options

| Option | Default | Description |
|---|---|---|
| `calendar` | first `calendar.waste_collection_schedule…`, otherwise the first calendar of Waste Collection Schedule | Calendar entity to read, or a list of calendars. `""` or `[]` reads no calendar (sensors only, see `entity`). A calendar that cannot be read is named on the card; the others still show their dates. |
| `bins` | one per event title | List of bins, see below. The order is the order of the legend and of bins due on the same day. |
| `title` | *Waste collection*, translated | Card title. `""` hides the title row. |
| `days` | `14` | Days shown in the strip, a whole number from 1 to 31. |
| `lookahead_days` | `60` | How far ahead the card looks for the next date of each bin, a whole number from 1 to 366. |
| `day_switch_time` | `10` | Whole hour (0-23) after which today's collection counts as done, like `day_switch_time` in Waste Collection Schedule. |
| `language` | Home Assistant language | `en`, `it` or `de`; other languages fall back to English. |
| `show_summary` | `true` | `false` hides the banner at the top (*Put out tonight: ...*). The tiles still show the bins you need now in full colour. The banner stays visible when no collection is found, so the card can say why it is empty. |
| `show_tiles` | `true` | `false` hides the row of bin tiles. |
| `show_strip` | `true` | `false` hides the strip of days. With `show_tiles: false` as well, only the title, the banner and the legend are left (hide those too with `title: ""`, `show_summary: false` and `show_legend: false`; the line that names a calendar that cannot be read always stays): a compact card for a phone. |
| `show_legend` | `true` | Colour legend at the bottom of the card. |
| `highlight_sunday` | `true` | Sunday labels in red. |
| `tap_entity` | the calendar | Entity whose details open when the card is tapped. `""` disables the tap. |

### Bin options

| Option | Default | Description |
|---|---|---|
| `name` | required | Name shown on the card. |
| `match` | `name` | Exact event title (or list of titles) of this bin in the calendar. Case does not matter. A value with `*` is a pattern, where `*` stands for any text: `*papier*` matches every title that contains "papier", `Papiertonne*` every title that starts with it. |
| `color` | guessed from the name, or a palette colour | Bin colour, as `#rrggbb`. |
| `text_color` | black or white, whichever reads better | Text colour on the full-colour tile and banner, as `#rrggbb`. |
| `icon` | guessed from the name, or `mdi:trash-can-outline` | Any `mdi:` icon. |
| `entity` | none | Optional sensor whose attribute names are `YYYY-MM-DD` dates, all for this bin: for example a Waste Collection Schedule sensor with `details_format: upcoming` and `types:` limited to this one waste type. Its dates are added to the ones found in the calendar. |

Guessed colours and icons: paper yellow, plastic and packaging blue, glass green, organic brown, garden ochre,
general waste dark grey. They recognise a few words in English, Italian, German, French, Spanish and Dutch, and the
standard names that Waste Collection Schedule 3.0 gives to these types in the same languages; set `color` and `icon`
when the guess is wrong.

## Translations

Texts live in the `STRINGS` object at the top of `bin-day-card.js`. Pull requests with new languages are welcome.

## Credits

The idea for the layout came from the waste bins in a dashboard shared on Reddit by u/Vegetable-Volume-161
([post](https://www.reddit.com/r/homeassistant/comments/1xppcvd/our_dashboard_from_germany_energy_carousel_waste/)).
Thanks for the inspiration: the design and the code of this card were developed independently from that starting point.

## More cards

Other cards in the same style:

- [Battery Check Card](https://github.com/AldebaranPrimo/battery-check-card): finds every battery in your home and shows which ones to replace now.
- [Appliance Energy Card](https://github.com/AldebaranPrimo/appliance-energy-card): what is running on your smart plugs, with power and energy per day.
- [Tractive Pet Card](https://github.com/AldebaranPrimo/tractive-pet-card): your pet's activity goal, collar and history from the Tractive integration.

## Licence

[MIT](LICENSE)
