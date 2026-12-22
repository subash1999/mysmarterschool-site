# Smart School product site

Plain HTML and CSS. No framework, tracking or remote fonts.

- **This repository is public.** Never add customer names, school domains, credentials or real records, or server details beyond those already in `DEPLOY.md`. Screenshots use synthetic data only.
- **Every push to `main` publishes the site** after checks pass. Read `DEPLOY.md` before changing deployment.
- **New pages go under `guide/` or `about/`.** List every new file in `deployment.json` and add the page to `sitemap.xml`. A new top-level folder is left out, or fails the build once listed, until `tools/build.py`, `tools/check-static.py` and `tools/deploy.py` allow it.
- **Claims need evidence.** `FEATURES.md` records what was verified in the app. Do not describe a feature, customer count, price or integration that is not listed there.

## Check a change

```sh
python3 tools/check-static.py
python3 -m unittest discover -s tools -p '*_test.py'
node --test tools/safety.test.mjs
python3 tools/build.py
```

Preview with `python3 -m http.server 8035 --bind 127.0.0.1`. Look at 390 px and 1440 px widths. The README explains how to retake screenshots.
