# Cut Command v2

A single-file mobile web app for tracking a sub-15% body-fat cut. Auto-detects day type from the weekday, sets macro targets, offers one-tap meal logging, and delivers weekly weigh-in verdicts from your 7-day rolling average.

All data is stored locally on your device (localStorage). No accounts, no backend, no cost.

## What's new in v2

- **Date navigation** — arrows in the header step to previous days so you can back-fill meals and weigh-ins you forgot to log. Future dates are blocked. "Jump to today" returns you home.
- **RECOVERY day type** (1,700 cal / 160P / 170C / 48F) — for the day after a hard run or a big unplanned deficit. Refill the tank instead of digging deeper.
- **Auto recovery suggestion** — if yesterday logged a hard/long run or came in 450+ cal under its own target, today's screen suggests switching to Recovery with one tap.
- **Long run tier (60m+)** — adds 500 cal / 70g carbs to the day's base targets. Deliberately does NOT replace every calorie burned; the plan philosophy is partial compensation.
- **7-day balance strip** — average intake vs average target across logged days, so one big day is judged in weekly context rather than daily isolation.
- **Bedtime-relative guidance** — the "Next Move" engine now works from hours remaining until 10:30pm, not clock time. Waking at 1pm no longer triggers nonsense alerts.
- **Flex / social presets** — burger (bun + cheese), bunless burger, carne asada, grilled chicken leg, street tortillas, pizza slice. Estimates for real life.
- **Protein latte preset** under Snacks.
- **Import backup** — restore an exported JSON onto a new phone or after cleared browser data. Export was always there; now the round trip is complete.

## Files

- `index.html` — the entire app (React via CDN, no build step)
- `manifest.json` — home screen install support
- `icon-192.png` / `icon-512.png` — app icons (unchanged from v1)

## Deploy / update

New install: upload all four files to a public GitHub repo root, enable Pages (Settings → Pages → deploy from `main`, root), open the URL in Safari, Share → Add to Home Screen.

**Updating from v1:** replace only `index.html` in your repo (GitHub web editor works from your phone), commit, wait ~1 minute, then force-close and reopen the home-screen app. Your existing data is untouched — it lives on the device, not in the repo.

## Backup habit

Weigh-In tab → "Export All Data" every Sunday after the weekly review. Store the JSON somewhere off-device. "Import Backup" restores it.
