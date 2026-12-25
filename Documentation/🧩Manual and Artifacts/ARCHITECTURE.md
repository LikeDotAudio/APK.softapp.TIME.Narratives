# TIME.Narratives architecture

## What is in it

| File | Role |
| --- | --- |
| `narrative.schema.json` | JSON Schema for one narrative |
| `index.json` | List of id, title and drawing; written by `check.py --write` |
| `check.py` | Validation: schema, id = file name, drawing exists, index current |
| `the-nightly.json` | Worked example, named by `TIME.gantt/show.json` |
| `big-picture-flow.json` | Why the CAD gained Flow blocks; names a DXF drawing in EDITORS.CAD.Like.audio |
| `display.json` | Catalogue entry |

## How it is read

```
project.json  "narrative": "<id>"
      |
      |- TIME.gantt  reflectNarrative()
      |     fetch ../TIME.Narratives/<id>.json -> title bar tooltip:
      |     "From the narrative - <title>", summary, "from <drawing>"
      |
      `- OS timeline strip  read-gantt-project.js
            same id, same URL rule -> {id, title, summary, drawing}
```

`body` is not displayed by either reader today.
