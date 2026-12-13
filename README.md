# MoneyWise — Pocket Money & Savings Tracker

**Ignite AI Buildathon (IAIB) 2026 · Screening Project**

MoneyWise helps Indian high school students see where their pocket money goes and plan how much to save. A student logs money received and spent in ₹, sets a savings goal with a target date, and gets a live dashboard, charts and smart alerts. It runs fully in the browser: no login, no sign-up, no server.

**Live app:** `https://<your-username>.github.io/<repo-name>/` *(replace after enabling GitHub Pages)*
**Demo video:** `<unlisted YouTube / Google Drive link>`

## Who it helps

Students aged roughly 13–18 who get pocket money and want to save for something specific, such as headphones, a book set or a trip. The sample user is Kabir, who wants to save ₹2,000 for headphones.

## Screenshots

![Dashboard](screenshot-dashboard.png)
![History](screenshot-history.png)
![Coach & Extras](screenshot-coach.png)

## Features

### Mandatory features (F1–F6)

| # | Feature | What it does |
|---|---------|--------------|
| F1 | Add an entry | Form with Date, Money In/Out, Category, Amount (₹) and optional Note. Rejects blank fields, zero or negative amounts, non-numeric amounts, invalid dates and future dates, with inline error messages. |
| F2 | Saved history | All entries listed newest first with ₹ amounts (Indian number format), category badges, notes, and green/red Money In/Out indicators. Saved in `localStorage`, so they survive refresh and reopening. |
| F3 | Edit and delete | Every record has Edit and Delete. Edit reopens the form with the record loaded; delete asks for confirmation. Totals, chart, progress bar and alerts update immediately. |
| F4 | Filter and search | Category dropdown, From/To date range, a "This week (last 7 days)" button and a live search across notes and categories. |
| F5 | Goal and dashboard | Set a goal name, amount and date. Dashboard shows Money Received, Money Spent, Balance, a goal progress bar (% achieved and ₹ remaining) and a doughnut chart of spending by category (Chart.js, with a CSS fallback donut if the library cannot load). |
| F6 | Smart alerts | Three alerts that recalculate on every change (see below). |

### Smart alerts

1. **Daily goal pace (date-based):** "Save ₹X a day to reach your goal in Y days." Handles goal reached, target date passed, deadline today and no goal set.
2. **Top category share:** "[Category] is X% of your spending."
3. **Weekly insight:** spending over the last 7 days including today (compared with the 7 days before), or a warning when nothing has been logged for 3 or more days.

### Bonus features (Coach & Extras tab)

- **Monthly spending budget:** set a cap and see a bar that turns amber at 80% and red at 100%.
- **No-spend streak:** consecutive days with no Money Out, counting today.
- **Milestones and badges:** First ₹500 saved, ₹1,000 club, Goal getter, Smart budgeter, 3-day no-spend streak, Tracker.
- **Rule-based money coach:** up to three tips built from the student's own category shares, daily savings target and weekly spending. No AI API is called at runtime.
- **Notification settings:** switch each dashboard alert on or off, and optionally enable browser notifications for budget warnings (80% and 100%) and 3+ days without an entry. Settings are saved in `localStorage`.
- **Reset Demo Data** and **Clear All Data** buttons.

## How to run

1. Download or clone this repository.
2. Open `index.html` in a browser (an internet connection is needed to load the CDN libraries).

To publish: push to GitHub, then go to **Settings → Pages**, choose the `main` branch and the root folder, and save.

## Tools and libraries used

| Tool | Use |
|------|-----|
| Claude (Anthropic AI assistant) | Generated the initial code and this README from my prompt; I reviewed and tested the result |
| HTML5, CSS3, JavaScript (vanilla) | App structure, logic and validation |
| [Tailwind CSS](https://tailwindcss.com/) (CDN) | Styling and responsive layout |
| [Chart.js](https://www.chartjs.org/) 4.4.1 (CDN) | Spending-by-category doughnut chart |
| [Google Fonts](https://fonts.google.com/) (Bricolage Grotesque, Figtree) | Typography |
| Browser `localStorage` | Saving entries, goal and budget on the device |
| GitHub Pages | Hosting |

## Ethical and responsible AI note, and data privacy

- **Fictional data only.** All demo entries (including "Kabir") are made up. Please do not enter real personal or financial details.
- **Local storage only.** Everything stays in your own browser's `localStorage`. Nothing is sent to any server.
- **Zero tracking.** No analytics, cookies, accounts or advertising.
- **No secrets.** The repository contains no API keys, passwords or credentials.
- **Transparent coaching.** The Money Coach uses plain rules over your own entries, so every tip can be explained. It is guidance for building habits, not financial advice.
- **AI disclosure.** AI (Claude) was used to build this project, as allowed by the IAIB rules.

## Project structure

```
index.html   # the whole app: HTML + Tailwind + JavaScript
README.md
```

## Possible next steps

Recurring pocket money, CSV export, multiple goals, and a Hindi interface.

*Built for IAIB 2026.*
