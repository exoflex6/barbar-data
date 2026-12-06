# Barbar calendar: custom event colors

Edit `calendar.json` on the `main` branch of this repository. Commit your change, then reopen the calendar or press **Refresh** in Minecraft. The updated companion reads this public JSON into RAM; it does not save a calendar file on players' computers. No mod rebuild or server restart is needed for later event/color changes.

The calendar uses **version 2** now. Replace old `style` fields with `color` and `special`.

## Event example

```json
{
  "title": "Nether Opens",
  "time": "16:00",
  "color": "#FF8844",
  "special": true,
  "description": "The Nether is now open."
}
```

- **`color`**: any six-digit RGB hex code, written as a quoted string `"#RRGGBB"`. Both uppercase and lowercase work. There are no fixed color categories.
- **`special: true`**: add the colored standout day border and subtle glow. The event name uses the chosen color too.
- **`special: false`** (or omit it): color the event name without the standout day border.
- Omit `color` for the default muted color (`#8E938C`).
- **`time`** uses 24-hour `HH:mm`: `14:30` displays 2:30 PM. Omit the whole field for an untimed event.
- **`description`** is optional.

Examples: gold `#F8D64A`, orange `#FF8844`, purple `#B388FF`, teal `#31D6C5`, blue `#5CA8FF`, pink `#FF79B0`. You can use any other RGB value, including black or white; choose colors that stay readable on the dark calendar.

## Add a date

Each date appears once in `days` and has up to **two events**:

```json
{
  "date": "2026-12-25",
  "events": [
    {"title": "Example Event", "color": "#31D6C5", "special": true},
    {"title": "Another Example", "time": "18:00", "color": "#FF79B0", "special": false}
  ]
}
```

These are examples, not scheduled opening dates. Scheduled events are **Server Start on December 20, 2026 at 2:30 PM Pacific**, **End Fight on December 27, 2026 at 4:00 PM Pacific**, **Nether Opens on Tuesday, December 22, 2026 at 2:00 PM Pacific**, **Wither Fight on January 3, 2027 without a specific time**, and **Border Fall on January 9, 2027 without a specific time**.

The top-level fields are `version`, `title`, `startDate`, `endDate`, `timeZone`, and `days`. Time zone is `America/Los_Angeles`. Dates use `YYYY-MM-DD`, must be unique and within the displayed range. Dates with no entry are empty. Keep `version: 2`, at most six Sunday-start rows/42 cells, titles up to 48 characters, descriptions up to 180, and the file below 64 KB. Use valid JSON with no trailing commas.

December/January month backgrounds and headings remain separate from event colors. The white selection outline remains independent of event colors. Colors and special flags are not added to event names or tooltip labels. If two special events share a day, the first special event supplies its border color; each event name keeps its own color.

The updated client can still read old version-1 style calendars during migration, but newly edited calendars should use version 2 and color codes. Update the companion before switching an older installation to version 2.
