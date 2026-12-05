# CurseForge page

Everything needed to fill the Celestial Skill Tree project page.

```
preview.html     open in a browser to see the description, the Modrinth version and the changelog
pages/           text to paste: description.md, modrinth-description.md, gallery.md, changelog-<version>.md
images/          banner, gallery, description and changelog pictures (linked from the pages, keep the paths)
scripts/         common.py holds the shared drawing code; the other scripts build the pictures
fonts/           PixelifySans.ttf, used for every title in the pictures
```

| File | Where it goes |
|---|---|
| `pages/description.md` | Description (paste it in the Markdown editor) |
| `pages/changelog-<version>.md` | Changelog field of the file upload |
| `images/banner.png` | Top of the description |
| `images/gallery/*.png` | Images tab, in this order |

The pages link the pictures from `raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/`,
so push this repository before publishing, and don't move or rename anything inside `images/`.

## Summary

Your skills, written in the stars. A constellation skill tree that is different in every world.

## Scripts

Run them from the `scripts` folder. `<mod repo>` is the path to the
[celestial-skill-tree](https://github.com/LesteOFF/celestial-skill-tree) repository.

| Command | What it does |
|---|---|
| `python description_images.py <mod repo>` | Redraws the headers and framed pictures in `images/description` from the mod textures and the screenshots in `<mod repo>/run/screenshots` |
| `python changelog_images.py <mod repo> <old commit> <old version> <new version>` | Draws `images/changelog`: a version header and old → new comparisons of the node frames and icons. The old textures come from `<old commit>` |
| `python banner.py <tree screenshot>` | Dims the shot and lays `images/banner_title.png` over it |

For the banner, run `./gradlew runClient -Pvisualqa -Pgallery` in the mod repository first; it writes
`run/screenshots/gallery_banner_tree.png`, the tree without the HUD.

## Gallery

| Image | Title | Description |
|---|---|---|
| `01-star-chart.png` | The Star Chart | Every class is a constellation and every skill a star. The whole chart comes from the world seed. |
| `02-keystone-juggernaut.png` | Keystones | Strong effects with a drawback, at the tips of each class. |
| `03-keystone-thousand-cuts.png` | Plan before you spend | Every skill shows its cost and what a click will do. |
| `04-black-hole.png` | Black Holes | Boost the skills around them and seal the rest. |
| `05-astral-gate.png` | Astral Gates | Portals that link opposite sides of the chart. |
| `06-stats-panel.png` | Character Stats | Every bonus from the tree, the birth sign and conditional effects in one panel. |
| `07-birth-chart.png` | Birth Chart | One of twelve signs on your first login, with a bonus that stays forever. |
| `08-eclipse.png` | Eclipse | Monsters walk in daylight, but respecs are free until dusk. |
| `09-legendary-tabs.png` | Legendary Tabs | With Legendary Tabs installed, a tab in the inventory opens the star chart. |
| `10-jei-atlas.png` | JEI | Every item and block has a JEI page saying where it comes from and what it does. |

The screenshots are captured by `./gradlew runClient -Pvisualqa -Pgallery` in the mod repository (saved in
`run/screenshots/gallery_*.png`).
