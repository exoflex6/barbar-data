# Editing Barbar's live event calendar

Players open the calendar icon beside Discord on Minecraft's main menu. Opening it (or pressing Refresh) reads:

https://raw.githubusercontent.com/exoflex6/barbar-data/main/calendar.json

The JSON is read into memory. The mod does not install anything or save a calendar file on players' computers. No GitHub login/token is needed because this file is public. Changes appear on the next open/refresh after GitHub serves the new content; no mod rebuild or Minecraft/server restart is needed. If refresh fails, an already-open calendar labels its earlier data instead of pretending it is current.

## Change the schedule on GitHub

1. Open `calendar.json` in the repository.
2. Click the pencil (Edit this file).
3. Edit the dates/events, keeping valid JSON (quoted keys/text and commas between items).
4. Commit changes to `main`.
5. Open the calendar again or press Refresh in Minecraft.

The initial range is **December 20, 2026–January 9, 2027**. All event times are **Pacific time** (`America/Los_Angeles`), shown with AM/PM. Server Start is December 20 at **2:30 PM**. Border Fall is January 9 with **no time specified**. No Nether/End opening date has been invented.

## Add or edit a day

Each date appears at most once under `days`. Every day can have **zero, one, or two events**. Dates with no entry are displayed as empty days. For example, insert a day like this inside the `days` array (the date below is an example, not an announced opening date):

```json
{
  "date": "2026-12-25",
  "events": [
    {
      "title": "Nether Opens",
      "time": "16:00",
      "style": "nether",
      "description": "The Nether is now open."
    },
    {
      "title": "Community Event",
      "style": "special",
      "description": "Meet everyone on the server."
    }
  ]
}
```

Use 24-hour `HH:mm` in the file: `14:30` displays **2:30 PM**. Leave the entire `time` field out when a time is undecided. Do not write an empty time or invent midnight. `description` and `style` are optional.

| style | Appearance |
|---|---|
| `normal` | Quiet standard event |
| `special` | Gold highlighted border and subtle corner glow |
| `nether` | Warm Nether-colored highlighted border/glow |
| `end` | Purple End-colored highlighted border/glow |

Any event can use any of these styles. A day with a highlighted event gets its special border. Hover for full titles/descriptions, or select a day to read its events below the grid. Titles are limited to 48 characters and descriptions to 180. Text is literal: Minecraft formatting codes, control characters, commands and links as extra fields are not supported. No HTML/JavaScript runs.

Keep `version: 1`. The range and dates can be changed in the file, with at most six Sunday-start calendar rows (42 cells). Keep dates within the range, dates unique, no more than two events per day and the total file below 64 KB. Invalid JSON/data produces a friendly refresh error instead of partially displaying a broken schedule.
