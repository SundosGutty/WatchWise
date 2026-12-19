# WatchWise

A film list that learns what my husband and I like. It holds 359 of the most acclaimed films ever made, puts the easiest to watch first, keeps reordering the rest as we score what we watch, and adds the best new releases every month.

![WatchWise: the "Watch next" pick and the list, easiest films first](docs/screenshots/home.png)

**Built with:** HTML, CSS and JavaScript in one file · three.js for the 3D popcorn · built with [Claude Code](https://claude.com/claude-code) · runs as a Claude artifact, which stores our scores

## Why I built this

We used to spend hours scrolling Netflix, Disney+ and the rest, looking for something to watch. Most nights we gave up and picked something just to stop scrolling, and it usually turned out mediocre.

So I stopped scrolling and made our own list. It holds only films that critics agree are great, so there's no bad option on it. Its order matches what we're in the mood for: an easy night in sits near the top, and a three-hour black-and-white classic waits until we're ready for it.

## What it does

- **Only great films.** 359 films from two "best of all time" lists, the [Rotten Tomatoes 300](https://editorial.rottentomatoes.com/guide/best-movies-of-all-time/) and the [Sight and Sound 2022 critics' poll](https://www.bfi.org.uk/sight-and-sound/greatest-films-all-time). Together they mix crowd favourites with world cinema, every decade from the 1920s to today, and many languages.
- **Easiest first.** Every film has an ease score from 10 ("easy night in") to 1 ("very demanding"), based on pace, length, language, era and how heavy it is. Light crowd-pleasers like *Toy Story* come first; slower, older or heavier films come later.
- **A reason to watch.** Every film card shows its poster, what the film is about and why it's a must-see.
- **Two scores, one list.** After a film, we tap "We watched it" and each give it a score from 1 to 10.
- **The list learns.** Films similar to the ones we loved move up, and films similar to the ones we didn't move down. Each moved film shows ▲ or ▼ with how many places it moved, and the Watched tab shows what the list has learned about our taste.
- **New releases, picked for us.** Once a month, new films that critics love arrive in a "New & acclaimed" row. When the next month's films arrive, the previous ones move into the main list and take their place by how easy they are and what our scores say we like, just like every other film.

## The hard parts

### Making the list learn from our scores

The list had to keep adjusting as we score films, but sensibly: one disappointing film shouldn't bury a whole genre.

How it works:
1. Each film is described by a few simple features: its genres, director, language (English, subtitled, or silent / no dialogue), era, how demanding it is, black and white, and whether it runs 2.5 hours or more.
2. After every score, the app compares it with our average. If we liked a film more than usual, all of its features get a small boost; if we liked it less, a small penalty.
3. Each film still to watch adds up the boosts and penalties of its own features, and that total moves it up or down from its place in the ease order.

Three safeguards keep it sensible:
- **One score can't take over.** A feature only counts for a lot once several of our scored films share it.
- **Taste nudges, it doesn't replace.** The boost or penalty a film can get is capped, so taste reorders the list without throwing away the ease order.
- **Learning starts slowly.** It needs two scored films to compare, and takes full effect from the fourth.

### Adding posters to an app that can't load outside images

I wanted a poster on every card, and my first idea was to pull them from an image service on the fly so the app stayed light. That turned out to be impossible: for safety, Claude artifacts block pages from loading anything from other websites, so remote images simply don't show.

What worked: I collected the posters once, shrank each one to a small file, and shipped them as part of the app itself. They only load when a card scrolls into view, so the page still opens fast. Matching 359 titles to the right poster took a few rounds, because a plain search kept picking the wrong film. The final version looks each film up by its exact title and year, and I matched the last couple of dozen by hand. Two films have no poster, so they get a coloured title tile instead.

### Keeping the list fresh without me lifting a finger

The app can't search the web by itself, for the same safety reason. So new films come from a scheduled Claude task: on the 1st of every month it finds films from the last three months with strong reviews (90% or more on Rotten Tomatoes, or 80 or more on Metacritic, confirmed on a second site), skips anything already on our list, writes a short summary and an ease score for each, and adds their posters. The app picks them up from its online storage and shows them in "New & acclaimed".

Getting it to run on its own took two tries:
1. **First, on my laptop.** It worked, but a closed laptop meant a missed month. I added a backup check in the cloud that emailed me a "run it again" link when that happened.
2. **Then, fully in the cloud.** I found the cloud could write to the app's storage too. The only thing missing was the posters: the cloud is only allowed to reach websites I approve, so I added the two Wikipedia addresses the posters come from, plus Rotten Tomatoes. The posters now upload as images the app stores on its own, so the task never touches the app's code.

Now my laptop isn't involved at all, and the backup email only arrives if a run actually fails. Wikipedia sometimes turns away busy cloud machines, so the task waits and tries again, and a film without a poster just gets a coloured title tile.

### Feeling like an app on the phone, and a website on the computer

We use it on the sofa from our phones and on the computer, so the same page had to feel at home on both.

- **The layout:** film cards switch between three layouts as the screen narrows, from a wide row on the computer to a stacked card on the phone. The "Watch next" film always stays at the top.
- **Shared scores:** our scores live in the artifact's online storage, so they're the same on both phones and the computer.
- **A home-screen icon:** on the iPhone it has its own icon next to the other apps, so it opens in one tap like a real app (see the steps below).

## What I improved

**The design.** The first version was bright and busy. I redesigned it a few times until it felt right, and now it feels like a cosy movie night: dark and calm, so the posters stand out, with a playful 3D popcorn bucket you can spin or tap. The motion is gentle, and it stops completely on devices set to reduce motion.

## Use it yourself

The whole app is `index.html`. Open it in a browser and it works straight away: you'll see the list, ordered and ready to score. Opened as a plain file, it saves scores in that browser only. Syncing between devices, and the monthly new films, need it to run as a Claude artifact.

> [!NOTE]
> The film posters aren't in this repository, because they belong to the films' studios. Without them, each card shows a coloured title tile.

<details>
<summary><b>Add it to the iPhone home screen</b></summary>

1. In the **Shortcuts** app, tap **+**, add the **Open URLs** action, and paste the app's link.
2. Name the shortcut **WatchWise**.
3. Tap **Share**, then **Add to Home Screen**.
4. Tap the small icon, choose **Choose Photo**, and pick a picture of the last film you watched.

When you watch a new film, change the icon to that film's picture by removing the icon and adding it again.

</details>

## Files

- `index.html`: the whole app in one file (the films, the ordering, the design and the 3D popcorn).
- `notes.txt`: the "what it's about" and "why it's a must-see" text for each film, one line per film.
- `docs/screenshots/`: images for this README.
