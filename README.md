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

The faint lock icon in the top corner opens a password prompt. Admin gets a strip of tabs (schedule, fixed timetable, show order, dances, history) and a **⚙️ הגדרות** menu for the show date, Saturday and reset. An admin can:

- Maintain the **fixed weekly timetable** (מערכת שעות קבועה) of regular classes, which block those slots every week.
- **Change or delete a fixed class on one date only** (admin) — click the class in the regular schedule (לוז חזרות). Its usual edit window opens, marked for that date only:
  - **change** the name, studio, time, length or color and press save: on that date the class is replaced by a locked booking with your changes; every other week is unchanged. To change it again, click that booking.
  - **מחיקה רק מ-…** removes it from that date only, and the slot can be booked.
  - Changing or deleting from the fixed timetable (מערכת שעות קבועה) still applies to every week.
  - Dates changed or deleted this way are listed in the class's window in the fixed timetable, with **החזרה** to bring the normal class back (it removes the one-date version too, even after you edited it on the same date; it is refused if someone has meanwhile booked that slot).
- Create bookings with any start and end time, in black or gray as well as the colour ring, and bypass the one-per-week limit.
- **Lock** a booking (🔒) so others cannot change it.
- **Highlight** a booking (⭐) — it glows on the schedule, useful for run-throughs and other key rehearsals.
- View the **history** (היסטוריה) of the last 300 changes: who booked, edited or deleted what, and when.
- Change or remove the **show date** used by the countdown.
- **Add or remove Saturday** from the schedule. Hiding Saturday keeps its existing bookings and classes; they reappear when it is turned back on.
- **Reset** all rehearsals, optionally with the fixed timetable too. This cannot be undone.

## Show order

**For everyone**
- **📊 כמה חזרות היו לי?** — type a name (suggestions come from the bookings) to see how many rehearsals that person had so far and the total hours, plus upcoming ones separately; **הצגת הרשימה** opens the dates, times and studios. A search for part of a name also finds shared bookings ("רוני" finds "רוני ודנה"). One-date class changes are not counted. Only bookings still saved are counted, so **איפוס הכול** starts the count again. Admin finds it in the ⚙️ menu.
- **🎭 הוספת ריקוד** — anyone can propose a dance. The form asks, in this order, for the creator's full name, the dancers' full names, and the song: a **song file** (MP3 or similar, up to 15 MB, uploaded to Google Drive) *or* a YouTube/Spotify **link**. All three are required (marked "(חובה)"; one of file/link is enough), and a missing one is outlined in red. Visitors do not set the dance name, song name or length: the song name and length come from the file, and the dance is named after the song, or after the creator when only a link was sent. Admin can view and change all of these in the dances tab. The form closes as soon as it is sent and the song uploads in the background, with a progress card in the corner, so the site stays usable (closing the page mid-upload asks first; a failed upload offers **נסו שוב**). The song is in Drive right away, so admin can listen (▶) or open it in Drive (📁) before approving. A proposed dance waits for admin approval and is not visible to anyone else. A proposal with the same dance name *and* creator as an existing dance is offered to admin as a replacement (admin can also choose one by hand); on approval the old song goes to the Drive trash. The admin form shows every field and requires only the creator.
- **סדר המופע** — once admin releases an order, a tab appears showing the numbered dances, each as "dance name – creator", plus breaks (☕) and texts (📝, read before the dance). Dancers, songs and links are never shown. (An order published before creators were added shows names only until admin presses **עדכון הפרסום**.)

**For admin** (two extra tabs)
- **ריקודים** — all dances, with ▶ to listen, 🔗 to open the song's link and 📁 to open the song in Google Drive (a dance with both a file and a link shows ▶, 🔗 and 📁). Proposed dances wait here with ✔ approve, ✎ edit and ✕ reject.
- **רקדניות** — every dancer, with how many approved dances she is in and which, each with its number in the current show order (e.g. **#5 ריקוד פתיחה**). Search by name; sort by number of dances or א-ב. Dances still waiting for approval are shown dashed with "(ממתין)" and not counted. Clicking a dance opens its edit window. Spaces, capital letters and a final period don't make a different person, and a final period is removed from dancer names when a dance is saved.
  - **⚠️ אולי אותה רקדנית** — names that may be the same person are suggested in pairs: a different spelling (an added or missing ו/י, final letters, punctuation), reversed order ("כהן דנה"), a one-letter typo, or a first name only ("דנה" / "דנה כהן"). **איחוד** asks which spelling to keep (by default the one in more dances), says how many dances will change, then updates every dance with the other spelling, waiting ones included; a dance that had both lists her once. **לא אותה רקדנית** hides the pair for good (saved as a code, not the names). Every dancer also has **איחוד עם…** to merge with any other dancer by hand. Merges are written to the history.
  - A proposal with the same name as an existing dance is offered as a replacement (or pick the match by hand under **מחליף את**), with a summary of what changed. **✔ אישור והחלפה** replaces the old dance, which keeps its place in every order; a new song replaces the old one, which goes to the Drive trash.
  - Admin can also add, edit and delete dances; deleting one removes it from every order. In the edit form a song can be uploaded, or **picked from the Drive folder** — for files dropped into the folder by hand (any size; files over 15 MB just load more slowly in the player). Files in the folder that no dance uses are listed at the bottom of the tab.
- **סדר המופע** — pick the order to edit at the top; **⋯ ניהול סדרים** makes a new one, duplicates, renames or deletes it. Under it, the publish status with its buttons. Then one toolbar: **▶ ניגון הכול**, **🎲 ערבוב**, **☕ הפסקה**, and **⋯ עוד** (spacing setting, Drive folder sorting, folder link). Each row has ▶ for a song file and 🔗 for a link (both, side by side, when a dance has both), 📝, 🔒 and ✕:
  - **Drag** the ⠿ handle to reorder. Add a **break** (☕, with an optional length in minutes) and click **📝** on a dance that has a text read before it (the tick moves together with the dance).
  - **Clash highlight** — a dance turns red when the same dancer appears in another dance too close by. **מרווח בין הופעות** (under **⋯ עוד**) sets how many dances must separate them (default 1, so only back-to-back is a clash; 0 turns the check off); the menu stays open while you change it. A break between two dances counts as enough separation. Names are compared ignoring case and extra spaces.
  - **🔒 Lock** keeps a dance (or break) on its row — for example "first", "last" or "number 15". Dragging other dances never moves a locked one.
  - **🎲 ערבוב** fills every unlocked dance in a random order that respects the spacing rule. Locked items and breaks stay where they are. If no clash-free order exists, it picks the closest one and says how many dances still clash.
  - **פרסום לכולם** copies the current order for everyone to see, and sorts the Drive folder by it (below). Later edits to the draft stay private until **עדכון הפרסום** is pressed. **ביטול הפרסום** takes it down for everyone, and is always available while something is published.
  - **🔢 סידור תיקיית הדרייב לפי הסדר הזה** renames the songs in the Drive folder to `01 - dance - creator.mp3`, `02 - …` by the order's numbering, so the folder (or a download of it) plays in show order anywhere. The same files are renamed each time, nothing is copied. Songs of dances not in the order lose their number and sort last.
  - **▶ ניגון הכול** — the run-through player plays the songs in order in a bar at the bottom of the screen. After every song (and at each break) it **pauses** with the next dance ready, and shows a reminder when a text comes first; press **▶ המשך** to play it. ▶ on a dance starts from there. A dance with only a link (no song file) opens its link in a new tab when the player reaches it: after a song the player pauses on it, and **▶ המשך** opens the link (browsers allow new tabs only on a press); press **▶ המשך** again for the next dance. A dance with a file plays the file. Dances with neither are skipped, with a message naming them. The next song is loaded in advance.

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
- `writeBatch` — several `write`s made at the same moment (for example a booking and its history line), sent in one trip. Each is checked as if sent alone, and each gets its own answer. If the script does not have `writeBatch` yet, the page sends them one by one.
- `upChunk` and `putDance` — upload a song in 768 KB pieces (the page sends three at a time), then save a dance. Visitors may only add a *new* dance, and it is always pending.
- `approve` — admin approves a proposal, as a new dance or replacing an existing one.
- `getAudio` — admin only: a song, in pieces, for the run-through player.
- `listMusic` and `sortMusic` — admin only: list the audio files in the music folder, and number the songs by an order.
- `check` — verify the admin password.

Songs are stored in a Google Drive folder called **מוזיקה - סדר המופע**, in the Drive of the account that owns the script, named "dance – creator" (with a show-order number in front once sorted). The script only ever moves files in that folder to the Drive trash, never anywhere else. To create the folder and allow Drive access, run the `setup` function once from the Apps Script editor.

In the Sheet, rows are kept grouped by kind — classes, bookings, dances, orders, settings — each group in the order it was added. History lines are kept in a separate tab of the same spreadsheet, **history**, so that everyday saving doesn't have to read them. The first time the updated script runs, it moves the history rows from the main tab into that tab by itself (once; nothing is deleted). To group rows saved before this, run the `tidy` function once from the Apps Script editor; it only moves rows and is safe to run again.

The admin password is checked by that script and is not stored in this repository. Keep your copy of the script, which contains the password, out of this repository. After changing the script, publish a new version (Deploy → Manage deployments → Edit → New version) — the address stays the same. When a change to `index.html` needs a new script function, deploy the script first.

**Speed.** Reading data (the automatic refresh) doesn't wait for saves in progress; only saves wait for one another. Saving a dance without a new song file closes the window at once and saves in the background — the list updates immediately, and if the save fails a small card in the corner says so, with **נסו שוב** (try again). The same applies to a proposal sent with a link only. A song file still shows the upload card with its progress.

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
