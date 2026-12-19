# WatchWise

A film list that learns what my husband and I like. It holds 359 of the most acclaimed films ever made, puts the easiest to watch first, and keeps reordering the rest as we score what we watch.

![WatchWise: the "Watch next" pick and the list, easiest films first](docs/screenshots/home.png)

**Built with:** HTML, CSS and JavaScript in one file · built with [Claude Code](https://claude.com/claude-code) · runs as a Claude artifact, which stores our scores

## Why I built this

We used to spend hours scrolling Netflix, Disney+ and the rest, looking for something to watch. Most nights we gave up and picked something just to stop scrolling, and it usually turned out mediocre.

So I stopped scrolling and made our own list. It holds only films that critics agree are great, so there's no bad option on it. Its order matches what we're in the mood for: an easy night in sits near the top, and a three-hour black-and-white classic waits until we're ready for it.

## What it does

- **Only great films.** 359 films from two "best of all time" lists, the [Rotten Tomatoes 300](https://editorial.rottentomatoes.com/guide/best-movies-of-all-time/) and the [Sight and Sound 2022 critics' poll](https://www.bfi.org.uk/sight-and-sound/greatest-films-all-time). Together they mix crowd favourites with world cinema, every decade from the 1920s to today, and many languages.
- **Easiest first.** Every film has an ease score from 10 ("easy night in") to 1 ("very demanding"), based on pace, length, language, era and how heavy it is. So light crowd-pleasers like *Toy Story* come first, and slower, older or heavier films come later.
- **A reason to watch.** Every film card says what the film is about and why it's a must-see.
- **Two scores, one list.** After a film, we tap "We watched it" and each give it a score from 1 to 10.
- **The list learns.** Films similar to the ones we loved tend to move up, and films similar to the ones we didn't tend to move down. Each moved film shows ▲ or ▼ with how many places it moved from its spot in the ease order, and the Watched tab shows what the list has learned about our taste.
- **Any order.** We don't have to follow the list. Whichever film we score, the rest still adjusts.
- **New acclaimed films every month.** On the 1st of each month, a scheduled Claude task looks for films from the last three months that critics rate very highly (90% or more on Rotten Tomatoes, or 80 or more on Metacritic), checks each score on a second site, and adds up to six of them with their ease score, notes and poster. They show in a "New & acclaimed" row for about two and a half months, and stay in the list after that.
- **Posters.** Every film card shows its poster, and a coloured title tile when there isn't one.

## The hard parts

### Making the list learn from our scores

The list had to keep adjusting as we score films, but sensibly: one disappointing film shouldn't bury a whole genre.

How it works now:
1. Each film is described by a few simple features: its genres, director, language (English, subtitled, or silent / no dialogue), era, how demanding it is, black and white, and whether it runs 2.5 hours or more.
2. After every score, the app compares it with our average score. If we liked a film more than usual, all of its features get a small boost; if we liked it less, they get a small penalty.
3. Each film still to watch adds up the boosts and penalties of its own features, and that total moves it up or down from its "ease" position.

Three safeguards keep it sensible:
- **One score can't take over.** A feature only counts for a lot once several of our scored films share it, so one film can't swing it.
- **Taste nudges, it doesn't take over.** The total boost or penalty a film can get is capped, so taste reorders the list without completely replacing the ease order.
- **Learning starts slowly.** It needs at least two scored films to compare, and takes full effect from the fourth.

### Feeling like an app on the phone, and a website on the computer

We use it in two places: on the sofa from our phones, and on the computer. So the same page had to feel at home on both.

- **The layout:** the film cards have three layouts and switch between them as the screen gets narrower, from a wide row on the computer to a stacked card on the phone. The "Watch next" film always stays at the top.
- **Shared scores:** as a Claude artifact, it saves our scores in the artifact's online storage, so they're the same on both phones and the computer.
- **A home-screen icon:** on the iPhone it gets its own icon next to the other apps, so it opens in one tap like a real app (see the steps below).

## What I improved

**The design.** The first version was bright and busy. I redesigned it a few times, and it now feels like a night at the cinema: a soft charcoal background, popcorn-yellow accents, film posters on every card, and a 3D popcorn bucket that bobs, turns and pops a few kernels (you can also spin it or tap it). Each heading uses a single colour. The movement stops completely on devices set to reduce motion.

## What's next

- **A monthly check that doesn't need my laptop.** For now the monthly task runs on my Mac, and a backup check in the cloud emails me if it missed a month, with a link to run it again. Next I want the whole task to run in the cloud.

## Use it yourself

The whole app is `index.html`. Open it in a browser and it works straight away: you'll see the list, ordered and ready to score. Opened as a plain file, it saves scores in that browser only. Syncing between devices needs it to run as a Claude artifact, which stores the scores online.

<details>
<summary><b>Add it to the iPhone home screen</b></summary>

1. In the **Shortcuts** app, tap **+**, add the **Open URLs** action, and paste the app's link.
2. Name the shortcut **WatchWise**.
3. Tap **Share**, then **Add to Home Screen**.
4. Tap the small icon, choose **Choose Photo**, and pick a picture of the last film you watched.

When you watch a new film, change the icon to that film's picture by removing the icon and adding it again.

</details>

## Files

- `index.html`: the whole app in one file (the films, the notes, the ordering and the design).
- `notes.txt`: the "what it's about" and "why it's a must-see" text for each film, one line per film.
- `docs/screenshots/`: images for this README.

The film posters aren't in this repository, because they belong to the films' studios. Without them, each card shows a coloured title tile.
