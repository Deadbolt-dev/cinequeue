# Frequently Asked Questions

## The basics

### What is CineQueue?
A personal watchlist for movies, web series and short films. You add titles, rate them, mark them as watched and track your progress.

### Is it free? Do I need an account?
It is free and there is no account or login.

### Does it stream or download movies?
No. CineQueue only keeps a list of titles. It does not host, stream or link to any films.

### Where do the titles and details come from?
You type them in. CineQueue does not look anything up online, which is also why it needs no outside services.

### Which browsers and devices work?
Current versions of Chrome, Edge, Firefox and Safari, on phones, tablets and computers.

### Does it work offline?
You need to be online to open the site. After it has loaded, the list itself is on your device. A full offline mode ("install to home screen") is on the [roadmap](../README.md#roadmap).

## Your data

### Where is my data stored? Is it private?
In your own browser (`localStorage`). It is never sent to any server, and the site has no analytics or trackers. Details: [STORAGE.md](STORAGE.md).

### Can I use my list on my phone and my laptop?
Not automatically, because there is no server. Export a backup on one device and import it on the other. Automatic sync may come later, but only in a way that keeps your data private.

### My list is empty. What happened?
Most likely the browser data was cleared, you are in a private window, or you opened a different browser or device. On Safari, site data can be deleted after 7 days without a visit. Try importing your latest backup. If you imported something by mistake, use **Undo last import** on the Data page.

### Can I get my list back if saved data is damaged?
If you see a red banner "Your saved list could not be read", click **Download damaged copy**. The file may be repairable. You can also import an older backup.

### How do I back up my list?
Open **Settings > Data** in the sidebar, then **Export Data**. Keep the file somewhere safe. The app reminds you after 30 days.

### What does Import do to my current list?
It replaces it, after saving a safety copy so you can undo. See [STORAGE.md](STORAGE.md#import).

### How do I delete everything?
Delete titles one by one with the bin icon on each card, or clear this site's data in your browser settings. Exporting first is a good idea.

### Why is the "Browser storage" meter showing more than my list?
It also counts small settings and temporary safety copies. They are listed separately on the Data page.

## Using the app

### Why does search not find a word from the middle of a title?
Search matches the **start of words** on purpose. `aveng` finds *Avengers*, but `dia` does not find *Guardians*, so you do not get unrelated results.

### Why does a small typo find nothing?
Typo matching works only for words of 6 or more letters. Short words must be spelled correctly.

### Why can I choose only 3 genres in the filter?
The genre filter shows titles that have **all** the chosen genres. More than 3 almost always gives an empty list, so the menu stops at 3.

### What does a rating of 0 mean?
Not rated yet. When you tick a 0-rated title as watched, a small reminder invites you to add a rating.

### Why does the same title appear twice?
CineQueue warns you when the name, content type and year all match, but lets you add it anyway. Remakes with the same name and a different year are normal. Delete the extra card if it was a mistake.

### Why are some titles blank or odd in the PDF?
The PDF uses a built-in font that supports Latin letters only. Titles in other scripts (for example Hindi or Japanese letters) cannot be printed. The app shows a note when this happens. The JSON backup keeps them correctly.

### What are IND and INT?
Industry labels for Indian and international titles that do not fit another industry in the list.

## Project

### Is CineQueue open source?
Yes. The code is released under the MIT License. See [LICENSE](../LICENSE).

### Can I use the code or make my own version?
Yes. The code is MIT licensed, so you can use, change and share it, even commercially, as long as you keep the copyright notice. The CineQueue name, logo and artwork are not covered. Please give your version its own name.

### How do I report a bug or suggest something?
Use the [bug report](https://github.com/Deadbolt-dev/cinequeue/issues/new?template=bug_report.md) or [feature request](https://github.com/Deadbolt-dev/cinequeue/issues/new?template=feature_request.md) forms. For security problems, follow [SECURITY.md](../SECURITY.md).

### How can I contribute?
Read [CONTRIBUTING.md](../CONTRIBUTING.md). Small fixes, docs and testing are all welcome.

### Will you add accounts or cloud sync?
Not in the near future. CineQueue values being private, free and simple. If sync is added, it will be optional.

### Who made CineQueue?
Rupam Sen (DeadBolt), a frontend developer from India. See [AUTHORS.md](../AUTHORS.md).
