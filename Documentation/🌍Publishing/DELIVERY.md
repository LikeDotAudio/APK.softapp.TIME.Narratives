# TIME.Narratives delivery

Static JSON, served as it sits in the tree.

- **Repository:** https://github.com/LikeDotAudio/APK.softapp.TIME.Narratives, a submodule of the
  APK.audio monorepo at `PODS/POD.THIN/Softapps/TIME/TIME.Narratives`.
- **Build:** none. **Check:** `python3 check.py` (python3 + `jsonschema`), run before pushing as
  the monorepo's check lanes are run by hand.
- **Image:** `PODS/POD.THIN/WEB.Frontend-Assets/Docker/Dockerfile` copies all of
  `PODS/POD.THIN/Softapps` to `/srv/www/Softapps` and links `/srv/www/APK:Softapps` to it. The
  Storage-Portal (:8080) proxies `/APK:Softapps/` to that image.
- **Where it lands:** `/APK:Softapps/TIME/TIME.Narratives/<id>.json`, fetched by the OS timeline
  strip, and `../TIME.Narratives/<id>.json` relative to the GANTT page.
- **After an edit:** `up-stack.sh WEB.Frontend-Assets`
  (`PODS/POD.manager/MANAGER.Docktor/K8/up-stack.sh`), then commit here and bump the submodule
  pointer in APK.audio. `.apk.scripts/deploy_all.py` pushes it with every other submodule.
- **Not automated:** no CI workflow (the check is one local command), no public site.
- **Smoke:** `python3 .apk.scripts/smoke.py PODS/POD.THIN/Softapps/TIME/TIME.Narratives` checks
  only that HEAD is pushed ([SMOKE.md](../🧩Manual%20and%20Artifacts/SMOKE.md)).

## Delivered from the 2026-10-30 audit

Part of the APK:OS shell's planning chain: read by TIME.gantt (title-bar tooltip), MANAGEMENT.Projects (card chain) and the OS TimeLine strip.

- **The schema is actually enforced** — `check.py` validates every narrative with `jsonschema` (Draft 2020-12) against `narrative.schema.json`, checks `id` equals the file name, and keeps `index.json` current; exit 1 on any failure. Verified: passes on both narratives; a deliberately broken copy (`id` renamed + unknown key) fails with both reasons.
- **Schema versioned** — `$id` is `narrative.schema.v1.json`; optional `formatVersion` (const 1) added to the schema and stamped on both narratives; the description tells readers to refuse a higher number.
- **Drawing paths checked** — `check.py` fails if a `drawing` does not exist under the Softapps tree this folder sits in (skipped, and said so, outside the monorepo). `big-picture-flow.json`'s drawing resolves. Bare Softapps-relative paths are kept rather than ids, because the CAD repo has no drawing-id registry to point at; the check makes a rename there visible.
- **Discovery without knowing ids** — `index.json` lists every narrative (id, title, drawing), generated and checked by `check.py`.

## Releases
- **Released `2.0.0`, tag `v2.0.0`** (2026-11-01, ROAD-3452, the owner's V2) — no SDK pin; every manifest says 2.0.0; GitHub release `v2.0.0`.
