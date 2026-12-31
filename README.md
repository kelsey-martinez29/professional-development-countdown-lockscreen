# Professional Development Countdown Lock Screen

**A personalized iPhone lock-screen studio that turns fellowship deadlines, a 38-task prep plan, and Scout workshop checkpoints into a live countdown you can export as wallpaper.**

Kelsey Martinez built this planner to work backward from the Claude Corps Fellowship submission date while teaching the Scouting America Programming Merit Badge with Troop 99.

**Live demo:** [https://kelsey-martinez29.github.io/professional-development-countdown-lockscreen/](https://kelsey-martinez29.github.io/professional-development-countdown-lockscreen/)

![Lock Screen Studio with iPhone preview, live countdown, and wallpaper export controls](docs/images/homepage.png)

## Features

- **Live T-minus countdown** to Tuesday, December 15, 2026 at 5:00 PM Pacific (`TARGET_ISO` in `index.html`). Days, hours, minutes, and seconds update every second. After the target, the timer holds at zero.
- **iPhone 17 Pro Max lock-screen preview** with a Dynamic Island-style T-minus label, current date and clock, fellowship progress, BSA requirement count, and a tappable 10-checkpoint roadmap.
- **1320 × 2868 PNG export** drawn on a hidden canvas, sized for an iPhone 17 Pro Max wallpaper. The download is named `Claude-Corps-iPhone17ProMax-LockScreen-<theme>.png`.
- **Four color themes:** Obsidian Teal, Claude Amber, Troop 99 Emerald, and Cyber Indigo. Theme choice updates the preview, page accents, and exported wallpaper.
- **38-task fellowship checklist** in five phases, from foundation courses through post-submission selection prep.
- **Programming Merit Badge tracker** for the six official requirements, mapped to Troop 99 Tuesday sessions.
- **Local progress saving** in the browser with `localStorage` key `claude_corps_countdown_v1` (theme plus completion state for checkpoints, tasks, and BSA requirements).
- **Calendar export** of the 10 T-minus checkpoints as an `.ics` file with a display alarm 30 minutes before each event.
- **Plan sharing:** copy a plain-text milestone list, or preview a mock iOS reminder banner for the next open checkpoint.
- **Embedded reference art:** a generated 9:16 lock-screen image and a Gemini Live session summary, stored inline in `index.html`.

The countdown target date has passed as of this writing, so a freshly loaded page shows `T-0 DAYS` and `0d 0h 0m`. Checkpoint dates, checklists, themes, and export still work.

## Screenshots

### Checklist and merit badge tracker

![38-task fellowship checklist beside the six Programming Merit Badge requirements](docs/images/checklist-tracker.png)

### Reminders and calendar export

![T-minus reminder cards with ICS download and copy-to-notes actions](docs/images/reminders-calendar.png)

### Mobile layout

![Lock Screen Studio on a narrow mobile viewport](docs/images/mobile-lock-screen.png)

### Exported wallpaper

The PNG below is a downscaled preview of a real 1320 × 2868 export from the Obsidian Teal theme. The file keeps empty space at the top so the iOS clock can sit above the countdown card.

![Downscaled preview of the exported iPhone lock screen wallpaper](docs/images/exported-lock-screen-preview.png)

The full-resolution export is committed at [`docs/images/exported-lock-screen.png`](docs/images/exported-lock-screen.png).

## Tech

| Layer | What this repo uses |
| --- | --- |
| Page | One standalone `index.html` file |
| Markup & behavior | HTML, CSS, and vanilla JavaScript |
| Styling | Tailwind CSS 3.4.17 from `cdn.tailwindcss.com`, plus custom CSS for the phone frame, glass cards, and theme variables |
| Type | Inter and JetBrains Mono from Google Fonts |
| Wallpaper | HTML Canvas 2D API (`canvas.toDataURL("image/png")`) |
| Persistence | Browser `localStorage` |
| Calendar | Client-generated iCalendar (`.ics`) with `VALARM` entries |
| Hosting | GitHub Pages from the `main` branch root |

The page runs as a static file. Tailwind and the webfonts load from CDNs, so the first paint needs a network connection.

## How to use

1. Open the [live demo](https://kelsey-martinez29.github.io/professional-development-countdown-lockscreen/), or open `index.html` in a modern browser.
2. Use **Lock Screen Studio** to watch the countdown, tap a T-minus checkpoint to mark it complete, pick a theme, and download the wallpaper PNG.
3. Use **38-Task & BSA Tracker** to check off fellowship tasks and merit badge requirements. Progress updates the studio widgets. **Reset All** clears checkpoints, tasks, and BSA requirements.
4. Use **Reminders & Calendar** to review the 10 checkpoints, download the `.ics` file, or copy the T-minus list for notes.
5. On iPhone, save the PNG to Photos and set it as the Lock Screen wallpaper.

To serve the file locally:

```bash
python3 -m http.server 8765
```

Then visit `http://127.0.0.1:8765/`.

## Customization

Most of the planner is data in the `<script>` block of `index.html`.

**In the UI (no code change):**

- Theme buttons
- Lock Screen Card Title and Motto / Schedule Subtitle (these update the preview and the PNG; they reset on reload)
- Checkboxes for the blackout-dates line, the export status card, and an optional mock iOS clock on the PNG

**In `index.html`:**

- `TARGET_ISO` — countdown deadline
- `THEMES` — accent colors and background gradient stops
- `MILESTONES` — the 10 T-minus checkpoints (code, date, time, title, detail)
- `BSA_REQS` — merit badge requirements and session labels
- `PHASES` — the five checklist phases and their tasks
- Default title and subtitle on `#inputCardTitle` and `#inputCardSub`
- Protected off-days shown in the lock-screen footer (`Nov 20`, `Nov 26`, `Nov 29`)

Theme and completion state persist in `localStorage`. Title, subtitle, and export checkboxes stay in the page until refresh.

## Project layout

```text
.
├── index.html          # App, styles, data, and inline reference images
├── README.md
└── docs/images/        # Screenshots and a sample wallpaper export
```

## Why I built it

I wanted a visual way to plan backward from career deadlines while tracking preparation for the Claude Corps Fellowship and my work teaching the Scouting America Programming Merit Badge. I used AI-assisted planning to turn milestones into manageable checkpoints and an exportable mobile wallpaper.
