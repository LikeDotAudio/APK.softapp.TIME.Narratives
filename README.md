# TIME.Narratives

> ⏱️ **Time Narratives** — a folder of plain JSON narratives: the prose "why" behind a project or a drawing. It has no code; `TIME.gantt` reads a narrative to explain the project it has open.

---

## 🧩 Architectural Role
* **Family**: TIME (time, scheduling and sync)
* **Category**: data — narrative documents, no executable
* **Pipeline Stage**: planning — the story a Gantt project or a CAD drawing is tied to

---

## ⚙️ Repository Overview
A standalone Git repository, mounted as a submodule at `PODS/POD.THIN/Softapps/TIME/TIME.Narratives` in the APK.audio monorepo.

| File | What it is |
|---|---|
| `the-nightly.json` | Worked example of the project → narrative link: a nightly show planned as one night, repeated. `"example": true`. Cited by `TIME.gantt/show.json` (`"narrative": "the-nightly"`) — renaming the file breaks that pair |
| `big-picture-flow.json` | Why the CAD needed Flow blocks (source / process / split / sink, ports on fixed sides). Its drawing is `EDITORS/EDITORS.CAD.Like.audio/Drawings/big-picture-flow.dxf` |
| `narrative.schema.json` | JSON Schema every narrative names in `$schema`; the shape below, enforced |
| `display.json` | The OS shell's display entry |

### Narrative shape
```json
{
  "$schema": "narrative.schema.json",
  "id": "the-nightly",          // equals the file name without .json
  "title": "…",
  "summary": "…",
  "created": "2026-08-29",
  "drawing": "path/to/drawing.dxf" | null,
  "example": true,              // optional
  "note": "…",                  // optional, for maintainers
  "body": ["paragraph", "…"]
}
```

---

## 🚀 Usage & Integration
* **Web Portal Entry**: no page of its own. It is read by `TIME.gantt`: a project with `"narrative": "<id>"` makes the Gantt fetch `../TIME.Narratives/<id>.json` and show `title`, `summary` and `drawing` as the tooltip on the project name (`TIME.gantt/js/utils/persistence.js`, `reflectNarrative`)
* **Remote Repository**: https://github.com/LikeDotAudio/APK.softapp.TIME.Narratives.git

There is nothing to build or run. To check the files against the schema:

```sh
python3 -c "import json,jsonschema;s=json.load(open('narrative.schema.json'));[jsonschema.validate(json.load(open(f)),s) for f in ('the-nightly.json','big-picture-flow.json')]"
```

---

## 🏛 Philosophy

* **A name, never a path.** A project names its narrative by bare id; the Gantt refuses any id containing `/` or `\` so the fetch cannot leave this folder (`TIME.gantt/js/utils/persistence.js`).
* **A missing narrative is not an error.** A project without one is a project whose story has not been written yet: a 404 leaves the Gantt as it was, silently (`reflectNarrative`'s `.catch(() => {})`).
* **Declare once, reference everything.** `the-nightly.json` argues for one night declared once with crew and gear referenced, not retyped three hundred times.
* **Data, not code.** The folder holds only JSON; the reader lives in the app that uses it.

---

## 📚 Wiki
The depth lives in the wiki: [Documentation/README.md](Documentation/README.md) — principles, architecture, delivery.

## 🛣 Plans
Plans live only in the monorepo roadmap: `Documentation/🛣Roadmap/roadmap.htm`.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
