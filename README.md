# Mito Light: red light therapy routine tracker

**A red light routine that does not oversell itself.** A browser extension that runs a weekly red light therapy routine: today's spots on a body map, a timer for each, a check-off when it is done, and an honest label for how strong the evidence is.

<p><img src="preview/body_map.png" width="420" alt="Mito Light: the week at the top and today's spots on a front and back body map, two of them already done"></p>

## Why I built it

A routine with different body spots, minutes and distances on different days is easy to lose track of. And every guide I found stated the benefits with far more confidence than the studies behind them.

In my day job I work with AI agents, where a wrong answer costs more than an honest "I don't know". I wanted the same standard for my own routine: never claim more than can be backed up.

## What it does

- A weekly rotation: each day has its own spots and minutes, with a ceiling on total time.
- A body map showing today's spots, and a timer for each that keeps running when the window is closed.
- A daily reminder, and a year calendar with streaks.

## What makes it different

- **Evidence labels.** Every spot is marked moderate, weak or no evidence, with what the closest human studies actually used. Where nothing is established, it says so.
- **A position check that stays on your computer.** For face passes the webcam estimates how far your face is from the lamp and whether it is centred, and says which way to move. The face detection model runs in the browser. No video leaves the machine.

<p><img src="preview/evidence.png" width="420" alt="One spot in detail: what to expect with a Moderate evidence label, where the timer length comes from, the timer and the webcam position check"></p>

## How it works

The weekly plan picks today's spots, a background worker runs the timers and reminders, an on-device face detection model handles the position check, and check-offs are stored in the browser's local storage.

## Install

1. Download this repository (Code > Download ZIP) and unzip it.
2. Open `chrome://extensions` in Chrome, switch on **Developer mode**.
3. Click **Load unpacked** and choose the folder.

## Note

This is a personal routine tracker, not medical advice.

## How it was made

I am not a programmer. I designed the routine, set the rule that nothing is worded more strongly than the evidence, and tested it daily. An AI coding assistant (Claude Code) wrote the code.

## About the author

Built by **Ali Razavi**, an AI implementation and customer success specialist working with voice AI and AI agents. More of my apps are on [my GitHub profile](https://github.com/kalrazavi), and you can find me on [LinkedIn](https://www.linkedin.com/in/ali-razavi-k/).

## Changelog
Every version of Mito Light and every bug I found and had fixed. Nothing here worked perfectly out of the box: I used it daily, found what was wrong, worked out what it should do instead, and had it fixed. Each fix lists what I noticed, why it happened, and what changed.

Dates are when the change went live. Commit IDs link each entry to the code.

---

### v1.1.1 · 22 Nov 2026 · Clean icon
`f4a4c16`, `b185706`

#### Fixed
- **The extension icon showed a red "6" like unread notifications.**
  Noticed: a number on the icon although this extension should never nag me.
  Cause: the icon was built to show how many of today's spots were still open, which looked like six notifications.
  Fix: the count is gone. The icon only shows a mark while a timer is actually running.

#### Added
- Ownership notice in the code and at the bottom of the popup.

### v1.0 to v1.1 · 21 Nov 2026
Commits: `404ae1b`, `433ee0e`

The first public version already carried my corrections from building it:
- **Some spots were set to near-infrared only.** I want red light on the skin as well, so no spot is ever NIR alone: every spot is red, or red plus NIR.
- **Distances and durations were guesses.** I had the numbers checked against the bulb maker's specs and a deep research pass on the studies, and every spot now carries an evidence label (moderate, weak or none) instead of overselling.
- **No way to check my position before starting a timer.** Added a webcam position check for face passes: it estimates how far my face is from the lamp and whether it is centred, and says "move closer", "move left" and so on. The face detection runs in the browser and installs nothing else on the computer.
- Weekly red light routine: today's spots on a body map, a timer for each that keeps running when the popup is closed, a daily reminder and a year calendar with streaks.
