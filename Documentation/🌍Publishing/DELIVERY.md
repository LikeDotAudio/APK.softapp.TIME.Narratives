# TIME.Narratives delivery

Static JSON, served as it sits in the tree.

- **Repository:** https://github.com/LikeDotAudio/APK.softapp.TIME.Narratives, a submodule of the
  APK.audio monorepo at `PODS/POD.THIN/Softapps/TIME/TIME.Narratives`.
- **Build:** none. **Tests:** none automated; the schema check in
  [ARCHITECTURE.md](../🧩Manual%20and%20Artifacts/ARCHITECTURE.md) is run by hand.
- **Image:** `PODS/POD.THIN/WEB.Frontend-Assets/Docker/Dockerfile` copies all of
  `PODS/POD.THIN/Softapps` to `/srv/www/Softapps` and links `/srv/www/APK:Softapps` to it. The
  Storage-Portal (:8080) proxies `/APK:Softapps/` to that image.
- **Where it lands:** `/APK:Softapps/TIME/TIME.Narratives/<id>.json`, fetched by the OS timeline
  strip, and `../TIME.Narratives/<id>.json` relative to the GANTT page.
- **After an edit:** `up-stack.sh WEB.Frontend-Assets`
  (`PODS/POD.manager/MANAGER.Docktor/K8/up-stack.sh`), then commit here and bump the submodule
  pointer in APK.audio. `.apk.scripts/deploy_all.py` pushes it with every other submodule.
- **Not automated:** no CI workflow, no schema check on push, no public site.
- **Smoke:** `python3 .apk.scripts/smoke.py PODS/POD.THIN/Softapps/TIME/TIME.Narratives` checks
  only that HEAD is pushed ([SMOKE.md](../🧩Manual%20and%20Artifacts/SMOKE.md)).
