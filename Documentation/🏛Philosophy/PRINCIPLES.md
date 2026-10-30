# TIME.Narratives principles

TIME.Narratives is a folder of JSON documents, each the prose reason behind a project or a drawing.
It has no code. Two readers fetch a narrative by id: the GANTT (`TIME.gantt`) and the OS timeline
strip. Ecosystem rules are in the monorepo's `Documentation/🏛Philosophy/` (see *Soft Apps* and
*Doctrine*); this page names only what this folder keeps.

## The rules it keeps

1. **A name, never a path.** A project points at its narrative by bare id. Both readers refuse an
   id holding `/` or `\`, so the fetch cannot leave this folder:
   `TIME.gantt/js/utils/persistence.js:74` and `OS/TimeLine/strip/read-gantt-project.js:185`. The
   schema holds the same rule on the file side (`narrative.schema.json`, `id.pattern`).
2. **The id is the file name.** `the-nightly.json` has `"id": "the-nightly"`; the readers build the
   URL from the project's id (`persistence.js:76`), so the two must match.
3. **A missing narrative is not an error.** A 404 leaves the GANTT title bar as it was
   (`persistence.js:77`, `.catch(() => {})` at `:85`); the strip resolves to `null`
   (`read-gantt-project.js:193`). A project without a narrative is one whose story has not been
   written yet.
4. **One shape, written down.** Every narrative names `narrative.schema.json` in `$schema`, and
   the schema forbids unknown keys (`additionalProperties: false`).
5. **Data, not code.** The folder holds JSON only; the reader lives in the app that uses it.

## Where it breaks them

- **The launcher can open it, and shows a folder.** It has no page, so the softapp catalogue
  (`PODS/POD.THIN/WEB.OsApi/SRC/server.py`, `walk_project`) lists it as a `folder` app
  (`display.json`, `"tech": "folder"`) and opening it shows a directory listing.
- **Only one narrative is wired to a project.** `the-nightly` is cited by `TIME.gantt/show.json:4`.
  `big-picture-flow` names a drawing (`EDITORS/EDITORS.CAD.Like.audio/Drawings/big-picture-flow.dxf`)
  but no project names it, so no reader ever shows it.
