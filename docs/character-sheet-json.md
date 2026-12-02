# Character sheets in JSON

Besides PDF sheets, CriticalTable reads a character sheet written as a small JSON file. Use it for any game: you decide
what's on it. It shows as a clean sheet in the table, its rolls are buttons, its HP/AC/… fill the token, and its
initiative goes straight into Adventure → Turn order.

## Using one

1. Write the file (start from [examples/character-sheet.json](examples/character-sheet.json)) and save it as `something.json`.
2. Add it like a PDF sheet: drop it on the table, pick it in a new token's **Sheet**, or add it to a character in your profile.
   (It is kept in your Google Drive/OneDrive like your other files.)
3. Open the token's sheet. Click a gold button to roll.

## The format

```json
{
  "format": "criticaltable-sheet",
  "name": "Aria Windrunner",
  "system": "D&D 5e",
  "sections": [
    { "title": "Basics", "entries": [
      { "label": "HP", "value": 27, "max": 27 },
      { "label": "AC", "value": 15 },
      { "label": "Initiative", "roll": "+3", "kind": "initiative" }
    ] },
    { "title": "Attacks", "entries": [
      { "label": "Longbow", "kind": "attack", "roll": "+5", "damage": "1d8+3" }
    ] }
  ],
  "notes": "Free text at the bottom."
}
```

| Key | Required | What it is |
|---|---|---|
| `format` | yes | Always `"criticaltable-sheet"`. |
| `name` | yes | The character's name (also the token's name when it has none). |
| `system` | no | The game, shown next to the name. |
| `sections` | yes | A list of boxes, each with a `title`, its `entries`, and optionally `columns` (1–4, default 2). |
| `notes` | no | Free text at the end. |

Each entry:

| Key | What it is |
|---|---|
| `label` | Its name (required). |
| `value` | What's written: a number or text. |
| `max` | With a number `value`, its maximum (`27 / 27`). |
| `roll` | Something to roll: `"+5"` (the table's main dice plus 5, as set in the System tab), `"1d20+5"`, `"2d6+1"`. |
| `kind` | `"initiative"` (rolls into the turn order; a label starting with *Initiative*/*Iniciativa*/*Init* counts too) or `"attack"` (rolls to hit, then `damage`). |
| `damage` | An attack's damage: `"1d8+3"`. Gets its own button. |
| `threat`, `times` | An attack's critical: from this number on (default 20), and its multiplier (default 2). |

**Token resources:** an entry whose `label` is the name of one of the table's resources (Game master panel → Tokens, e.g.
`HP`, `PM`, `Defense`) fills it on the token when it's empty: a bar takes `value` and `max`, a single value takes `value`.

**Effects:** the master's effects (System tab → Effects) change these rolls by name, as on PDF sheets.

Limits: 50 sections, 300 entries, labels up to 80 characters. Anything else in the file is ignored, so you can keep your
own data in it too.
