# Shelf Recall

A Leitner-box flashcard app for non-fiction readers. After you finish a chapter, you can paste your notes or just name the chapter, and Claude drafts flashcards for you to review before they go in your box.

Built as a single web page and published as a Claude artifact.

![The Review screen, with six Leitner boxes showing how many cards are in each](docs/review-light.jpg)

<p align="center">
  <img src="docs/library-light.jpg" width="62%" alt="The Library, listing each book with its cover and progress through the boxes">
  &nbsp;
  <img src="docs/phone-dark.jpg" width="24%" alt="The Review screen on a phone in dark mode">
</p>

<sub>Screenshots use sample cards.</sub>

## What it does

- **Review with a Leitner box.** Cards sit in six boxes reviewed every 1, 2, 4, 8, 16 and 30 days. A card you get right moves up a box and comes back less often. A card you miss goes back to Box 1, or, if you choose the gentler setting, drops back one box.
- **Make cards from your notes.** Paste highlights or a summary, and Claude writes question-and-answer cards using only what's in your notes.
- **Make cards from a chapter name.** Type a chapter, such as "Chapter 3, Collision at Cajamarca", and Claude writes cards from what it already knows about the book. It's told to say so when it doesn't know a book well rather than guess.
- **Review every draft first.** Edit or untick any card before it's added. AI output never goes into the deck unchecked.
- **Words, on the flip side.** Met a word you don't know? Flip the page over with the Words button, type it and press Enter. Claude writes the card in the background (part of speech, a short definition and an example sentence), and your words get their own Leitner box, bound in oxblood instead of green.
- **Library.** Search, edit, reset or delete cards. Each book gets an automatic cloth-style cover, or you can upload a photo of the real one.
- **Saved to your account.** Cards sync privately to each person's Claude account, with the browser as a fallback.

## How it works

Everything is in one file, `index.html`:

| Part | Job |
|---|---|
| HTML | Structure: the screens, buttons and forms |
| CSS | Look: the library colors, type, spacing and the phone layout |
| JavaScript | Behavior: the review rules, saving, and asking Claude for cards |

The data is simple. A book has a title, an author, an optional cover, and a list of cards. Each card has a question, an answer, a chapter, a box number and a due date.

The review schedule comes from one line, `IV=[1,2,4,8,16,30]`, which lists the days between reviews for each box. The number of boxes, the layout and the promotion rules are all worked out from that list, so adding a box means adding one number.

## Design decisions

- **Human in the loop.** Claude's cards are drafts until a person approves them. Chapter-based cards come from the model's memory, not the book itself, so they can be confidently wrong.
- **Notes are more reliable than memory.** Cards made from your own notes are grounded in text you supplied. Chapter-only cards depend on how well the model knows the book.
- **Work within the sandbox.** The page can't load images from other websites, so covers are generated automatically or uploaded, and uploads are shrunk to about 200×300 pixels so they stay small.
- **Label AI output honestly.** The fact of the day says "inspired by" a book rather than "from" it, because Claude may share a fact about the book's subject instead.
- **Say one thing big.** Each screen leads with the one thing you came to do (on Review, how many cards are due and a Start button) and keeps everything else small and quiet. Repeated labels and explanations were cut or moved to the bottom.
- **Plan for failure.** If account storage isn't available, the app saves in the browser and says so in the header.

## Changelog

- First version: a five-box Leitner review, card drafting from notes or a chapter, and a library.
- Fixed: added cards stayed on screen after saving, so a second click showed a misleading error. The cause was a screen-refresh rule that was skipped while the button had focus.
- Added a sixth box (30 days) and replaced the hard-coded box count with a single interval list.
- Added book covers in the library.
- Added a setting for missed cards: back to Box 1 (classic Leitner) or down one box (gentler, so one slip doesn't erase weeks of progress).
- Redesigned the Review boxes: each box now shows a ring with the percentage of cards it holds, for all books or the one picked under "Showing". The old card stacks looked like battery gauges as they filled up.
- Added a "New book +" button on the Review tab, which opens Add cards ready for a new title, and labeled each Review ring with the book it describes.
- Moved "New book" to the top-right of the header so it's on every screen, styled as a yellow highlighter pill.
- Added a Fact of the day: a short fun fact inspired by a book in your library, shown after each review session or from a button on the Review tab. One fact a day, rotating across books, with accuracy rules in the prompt. Built by one sub-agent and checked by a second, independent reviewer sub-agent; the review caught two bugs (a stuck loading state after midnight and keyboard activation being swallowed by the review shortcut) that were fixed before release.
- Gave the unselected tabs a soft outline so all three read as tabs, removed the double-check note under the daily fact, and kept the New book button on the top row on phones.
- Restyled the app in a "liquid glass" look inspired by iOS: frosted translucent panels, a sliding lens that follows the selected tab, springy animations, and a slow lava-lamp background of colored blobs that rise and sink (paused when the device asks for reduced motion). Replaced the browser's built-in dropdowns with matching glass menus that work with the mouse and keyboard. Tried first as a separate preview page so the live app stayed untouched until the look was approved.
- Added screenshots to the README, taken automatically with sample data and saved as small images.
- Redesigned the look to be minimal and professional, in colors taken from an old library: parchment page, ivory cards, ink-brown text, bottle-green accent, brass for cards that are due and oxblood for misses, with a walnut "reading room at night" dark mode. Headings and card questions use a serif face, like a book publisher's. The Review screen now leads with a large "cards due" panel and Start button, and the flashcard appears there during a session; box tiles, stats and intro text were trimmed. The liquid glass panels and lava lamp background were removed. Several backgrounds were tried on a separate preview page first (glass over soft colour, a lattice, procedurally drawn marble and carved ornament, soft light with grain) before settling on plain solid surfaces.
- Added a word deck on the flip side of the app: jot a word while reading, and Claude fills in its definition card in the background for review in the same six-box schedule. Words that can't be defined say so with a Try again button, and words jotted without Claude wait and are defined the next time it's available. The back side shares the front's type and layout but reads as a different part of the book: a rosier endpaper tone, italic section heads, a ribbon bookmark, and the word list set like a dictionary page. Built on a separate `word-deck` branch.

## Running it

Open the published artifact on claude.ai. The page also opens directly in a browser, where it saves locally; drafting cards with Claude needs the claude.ai version.
