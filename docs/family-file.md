# The family file

One JSON file holds everything the game knows. Your AI can write it, or you can: open it on [the page](https://bindermeir.github.io/dynasty-family/#make) and the game is ready.
The page also makes it from a GEDCOM or from names you type ("Save the family file"). Machine-readable form: [schema/family.schema.json](../schema/family.schema.json).

```json
{
  "format": "dynasty/1",
  "game": { "family": "Calder", "language": "en", "root": "nora", "depth": 0, "motto": "Still at the table" },
  "privacy": { "living": "name" },
  "people": [
    { "id": "nora", "name": "Nora Calder", "sex": "f", "father": "daniel", "mother": "sofia", "living": true },
    { "id": "thomas", "name": "Thomas Calder", "sex": "m",
      "born": { "date": "1890", "place": "Wick, Scotland" }, "died": { "date": "1961", "place": "Portland" },
      "occupation": "lighthouse keeper", "story": "Kept a log of every ship and, on slow nights, of every gull.",
      "proof": "documented", "sources": ["Lighthouse service book, 1921"], "photo": "photos/thomas.jpg" }
  ],
  "facts": [
    { "person": "thomas", "title": "Ships and gulls", "question": "Who kept a logbook of ships and, on slow nights, of gulls?",
      "story": "He tended the light for twenty-six years.", "source": "Lighthouse logbook, 1921–1947", "proof": "documented" }
  ],
  "crest": { "quarters": [ { "charge": "tower", "field": "blue", "metal": "gold", "text": "Thomas Calder kept the light." } ] }
}
```

## game

| Field | Meaning |
|---|---|
| `root` | The person whose ancestors are the cards. The youngest child or grandchild gives the fullest deck. Not a card, and neither are the parents. |
| `family` | The name on the box. `title` replaces the whole title if you want another one. |
| `depth` | `5` = 60 cards, up to the great-great-great-grandparents. `4` = 28 cards. `0` = chosen for you: 60 cards once 34 or more ancestors are known, at least 14 of them in the outermost ring; otherwise 28. |
| `language` | `en` or `he`. For another language see [strings](#strings). |
| `motto` | Up to 60 characters, on the ribbon of the emblem. |
| `paper` | `a4` or `letter`. |

## people

Only `id` and `name` are needed. `father` and `mother` are ids. Leave out anyone you do not know: the game makes a
"Not found yet" card, with the years, place and surname that follow from the child.

- **`name`** is the name to print. For married women the custom differs between families; put the name the family uses in `name`
  and the surname at birth in `birthSurname`. Use `surname` only when the last word of the name is not the surname.
- **`born`, `died`**: `{ "date", "place" }`. Dates may be free text (`"abt 1820"`, `"4 MAR 1820"`). The card shows the year, with `~` when the date is not exact.
- **`proof`**: `documented` (a record made at the time says so), `likely` (records point to it, one link is inferred), `tradition` (the family tells it).
  Leave it out if you have not checked. A dot on the card shows the level.
- **`living`**: `true` or `false` settles it. Without it, a person with no recorded death who was born, or probably born, in the last 100 years counts as living.
- **`photo`**: the file name of a picture (JPG, PNG, WebP, GIF). Drop the pictures on the page together with the family file; it makes them small and puts them in the game.

## privacy.living

`name` (default): a living person's card carries the name only. `hide`: the card says "Living relative". `full`: everything; use it only if they agreed.
The game file and the printed cards contain only the people of the deck, and what this setting leaves out is **removed**, not hidden.
Free text (`story`, facts, crest) is kept as written, so do not write private things about living people in it.

## facts

Quiz questions whose answer is a person in the deck. Yours come first; the game adds simple ones (place, trade, years) up to 60, and only when
exactly one card fits. Every fact card shows a title, the question, three answers, and after that the story and where it is known from.

| Field | Meaning |
|---|---|
| `person`, `question` | Needed. The id of the right person, and the question. |
| `title` | Two to four words above the question. They must not give the answer away. |
| `wrong` | Two wrong answers: ids of other people in the deck. Leave it out and the game picks two of the same sex and about the same generation. If the answer is not a person, write `answer` and two `wrong` texts of the same kind. |
| `story` | One or two sentences, shown after the answer. |
| `source` | Where it is known from: a record and its year, or who told it. |
| `proof` | `documented`, `likely` or `tradition`, as for people. |
| `answer` | Only if it should say more than the name. |
| `image` | The file name of a picture. Without one the card carries a drawing; `drawing` chooses which, from the 50 below. |

## crest

Four quarters, one for each grandparent, in this order: father's father, father's mother, mother's father, mother's mother.

| Field | Values |
|---|---|
| `quarters[].charge` | one of the 50 drawings below |
| `quarters[].field`, `metal` | `blue red green purple black teal gold silver`; one light on one dark |
| `quarters[].text` | one sentence: which person or record this comes from |
| `division` | `quarterly`, `per-pale` (two halves), `plain` |
| `garland`, `top` | `laurel wheat none` · `star crown tree book sun bird none` |
| `image` | a picture made by an image model, shown instead of the drawing |

The drawings: fish, ewer, sun, moon, star, compass, rose, tree, wheat, grapes, key, anchor, ship, book, quill, hammer, anvil, scissors, spool, wheel,
tower, house, bridge, mountain, river, bell, candle, menorah, horseshoe, barrel, scales, crown, heart, bird, bee, violin, knot, sword, sickle, boot, mortar, harp, lily, leaf, axe,
arrow, coins, hands, hexagram, cross.

It is a new emblem and the game says so. If your family has a documented historic coat of arms, describe it in `text` and use its picture as `image`.

## strings

Any text of the game can be replaced: `{ "strings": { "weave.name": "Our game" } }`. All the texts, with their keys, are in [texts.en.json](texts.en.json).

**Another language:** set `language` to its code, translate the values of that file and put them all under `strings`. Set `lang.name` to the language's own name and `lang.dir` to `ltr` or `rtl`.
Keep every `{placeholder}`. A value with `|` has two forms, for one and for the rest: `"1 card|{n} cards"`. Father and mother have three forms, by the child:
`role.father.m` (a man's father), `role.father.f` (a woman's father), `role.father.` (not known).
