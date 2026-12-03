# Features

Everything CineQueue can do today, in plain words. For how it works inside, see [ARCHITECTURE.md](ARCHITECTURE.md).

## Your watchlist

Each card is one movie, web series or short film.

| Field | Details |
|---|---|
| Title | 1 to 200 characters |
| Content type | Movies, Web Series or Short Films |
| Industry | Hollywood, Bollywood, Bengali Cinema, Tollywood, Kollywood, Mollywood, Sandalwood, K-Movies, Japanese Films, Chinese Films, IND, INT |
| Genres | Action, Adventure, Animation, Comedy, Crime, Drama, Family, Fantasy, Historical, Horror, Marvel, Mystery, Psychological, Romance, Sci-Fi, Superhero, Thriller, War |
| Release date | Typed as `DD-MM-YYYY`. Day is limited to 31 and month to 12 while you type |
| Rating | 0 to 10 with one decimal. 0 means "not rated yet" |
| Watched | A switch in the form, or the tick button on the card |

Other card actions:

- **Tick as watched / unwatched** straight from the card.
- **Edit** opens the same form with the current values.
- **Delete** asks for a second click ("Yes / No") before removing anything.
- The star rating changes colour with the score: red for 1 to 2, orange for 3 to 4, light gray for 5 to 7, gold for 8 to 10.

### Add and edit form

- Opens as a window with keyboard focus kept inside it. `Esc` closes it.
- **Date check.** A date that is incomplete or not real (for example `31-02-2024`) shows the message "Enter a real date as DD-MM-YYYY, or clear the field" and moves focus to the field.
- **Duplicate warning.** Adding a title with the same name, content type and year shows "Already in your list". You can still choose "Add anyway". Titles with the same name but a different year (like *Forensic* 2020 and 2022) are not treated as duplicates. If a date is missing, you get a softer warning.
- **Genre hint** when no genre is picked: a gray reminder that the card will not appear in genre filters.

## Search

Type in the search box and press **Enter** (or click the magnifier). A short loading animation shows, then the results appear.

- Ignores capital letters, spaces, hyphens and punctuation: `x men`, `X-MEN` and `xmen` all find *X-Men*.
- Matches the **start of words**: `aveng` finds *Avengers*, `thor` finds every Thor title. It does not match letters in the middle of a word, so `dia` does not find *Guardians*.
- Several words work in any order.
- **Typo help** for longer words: `Avngers` still finds *Avengers*.
- Best matches come first: exact title, then titles starting with your words, then other word-start matches, then typo matches.
- The **X button** clears the search and shows the full list again.

## Filters and sorting

Open the **Filter** button next to the search box.

| Option | What it does |
|---|---|
| Release Year | Newest first or oldest first. Titles without a date go last |
| Content Type | Show only Movies, only Web Series or only Short Films (pick one) |
| Genre | Pick up to 3 genres. A card must have **all** of them |
| Rating | High to low or low to high |
| Reset | Clears every filter and goes back to "Recently Added" order |

The icon turns gold while a filter is active. Without a filter, newest-added cards come first.

The **All / To Watch / Watched** tabs below the search box work together with everything above.

## Sidebar

- **All, To Watch, Watched** shortcuts.
- **Content Types** and **Industry** sections you can open or close. Your choice is remembered.
- **Settings > Data** opens the backup page.
- On phones the sidebar slides in from the menu button.

## Progress header

Shows **Total**, **Watched** and **Pending** counts with a progress bar and percentage for the current view.

## Every view has its own address

| Address | Shows |
|---|---|
| `/` | All titles |
| `/to-watch` | Titles not watched yet |
| `/watched` | Watched titles |
| `/movies`, `/web-series`, `/short-films` | One content type |
| `/industry/<name>` | One industry, for example `/industry/bollywood` |
| `/settings/data` | Data and backup page |

Refresh, back, forward and bookmarks work. An unknown address goes to the home page. The browser tab title changes with the view.

## Notifications

Small cards that slide in from the left, one at a time.

- **Result count.** After you change a genre, content type or sidebar section, a message such as "12 cards found, Bollywood + Adventure" appears for 5 seconds.
- **Zero-rating reminder.** When you tick a title with rating 0 as watched, a gentle reminder to add your rating appears. Rapid clicking does not spam you: after three quick ticks the reminders pause for 5 seconds. Click the message to open the edit form.
- **Red error messages** appear in the same place when a save fails or saved data cannot be read.

## Long lists

The page draws 50 cards first and adds 10 more as you scroll, so large lists open fast.

## Data and backup page (`/settings/data`)

- **Export** your list as `cinequeue-backup-YYYY-MM-DD.json`. Shows when you last backed up.
- **Import** a backup. The app first saves your current list as a safety copy, so **Undo last import** can bring it back. A reminder to delete the safety copy appears 24 hours later.
- **Browser storage meter** shows how much of the browser's roughly 5 MB is used, split into watchlist, safety copy, damaged copies and settings. Safety copies can be deleted here.
- **PDF export** of the whole list: numbered rows, "Title (Year)" and a checkbox column that shows watched status. A note appears if some titles use letters the PDF cannot print.

Details in [STORAGE.md](STORAGE.md).

## Safety net

- **Backup reminder.** If the list has more than 20 titles and your last export was over 30 days ago (or never), an amber banner asks you to export. You can dismiss it for 7 days.
- **Damaged data recovery.** If saved data cannot be read, a copy is kept aside, a red banner offers "Download damaged copy", and nothing is overwritten.
- **Error screen.** If the app ever crashes, you get a "Something went wrong" page with a Reload button and a way to download the raw list.
- **Two tabs stay in sync.** Changes in one tab appear in the other.
- The app asks the browser to keep its data and not clear it when disk space is low.

## Look and feel

- Dark theme with a gold accent, designed for phone, tablet and desktop.
- Keyboard friendly menus and forms, visible focus, and labels for screen readers.
- Bundled fonts (Inter and Bricolage Grotesque), so the text looks the same everywhere.
