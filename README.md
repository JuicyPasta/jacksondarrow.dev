# jacksondarrow.dev

The page I send family and friends with all my apps on it.

`apps.json` is the list. `build.py` checks the App Store and Play and only shows a store button once the app is actually live there, then writes `index.html` from `template.html`. GitHub Pages serves it.

```sh
python3 build.py
python3 -m unittest test_build   # the holds below, stores stubbed, no network
```

The hourly site sync (`Projects/scripts/sync_sites.py`, runner job `sites-sync`) keeps `apps.json` and `icons/` synced with `AppKit/release/apps.yml`, upgrades `juicypasta.github.io/<slug>/` links to `<slug>.ottoapp.dev` once live, runs `build.py` (App Store + Google Play), and commits and pushes any change. The review watcher (`Projects/scripts/app-review-watch.py`, every 15 minutes) also rebuilds and pushes `index.html` right after an iOS release goes on sale (up to 3 days).

To keep an app's store buttons off, in its `apps.json` entry:

- `"hold": "<why>"`: no App Store or Play button, whatever the stores say, until someone removes the line.
- `"hold_below": "1.0.1"`: no buttons while the US App Store's version is below 1.0.1 (or missing, or not plain numbers and dots; compared part by part, so 1.0.10 is above 1.0.9). The first build after it's 1.0.1 or later shows them, nobody has to edit anything. Prefetch has this one: 1.0.0 can blank a downloaded thread, so it stays under Coming soon until 1.0.1 is out (#104).
