# 🔍 Architecture audit — TIME.Narratives (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
Narratives — the prose "why" behind a Gantt project or a CAD drawing — as plain JSON documents with a JSON Schema. Data only, no code: two narratives (`the-nightly.json`, `big-picture-flow.json`), `narrative.schema.json`, `display.json`; ~5 KB.

Sampled: every tracked file, plus the two readers outside the repo (`TIME.gantt/js/utils/persistence.js`, `OS/TimeLine/strip/read-gantt-project.js`) to see how the documents are consumed.

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| TIME.gantt | fetches `../TIME.Narratives/<id>.json` (`persistence.js:63`); `show.json` cites `"narrative": "the-nightly"` | Customer (Published Language: the schema) |
| OS TimeLine strip | `OS.NARRATIVE_DIR = 'APK:Softapps/TIME/TIME.Narratives'` (`read-gantt-project.js:175`) | Customer |
| EDITORS.CAD.Like.audio | `drawing` field holds a Softapps-relative path, e.g. `EDITORS/EDITORS.CAD.Like.audio/Drawings/big-picture-flow.dxf` | Conformist (path reference outward) |
| OS shell | `display.json` registry entry | Conformist |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 2 | Cohesive and dependency-free; `drawing` is still a path into another repo (now checked); readers locate this folder through TIME.gantt's `NARRATIVES_DIR`, and can list it from `index.json`. |
| Boundary Integrity | 3 | The document shape is the published contract, declared by `narrative.schema.json` with `additionalProperties: false`; `id` forbids separators. |
| Duplication Control | 3 | One schema, no copied logic. |
| Testing & Contracts | 3 | `python3 check.py` validates every narrative against the schema, the id/file-name rule, drawing existence and the index. |
| Change management | 3 | Schema `$id` is versioned and files carry `formatVersion`; a rename fails the index check. |

Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

Delivered items are recorded in [🌍Publishing/DELIVERY.md](../%F0%9F%8C%8DPublishing/DELIVERY.md) ("Delivered from the 2026-10-30 audit").

## Findings
1. **Good — a real schema, now enforced.** [narrative.schema.json](../../narrative.schema.json) requires `id, title, summary, created, drawing, body`, pins `created` to `YYYY-MM-DD`, forbids `/` and `\` in `id` and rejects unknown keys; `check.py` runs it.
2. **Good — honest about its single live use.** [the-nightly.json](../../the-nightly.json) `note` names the one consumer and the rename hazard.
3. **Residual — the OS strip's own path.** `OS/TimeLine/strip/read-gantt-project.js` (root repo) still spells `APK:Softapps/TIME/TIME.Narratives`; the root handoff for the GANTT reader covers it (`narrativeUrl`).
