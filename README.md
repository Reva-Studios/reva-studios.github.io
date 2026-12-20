# Reva Studios

The studio homepage, live at https://reva-studios.github.io.

- `index.html`: the page itself, with its fonts in `fonts/` and images in `img/`
- `ennead/`: Ennead Sudoku's pages (home, privacy, terms, support, and `c.html` for challenge links), served at https://reva-studios.github.io/ennead/. Fonts are self-hosted in `ennead/fonts/`.
- `goldcopy/`: GoldCopy's pages (home, privacy, terms, support), served at https://reva-studios.github.io/goldcopy/. The source is `site/` in the goldcopy repository; copy it here when it changes.
- `tevum/`: Tevum's pages (home, privacy, support, open-source licences) and `app-version.json`, which the app reads to offer updates, served at https://reva-studios.github.io/tevum/. The source is `site/` in the tevum repository (built by `tools/site/build.py`); copy it here when it changes, and after every store release once the version file has the new version. Tevum joins the homepage's app list on launch day.
- Ebonora's own site lives in the [ebonora](https://github.com/Reva-Studios/ebonora) repository and is served at https://reva-studios.github.io/ebonora/

GitHub Pages publishes the `main` branch as it is; there is no build step.

Contact: contactrevastudios@gmail.com
