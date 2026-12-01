# CampusLoop

Landing page for **CampusLoop**, an unofficial, student-run app for IMT Ghaziabad that sorts club and committee updates, events, NEEDZ stock and campus merch into one feed.

> CampusLoop is not an official app of IMT Ghaziabad and is not endorsed by the institute.

## Files

| Path | What it is |
|---|---|
| `index.html` | The home page (feed, Passion, NEEDZ, merch, clubs, Ask the Loop). No build step. |
| `concierge.html` | Concierge MVP: sign-up page for the personal WhatsApp digest. |
| `ops/console.html` | Operator console: writes each subscriber's digest and Ask replies, with WhatsApp links. Reads exports in the browser only. |
| `ops/PLAYBOOK.md` | How to run the Wizard of Oz and Concierge MVPs: setup, daily routine, metrics, privacy. |
| `config.js` | The one file to edit: Google Form IDs and where the live data comes from. |
| `loop.js` | Loads the live data and sends form submissions. |
| `styles.css` | Shared styles for every page. |
| `data/feed.csv`, `data/needz.csv` | The "live" content the app shows. Edit these (or a Google Sheet) to update the site. |
| `MASTER.md` | Design system: theses, colour/type/spacing/motion tokens. Every value in the page comes from here. |
| `manifest.webmanifest` | Install settings: app name, icons, full-screen mode, colours. |
| `sw.js` | Service worker: saves the page and images so the app opens offline. Bump `VERSION` in it after every change. |
| `icons/` | App icons (home screen, Android, favicon). |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |
| `assets/` | Passion banners (`passion-*`), merch photos and catalogue (`merch-*`). Add the IMT logo as `assets/imt-logo.png`; until then the page shows an "IMT" text badge. |

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8765
```

then visit http://localhost:8765.

## Running it as an MVP

CampusLoop runs as two no-backend MVPs. The full guide is in [ops/PLAYBOOK.md](ops/PLAYBOOK.md).

- **Wizard of Oz:** the feed and NEEDZ stock look live but come from `data/*.csv` or a Google Sheet that a person updates. **Ask the Loop** questions go to a Google Form and a person replies on WhatsApp.
- **Concierge:** students sign up on `concierge.html`. Every evening the operator opens `ops/console.html`, loads the sign-ups and sends each student a personal WhatsApp digest.

Until you add your Google Form IDs to `config.js`, the forms say "opening soon" and send nothing.

## Put it on GitHub Pages

You need a free GitHub account. GitHub Pages on the free plan needs a **public** repo, so everything here (code and images) is publicly visible.

**With the terminal**, from this folder:

```bash
gh auth login
```

```bash
gh repo create campusloop --public --source=. --push
```

Then on github.com open the repo, go to **Settings → Pages**, set **Source** to *Deploy from a branch*, pick **main** and **/ (root)**, and save. After a minute or two the site is live at `https://<your-username>.github.io/campusloop/`.

**Without the terminal:** create a new public repo on github.com, click **Add file → Upload files**, drag in everything from this folder (including the `assets` and `icons` folders), commit, then turn on Pages as above. Hidden files like `.nojekyll` may not show in Finder; press Cmd+Shift+. to see them.

**Updating the site:** edit, bump `VERSION` in `sw.js` (for example `campusloop-v2`), then commit and push. Phones pick up the new version the next time the app is opened online.

## Install on iPhone

Open the GitHub Pages link in **Safari**, tap **Share → Add to Home Screen**, then **Add**. CampusLoop opens full screen from its own icon and works offline after the first visit. (On Android, Chrome offers **Install app** from its menu.)

## Content sources

| Section | Source | Status |
|---|---|---|
| Passion 2026 | [Unstop fest page](https://unstop.com/college-fests/passion-2026-institute-of-management-technology-imt-ghaziabad-549077) and each event's Unstop page | Real: 4 to 6 Dec 2026, ₹3 lakh prizes, all 21 events with date, team size, prize pool, deadline and banner (`assets/passion-*`). Read 1 Dec 2026. |
| NEEDZ | [MADF Instagram post](https://www.instagram.com/p/DeE6HG2AMiu/) | Real: opened 5 Oct, 9:15 to 11:15 PM, E Block ground floor opposite I Block. Stock levels are placeholders. |
| Official merchandise (SAWC) | [Google Form](https://docs.google.com/forms/d/e/1FAIpQLScNAu0sH_qd2imx-ZXmEc6Q30o0mjWdse6buFQYXmoR5EeBwA/viewform) | Real: Official Winter Batch Apparel 2026, six items, prices, sizes XS to XXXL, product photos and catalogue (`assets/merch-*`). Organiser phone numbers cropped off the catalogue. |

## Adding an event

Each event appears in three places in `index.html`; search for `Passion 2026` to find them:

1. **Hero slips**: the `slips` array in the first `<script>` (category, who, short text).
2. **Home feed**: an `<article class="entry t-events" data-k="events">` in `#ledger`. Use `t-events`, `t-merch`, `t-needz` or `t-clubs` for the category colour.
3. **Passion cards** (optional): an `<article class="pcard">` in `#p-cult`, or an `<a class="mcard">` in `#p-mgmt`, with its banner in `assets/`.

Built with the genjutsu `paint` pipeline.
