# Daily Spend

A single-file, mobile-first daily expense tracker. Set a daily limit per category, log spending in a few taps, and watch progress bars turn green, yellow, or red as you approach your limits. It works offline, installs to an iPhone or Android Home Screen as a PWA, and keeps all data on your device.

No backend, no accounts, no build step, no dependencies.

## Features

- **Custom categories**: rename, set a daily limit, pick a colour (12) and an icon (15), add up to 12 categories.
- **Daily and total budgets**: per-category limits plus an overall daily total.
- **Live progress**: bars and a ring for each category and the day. Status badges are green under 70%, yellow from 70% to 99%, and red and pulsing at 100% or more.
- **Over-budget banner**: names exactly which category or total went over, and by how much.
- **Fast entry**: category tiles, big amount field, quick `+20 / +50 / +100 / +200 / +500` chips, optional note, time pre-filled to now.
- **Auto-reset at midnight**: Today rolls over on its own and the finished day is filed into History.
- **History and monthly view**: 7-day chart, expandable past days, and a month summary with month navigation and per-category breakdown. Each day keeps a snapshot of the limits in force that day, so changing limits never rewrites the past.
- **Paste and parse**: paste a bank SMS or Google Pay message and the amount, merchant note, and a guessed category are filled in for you.
- **Auto-capture**: a phone automation can open a link containing the payment message and the app logs it with no taps. Money received is ignored and duplicates are skipped.
- **Android share target**: share a payment message straight into the app from the share sheet.
- **Export**: JSON backup and CSV of all expenses.
- **iOS-style UI**: dark mode, glass cards, safe-area aware, large touch targets.

## Project structure

```
.
├── index.html            # the entire app (HTML, CSS, JS)
├── manifest.json         # PWA manifest, includes the Android share target
├── icon-192.png
├── icon-512.png
├── icon-512-maskable.png
└── README.md
```

## Run locally

Opening the file directly works for a quick look, but LocalStorage and installing to the Home Screen behave properly only from a real origin:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

To test on a phone on the same Wi-Fi, open `http://<your-computer-ip>:8000`.

## Deploy

Any static host works. Upload the whole folder (not only `index.html`, since the manifest and icons are needed):

- **Netlify Drop**: drag the folder onto <https://app.netlify.com/drop>. To update later, drop it onto the site's Deploys page rather than creating a new site.
- **GitHub Pages**: push to a repo, then Settings → Pages → deploy from the main branch.
- **Vercel / Cloudflare Pages**: import the repo, no build command, output directory is the root.

Your data is tied to the site's address. Keep using the same URL, because a new URL starts with an empty tracker.

## Install on a phone

**iPhone**: open the site in Safari, tap Share, then Add to Home Screen.

**Android**: open the site in Chrome, then menu, then Install app.

> On iPhone, the Home Screen app and Safari keep **separate** storage. If you use auto-capture (below), use the site in Safari only, since Shortcuts opens links in Safari.

## Auto-capture setup

The app cannot read SMS or Google Pay by itself, because browsers do not allow websites to do that. Instead your phone's automation opens a link that carries the message, and the app logs it.

The link format is:

```
https://YOUR-SITE/?auto=1&text=<url-encoded payment message>
```

Settings → Auto-capture shows your link with a Copy button, and lets you choose a fallback category for messages that match no category.

### iPhone (Shortcuts)

1. Shortcuts → Automation → **+** → **Message**. Set **Message Contains** to a word your bank always uses (for example `debited`), choose **Run Immediately**.
2. Add actions in this order:
   1. **URL Encode** with input **Shortcut Input**
   2. **Text**: your link up to `text=`, followed by the **URL Encoded Text** variable
   3. **Open URLs** with the Text from the previous step

Do not encode the whole link. Only the message must be encoded.

### Android (MacroDroid or similar)

Trigger: Notification Received (Google Pay and or your SMS app, text contains `debited` or `paid`). Action: open your link followed by the notification text.

### Android share sheet

After installing from Chrome, long-press a payment notification or message, tap Share, and choose Daily Spend. The Add sheet opens pre-filled. This uses the Web Share Target API, which iOS Safari does not support.

### How messages are interpreted

- Amounts are read next to `₹`, `Rs`, or `INR`.
- Words like credited, received, refund, or cashback mean the message is skipped.
- A merchant name is taken from phrases like `to X` or `at X`.
- Categories are guessed by matching merchant keywords (for example Swiggy, Uber, Amazon) against your category names. If nothing matches, the fallback category is used.
- The same amount and merchant within 3 minutes is treated as a duplicate.
- Auto-logged entries are marked `· auto` in Today's list.

Bank message formats vary, so check auto-logged entries now and then and delete any that are wrong.

## Data and privacy

- Everything is stored in the browser's LocalStorage under the key `dailySpend.v1`.
- Nothing is sent to any server, and there are no analytics or third-party scripts.
- Clearing the site's data in your browser deletes your expenses. Use Settings → Export backup regularly.
- There is currently no import button, so the JSON backup is for safekeeping and reading rather than one-tap restore.

## Limitations

- No cross-device sync, since there is no backend.
- Auto-capture needs the app to open briefly for each payment, because only the app's own page can write to its storage.
- On iPhone, Shortcuts cannot trigger from Google Pay notifications, only from SMS.
- Category guessing is keyword-based and best effort.

## Roadmap ideas

- Import from JSON backup
- Optional sync backend so auto-capture can run without opening the app
- Monthly budget override instead of the daily-limit estimate
- Recurring expenses

## Tech notes

- Plain HTML, CSS, and vanilla JavaScript in a single file
- LocalStorage persistence with a versioned state shape and migration from the earlier fixed-category format
- Icons are an inline SVG sprite, charts are CSS and SVG, no libraries

## License

MIT. See the LICENSE file
