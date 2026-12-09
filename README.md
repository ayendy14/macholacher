# לוז חזרות למופע התרמה — Rehearsal Schedule for a Fundraising Show

A small, single-page website for booking rehearsal time in two dance studios ahead of a fundraising show. The interface is in Hebrew and laid out right-to-left.

**Live page:** https://ayendy14.github.io/macholacher/

## What it does

- **Weekly schedule** — shows Sunday to Friday (or Sunday to Saturday, if admin turns Saturday on), 08:00 to 23:00, with two columns per day: the large studio (סטודיו גדול) and the small studio (סטודיו קטן). On a phone it shows two days at a time.
- **Booking a rehearsal** — click an empty slot (the top or bottom half of a slot picks the quarter hour), enter a name, pick a studio, a start time (hour and minutes, in 15-minute steps), a length (30, 45 or 60 minutes) and a colour. A live summary shows the resulting time range. Existing bookings can be edited or deleted by clicking them.
- **Colour ring** — colours are chosen on a ring of bright shades, so bookings stay readable; text on light colours turns dark automatically. Each device remembers the colour its user last booked with.
- **Booking rules** — a booking cannot overlap another booking or a fixed class in the same studio, cannot run past closing time, and cannot fall on Saturday unless admin has turned Saturday on. Each person is limited to one rehearsal per week.
- **Countdown** — a badge at the top counts down to the show date (default: 11 February 2027), in months and weeks, then in days during the last week, with the total number of days shown alongside.
- **Live updates** — the page refreshes its data every 20 seconds while in use, every minute when idle, and immediately when you return to the tab.
- **Safety nets** — a loading screen on first entry, and a warning before closing a booking form that has unsaved changes.

## Admin mode

The faint lock icon in the top corner opens a password prompt. An admin can:

- Maintain the **fixed weekly timetable** (מערכת שעות קבועה) of regular classes, which block those slots every week.
- Create bookings with any start and end time, in black or gray as well as the colour ring, and bypass the one-per-week limit.
- **Lock** a booking (🔒) so others cannot change it.
- **Highlight** a booking (⭐) — it glows on the schedule, useful for run-throughs and other key rehearsals.
- View the **history** (היסטוריה) of the last 300 changes: who booked, edited or deleted what, and when.
- Change or remove the **show date** used by the countdown.
- **Add or remove Saturday** from the schedule. Hiding Saturday keeps its existing bookings and classes; they reappear when it is turned back on.
- **Reset** all rehearsals, optionally with the fixed timetable too. This cannot be undone.

## Show order

**For everyone**
- **🎭 הוספת ריקוד** — anyone can propose a dance: creator's full name, dance name, song name, the **song file** (MP3 or similar, up to 15 MB — uploaded to Google Drive), piece length (like `3:30`, filled in automatically from the song) and dancers' full names. A proposed dance waits for admin approval and is not visible to anyone else.
- **Updating a dance** — in the same form, choose **עדכון ריקוד ששלחתי**. On the same phone or computer, earlier dances can be picked from a list to fill the form. Send it with the same dance name; without a new file, the old song is kept. The update also waits for admin approval.
- **סדר המופע** — once admin releases an order, a tab appears showing only the numbered dance names, breaks (☕) and speeches (🎤). Dancers, creators and songs are never shown.

**For admin** (two extra tabs)
- **ריקודים** — all dances, with ▶ to listen and 📁 to open the song in Google Drive. Proposed dances wait here with ✔ approve, ✎ edit and ✕ reject.
  - A proposal with the same name as an existing dance is matched to it automatically (or pick the match by hand under **מחליף את**), with a summary of what changed. **✔ אישור והחלפה** replaces the old dance, which keeps its place in every order; a new song replaces the old one, which goes to the Drive trash.
  - Admin can also add, edit and delete dances; deleting one removes it from every order.
- **סדר המופע** — build one or more orders (new, duplicate, rename, delete):
  - **Drag** the ⠿ handle to reorder. Add a **break** (☕, with an optional length in minutes) and tick **🎤 נאום** on a dance that has a speech with it (the tick moves together with the dance).
  - **Clash highlight** — a dance turns red when the same dancer appears in another dance too close by. **מרווח בין הופעות** sets how many dances must separate them (default 1, so only back-to-back is a clash; 0 turns the check off). A break between two dances counts as enough separation. Names are compared ignoring case and extra spaces.
  - **🔒 Lock** keeps a dance (or break) on its row — for example "first", "last" or "number 15". Dragging other dances never moves a locked one.
  - **🎲 יצירת סדר** fills every unlocked dance in a random order that respects the spacing rule. Locked items and breaks stay where they are. If no clash-free order exists, it picks the closest one and says how many dances still clash.
  - **פרסום לכולם** copies the current order for everyone to see. Later edits to the draft stay private until **עדכון הפרסום** is pressed. **ביטול הפרסום** takes it down for everyone, and is always available while something is published.
  - **▶ ניגון כל הסדר** — the run-through player plays every song in order, one after another, in a bar at the bottom of the screen. ▶ on a dance starts from there. It stops at each break (press **הבא** to go on), skips dances that have no song and says which, and loads the next song in advance. Turning off **המשך אוטומטי** makes it stop after every song.

Dancers are matched by exact name, so type each dancer the same way in every dance. When admin edits a dance, the names already in use are offered as buttons to click.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: layout, styling and logic in one file. |
| `Sortable.min.js` | [SortableJS](https://github.com/SortableJS/Sortable) 1.15.2 (MIT licence), the drag-and-drop library for the show order. |
| `icon.png` | Icon for the browser tab and phone home screen. |

## Where the data lives

No data is stored in this repository. The page talks to a separate **Google Apps Script web app** backed by a Google Sheet, whose address is set in the `API_URL` line of `index.html`. That script is not part of this repository. It must answer three requests:

- `getAll` — return all bookings, classes and settings (plus history, dances, draft orders and the music folder link for an admin only).
- `write` — save or delete a single record (in `bookings`, `classes`, `history`, `settings`, `dances` or `lineups`). Dances, orders, classes and settings are admin only.
- `upChunk` and `putDance` — upload a song in 3 MB pieces, then save a dance. Visitors may only add a *new* dance, and it is always pending.
- `approve` — admin approves a proposal, as a new dance or replacing an existing one.
- `getAudio` — admin only: a song, in pieces, for the run-through player.
- `check` — verify the admin password.

Songs are stored in a Google Drive folder called **מוזיקה - סדר המופע**, in the Drive of the account that owns the script, named "dance – creator". The script only ever moves files in that folder to the Drive trash, never anywhere else. To create the folder and allow Drive access, run the `setup` function once from the Apps Script editor.

The admin password is checked by that script and is not stored in this repository. Keep your copy of the script, which contains the password, out of this repository. After changing the script, publish a new version (Deploy → Manage deployments → Edit → New version) — the address stays the same.

## Running it

There is nothing to install or build. Open `index.html` in a browser, or host the two files on any static web host (for example GitHub Pages). An internet connection is needed to reach the Google Apps Script backend.

## Common adjustments

These settings are near the top of the script section in `index.html`:

| Setting | Meaning |
| --- | --- |
| `API_URL` | Address of the Google Apps Script backend. |
| `DEFAULT_SHOW` | Default show date for the countdown. |
| `SN` | Names of the two studios. |
| `S0`, `S1` | Opening and closing times, in minutes after midnight (480 = 08:00, 1380 = 23:00). |
| `DURS` | Rehearsal lengths, in minutes, offered to regular users. |
| `STEPS` | Number of colours on the colour ring (best as a multiple of 6, between 12 and 36). |
| `SAT`, `LIT` | Saturation and lightness of the ring's colours, in percent. |
| `BLK`, `GRAY` | The two extra colours available to admin only. |
