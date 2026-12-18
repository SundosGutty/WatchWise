# moovies — Films to see

A shared film watchlist for Sundos and Amir. It holds about 360 acclaimed films from two "greatest of all time" lists, the [Rotten Tomatoes 300](https://editorial.rottentomatoes.com/guide/best-movies-of-all-time/) and the [Sight and Sound 2022 poll](https://www.bfi.org.uk/sight-and-sound/greatest-films-all-time). The films are ordered from the easiest to watch to the most demanding.

## How it works

- **Easiest first:** each film has an ease score from 10 ("easy night in") to 1 ("very demanding"), based on pace, length, language, era and how heavy it is.
- **Film notes:** every film card says what the film is about and why it's a must-see.
- **Two scores:** after watching a film, we mark it watched and each give it a score from 1 to 10.
- **The list learns:** it compares each score with our average and moves similar films (genre, director, language, era, length) up or down. Moved films show ▲ or ▼, and the Watched tab shows what it has learned about our taste.
- **Synced:** scores are saved online, so they match on both our phones and the computer.

## On the phone, like an app

The site works on a computer and on the phone. On the iPhone it has its own **"moovies" icon** on the home screen, next to the other apps, so we can open it in one tap.

To make the icon:

1. In the **Shortcuts** app, tap **+**, add the **Open URLs** action, and paste the app's link.
2. Name the shortcut **moovies**.
3. Tap **Share**, then **Add to Home Screen**.
4. Tap the small icon, choose **Choose Photo**, and pick a picture of the last film we watched.

When we watch a new film, we change the icon to that film's picture by removing the icon and adding it again.

## Look

The design is subtle and Moroccan-inspired: ivory and sand, muted sage, clay and pale gold, a faint zellige star pattern, a slowly turning geometric rosette and Amiri headings. All motion stops when the device asks for reduced motion.

## Files

- `index.html`: the whole app in one file (films, notes, ordering and the design). It runs as a Claude artifact, which stores the scores.
- `notes.txt`: the "what it's about" and "why it's a must-see" text for each film.
