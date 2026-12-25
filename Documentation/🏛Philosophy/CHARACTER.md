# TIME.Narratives character

**What it cares about:** writing down why, once, in full sentences, next to the plan and the drawing.

## Voice

The narratives are written like a person arguing a case:

- "The show runs three hundred times, so plan the night once" (`the-nightly.json`, `title`).
- "Writing it as three hundred copies of the same plan is how a schedule stops being readable" (`the-nightly.json`, `body`).
- "A port's side is its identity, not a hint about its position" (`big-picture-flow.json`, `body`).
- "A connector is a graph edge that happens to be drawn" (`big-picture-flow.json`, `body`).

The checker's voice is the same: "the narratives are what the README says they are" (`check.py:3`).

## Odd choices

- The folder is a submodule and a repository of its own, although it holds two documents.
- `index.json` carries a `$comment` that says "Do not edit."
- A drawing check outside the monorepo is printed as skipped, "not passed" (`check.py:12`).

## Scars

An earlier version had a `$schema` value that named no real schema; the schema was added and enforced later (commits `90de1aa`, `422e64e`).
