# TIME.Narratives principles

TIME.Narratives is a folder of JSON documents, each the prose reason behind a project or a drawing. It has no program except its checker. This page names only what this folder keeps.

1. **A name, never a path.** A project points at its narrative by bare id; the schema refuses `/` and `\` (`narrative.schema.json`, `id.pattern`) and the GANTT refuses the same (`../TIME.gantt/project-format.js:138`).
2. **The id is the file name.** The reader builds the URL from the id (`../TIME.gantt/project-format.js:293`), and `check.py:65` fails when they differ.
3. **A missing narrative is not an error.** A 404 leaves the title bar as it was (`../TIME.gantt/js/utils/persistence.js:71`-`95`). A project without one is a project whose story has not been written yet.
4. **One shape, written down and enforced.** Unknown keys are refused (`additionalProperties: false`) and `check.py` applies the schema.
5. **Data, not code.** The reader lives in the app that uses the folder.

## Where it shows

- The app catalogue lists the folder as a `folder` app (`display.json`, `"tech": "folder"`); opening it shows a directory listing.
- Only `the-nightly` is wired to a project (`../TIME.gantt/show.json:4`). `big-picture-flow` names a drawing but no project names it, so no reader shows it.
