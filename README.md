# islet-release

Public download page for **[Islet](https://github.com/dophuan/hidden-nav)** (macOS menu bar app).

- **Site:** enable [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) on this repo → **Settings → Pages → Deploy from branch `main` / root**.
- **URL:** `https://dophuan.github.io/islet-release/` (or a custom domain later).
- **Binaries:** not stored here. The page links to DMG assets on [hidden-nav releases](https://github.com/dophuan/hidden-nav/releases).

## Publishing a new version

In the **hidden-nav** repo:

```bash
git tag v1.0.0
git push origin v1.0.0
```

The [Release DMG](https://github.com/dophuan/hidden-nav/actions) workflow builds `Islet-*.dmg` and attaches it to the GitHub Release. This site picks up the latest release automatically.

## Local preview

```bash
python3 -m http.server 8080
# open http://localhost:8080
```
