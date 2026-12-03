# Storage, Backup and Recovery

CineQueue keeps your list **only in your browser**, using `localStorage`. There is no server copy. This page explains what that means for you and how to keep your list safe.

## The short version

1. Your list lives in one browser on one device.
2. **Export a backup now and then.** The app reminds you after 30 days.
3. Keep the backup file somewhere safe, ideally in two places.
4. To move to a new device or browser: export on the old one, import on the new one.

## What is stored

| Key | Contents | Created when |
|---|---|---|
| `cinequeue_items_v1` | Your watchlist (a JSON list of titles) | You add the first title |
| `cinequeue_last_export_at` | Time of your last export | You export |
| `cinequeue_backup_banner_dismissed_at` | When you dismissed the backup reminder | You dismiss it |
| `cinequeue_nav_visibility` | Which sidebar sections are open | You open or close a section |
| `cinequeue_items_prev_v1` | Safety copy of your list before the last import | You import a backup |
| `cinequeue_prev_reminded_at` | Marks that the safety-copy reminder was shown | 24 hours after an import |
| `cinequeue_items_v1_damaged_<time>` | Copy of unreadable saved data (up to 3) | Saved data could not be read |

You can see these in your browser's developer tools under **Application > Local Storage**. The **Data** page also shows their size.

## Each title

```json
{
  "id": "dd809b7b-f8d3-421c-bdd2-80d2087ec583",
  "title": "Love Lottery",
  "content_type": "movies",
  "industry": "bollywood",
  "genres": ["drama", "romance", "thriller"],
  "release_date": "2025-09-25",
  "watched": false,
  "rating": 9.1,
  "poster_url": null,
  "created_at": "2026-10-15T17:30:49.798Z",
  "updated_at": "2026-10-15T17:30:49.798Z"
}
```

| Field | Rules |
|---|---|
| `id` | Unique text, up to 64 characters (generated with `crypto.randomUUID()`) |
| `title` | 1 to 200 characters |
| `content_type` | `movies`, `webseries` or `shortfilm` |
| `industry` | An industry id such as `hollywood`, or `null` |
| `genres` | A list of genre ids. Unknown ids are dropped on import |
| `release_date` | `YYYY-MM-DD` or `null` |
| `watched` | `true` or `false` |
| `rating` | A number from 0 to 10. 0 means not rated |
| `poster_url` | Reserved for later, always `null` today. The field must exist in backup files |
| `created_at`, `updated_at` | Date and time as text |

## Export

**Data > Export Data** downloads `cinequeue-backup-YYYY-MM-DD.json`:

```json
{
  "version": 1,
  "exportedAt": "2026-12-03T09:00:00.000Z",
  "items": [ ... ]
}
```

It is plain, readable text. Keep it private if your list is private. The **PDF** is only a printable list. It cannot be imported again, so it is not a backup.

## Import

**Data > Import Data** reads a backup file and **replaces** your current list.

What happens, step by step:

1. The file is checked. It is rejected if it is bigger than **5 MB**, has more than **20,000** titles, is not a CineQueue backup (`version` must be 1), or contains a bad value (empty or over-long title, rating outside 0 to 10, date not in `YYYY-MM-DD` form, wrong content type).
2. Unknown genres are dropped. Unknown fields are ignored.
3. You confirm the replacement.
4. Your **current list is saved as a safety copy** first. If the safety copy cannot be saved, the import is cancelled.
5. The new list is written.

Changed your mind? Use **Undo last import** on the Data page. A reminder to delete the safety copy appears after 24 hours. You can also delete it from the storage meter.

## If your saved data is damaged

Rare, but possible (for example after a browser crash).

1. CineQueue copies the unreadable text to a separate key before doing anything else.
2. A red banner says "Your saved list could not be read. A copy was kept."
3. Click **Download damaged copy** to save the raw text as a file. The copy is then deleted from the browser. If you dismiss the banner without downloading, the app asks you to confirm the delete.
4. The file may still be fixable by hand (it is JSON), or you can import your latest backup.

At most 3 different damaged copies are kept, and identical copies are not stored twice.

## Browser storage limits

- Browsers allow about **5 MB** of `localStorage` per site. The Data page shows what you use.
- A title takes roughly 300 bytes, so thousands of titles fit. 645 titles use about 430 KB.
- If storage is full, saving fails with a clear red message: "Browser storage is full. Export a backup, then delete some items." You can still export a backup first.

## When browsers delete site data

| Situation | What happens |
|---|---|
| You clear cookies and site data | The list is deleted |
| Private or incognito window | The list is wiped when the window closes |
| **Safari** (Mac, iPhone, iPad) | Site data can be deleted after **7 days of using Safari without opening the site** (a home-screen web app is exempt) |
| Low disk space | Browsers may remove data of sites they consider unimportant. CineQueue asks the browser to keep its data, but this is a request, not a guarantee |
| Different browser or device | A separate, empty list |

That is why regular backups matter.

## Backup habits that work

- Export after each big session, or at least once a month.
- Keep the file in two places, such as your computer and a cloud drive or USB stick.
- Put the date in the file name (the app already does).
- Do not commit backup files to Git. The included `.gitignore` blocks `cinequeue-backup*.json`.
- Test the restore once: import the file in a private window and check the count.

## Changing the data format in the future

The storage key ends in `_v1` and backup files carry `"version": 1`. If the shape ever changes, a new version will be used and older versions will be converted on load.
