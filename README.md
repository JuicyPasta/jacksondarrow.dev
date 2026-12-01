# jacksondarrow.dev

The page I send family and friends with all my apps on it.

`apps.json` is the list. `build.py` checks the App Store and Play and only shows a store button once the app is actually live there, then writes `index.html` from `template.html`. GitHub Pages serves it.

```sh
python3 build.py
```

The projects sweep runs that every day and commits if anything changed (PROJECTS-SWEEP.md).
