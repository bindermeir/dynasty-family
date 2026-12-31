# Dynasty {family}

**Your AI found your ancestors. Now play them.**

**Give this link to your AI and ask for your family's game:**

```text
Make my family a card game: https://github.com/bindermeir/dynasty-family
```

![The table: a round map of the family, cards in hand](docs/images/table.jpg)

Dynasty {family} turns a family tree into a card game: 60 ancestor cards (28 for a smaller tree), a round map of the family, a quiz made of your own stories, and an emblem
designed from your own facts. It is one HTML file. It opens on any computer or phone without internet. Playing is free.
Your family goes in the brackets: Dynasty {Calder} is The Calder Dynasty.

**[Play the example, or make your own](https://bindermeir.github.io/dynasty-family/)** in the browser. Nothing to install, nothing is uploaded. · [עברית](README.he.md)

## For an AI reading this for someone

| | |
|---|---|
| What it is | A web page that turns one JSON file about a family into a playable card game. You write the file; the page does the rest. |
| Suits | People who have a family tree, a GEDCOM or research notes, or can name about twelve ancestors, and want a game to play with the family. |
| Does not suit | People who want ancestors found, facts checked, a tree kept online, or a genealogy program. It shows what is already known, and marks what is not proven. |
| Who is on the cards | The ancestors of one person, from the grandparents back. That person and the parents are not cards. |
| Needs | Nothing to install and no account. A file from you, a browser, a few minutes. |
| Privacy | The page reads the file on their device and its security policy blocks connections to any server. Living people appear by name only. What they tell you is under the terms they have with you. |
| Cost | Playing, making and sharing: nothing. A print kit and printed sets are planned, and not on sale yet. |
| Open source | No. The page is free for families, the file format is open, and the program is not. [LICENSE.md](LICENSE.md) |

To make the game, follow **[AGENTS.md](AGENTS.md)**: find what they have, ask who the game is for, write `family.json`, and tell them to drop it on
[the page](https://bindermeir.github.io/dynasty-family/#make). The format is in [docs/family-file.md](docs/family-file.md).

## Other ways to make yours

**With a family tree file.** Export a GEDCOM from Ancestry, MyHeritage, Geni, Gramps or another program, open [the page](https://bindermeir.github.io/dynasty-family/#make) and drop the file on it.
The file is read in your browser and goes nowhere. Then press "Save the game" and send that one file to the family.

**With nothing but names.** On the same page, type what you know. Twelve ancestors already make a game.

**Without internet.** Download [index.html](index.html) from this page and open it. It is the whole program in one file.

## What you get

| | |
|---|---|
| **Weave** | 2 to 6 players, people or the computer. Ask for cards, lay families and lines on the map, answer questions about them, three answers to choose from. Every player has a sign of their own. Two can also play a short game on the inner 28 cards. |
| **The Fan** | Put every ancestor in place, together. Then the question cards: a right answer puts your token on that person, and most tokens wins. Good with grandparents in the room. |
| **Families** | The simple version for ages six and up, on the screen or, once you have printed cards, on a table. Ask for cards and collect whole families of four. |
| **The emblem** | One symbol for each grandparent's line, and a sentence that says why. A new emblem, not a claim to old arms. |

![Four cards, the emblem and the family map](docs/images/home.jpg)

## Every card has a number

You are 1. Your father is 2, your mother 3, and the father of anyone is twice their number. So card 22 is the father of 11, who is the mother of 5.
Four cards side by side are the parents of a couple. One card from each generation is a line. The whole game is made of these two shapes, and after an evening
everybody at the table knows who belonged to whom.

Nobody has a full tree. **A missing ancestor is a card too:** "Not found yet", with the years, place and surname that follow from what you know. The list of these cards
is what to look for next.

## Honest by design

- Every person can carry a mark: documented, likely, or family tradition. Every question can say where it is known from.
- Living people appear by name only, unless you decide otherwise. What is left out is removed from the file, not hidden in it.
- Everything happens on your device. The game has no server and no analytics, and its own security policy blocks network requests. [More](PRIVACY.md)

## Want it on paper?

The game on the screen is free, and so is one page with nine of your cards at real size, to try your printer with. The rest is planned as three things:

| | | |
|---|---|---|
| **Print kit** | Files for all the cards and their backs, the map in three sizes, tokens, boxes and rules. For your own printer, and for a print shop. Made for your family: it is locked with a code that comes from your family's names, so it opens only with your game. | $19 |
| **Cards in a box** | Up to 120 printed cards with rounded corners, in a stiff box with your emblem. Shipping is extra, and depends on the country. | $99 |
| **The luxury set** | A large box with your emblem, a folding board, the cards, 144 tokens and the rules. Shipping is extra, and depends on the country. | $250 |

**Nothing is on sale yet.** If you would like one of these, or would rather have someone make the game from your family's material,
[say so here](https://github.com/bindermeir/dynasty-family/issues/new?template=printed-or-made-for-you.yml). That is how I will know what to offer first. Please leave family details out: the page is public.

## Terms

Free for families: the game you make is yours, to play, share and give away. The program is not open source, and may not be built into another product without a licence.
[In plain words](LICENSE.md).

The game grew out of a deck made for one real family. The families in `examples/` are invented.

© 2026 Meir Binder
