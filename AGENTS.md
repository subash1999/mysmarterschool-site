# Smart School product site

Plain HTML and CSS. No framework, tracking or remote fonts.

- **This repository is public.** Never add customer names, school domains, server details, credentials or real records. Screenshots use synthetic data only.
- **Every push to `main` publishes the site** after checks pass. Read `DEPLOY.md` before changing deployment.
- **`deployment.json` lists every public file.** Adding or removing one needs the same change there, or the build fails.
- **Claims need evidence.** `FEATURES.md` records what was verified in the app. Do not describe a feature, customer count, price or integration that is not listed there.

## Check a change

```sh
python3 tools/check-static.py
python3 -m unittest discover -s tools -p '*_test.py'
node --test tools/safety.test.mjs
python3 tools/build.py
```

Preview with `python3 -m http.server 8035 --bind 127.0.0.1`. Look at 390 px and 1440 px widths. The README explains how to retake screenshots.
