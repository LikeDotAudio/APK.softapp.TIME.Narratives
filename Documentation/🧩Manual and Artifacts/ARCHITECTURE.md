# TIME.Narratives architecture

## What is in it

| File | Role |
|---|---|
| `narrative.schema.json` | JSON Schema (draft 2020-12) for one narrative |
| `the-nightly.json` | The worked example; `TIME.gantt/show.json` names it (`"narrative": "the-nightly"`) |
| `big-picture-flow.json` | Why the CAD gained Flow blocks; names `EDITORS/EDITORS.CAD.Like.audio/Drawings/big-picture-flow.dxf` |
| `display.json` | The OS catalogue entry |

## The shape

`id` (equals the file name), `title`, `summary`, `created` (`YYYY-MM-DD`), `drawing` (a
Softapps-relative path or `null`), `body` (paragraphs) are required; `example` and `note` are
optional. `note` is for maintainers and no reader shows it.

## How it is read

```
project.json  "narrative": "<id>"
      │
      ├─ TIME.gantt  js/utils/persistence.js  reflectNarrative()
      │     fetch ../TIME.Narratives/<id>.json → title bar tooltip:
      │     "From the narrative — <title>", summary, "▲ from <drawing>"
      │
      └─ OS timeline strip  OS/TimeLine/strip/read-gantt-project.js  OS.loadOpenNarrative()
            fetch /APK:Softapps/TIME/TIME.Narratives/<id>.json → {id, title, summary, drawing}
```

`body` is not displayed by either reader today; it is the long form for a person opening the file.

## Adding a narrative

1. Write `<id>.json` with `"$schema": "narrative.schema.json"`.
2. Set `"narrative": "<id>"` on the project in `TIME.gantt`.
3. Validate:

```sh
python3 -c "import json,jsonschema,glob;s=json.load(open('narrative.schema.json'));[jsonschema.validate(json.load(open(f)),s) for f in glob.glob('*.json') if f not in ('narrative.schema.json','display.json')]"
```
