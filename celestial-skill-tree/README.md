# CurseForge page

Everything needed to fill the Celestial Skill Tree project page.

```
preview.html     open in a browser to see the description, the Modrinth version and the changelog
pages/           text to paste: description.md, modrinth-description.md, gallery.md, changelog-<version>.md
images/          banner, gallery, description and changelog pictures (linked from the pages, keep the paths)
scripts/         common.py holds the shared drawing code; the other scripts build the pictures
fonts/           PixelifySans.ttf, used for every title in the pictures
```

| File                           | Where it goes                                 |
| ------------------------------ | --------------------------------------------- |
| `pages/description.md`         | Description (paste it in the Markdown editor) |
| `pages/changelog-<version>.md` | Changelog field of the file upload            |
| `images/banner.png`            | Top of the description                        |
| `images/gallery/*.png`         | Images tab, in this order                     |

The pages link the pictures from `raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/`,
so push this repository before publishing, and don't move or rename anything inside `images/`.

## Summary

A constellation skill tree generated from your world's seed, so every world has its own sky.

Run them from the `scripts` folder. `<mod repo>` is the path to the
[celestial-skill-tree](https://github.com/LesteOFF/celestial-skill-tree) repository.

| Command                                                                          | What it does                                                                                                                                                                                                                                                                         |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `python description_images.py <mod repo>`                                        | Redraws the headers and framed pictures in `images/description` from the mod textures and the screenshots in `<mod repo>/extras/run/screenshots`                                                                                                                                     |
| `python changelog_images.py <mod repo> <old commit> <old version> <new version>` | Draws `images/changelog`: a version header and old → new comparisons of the node frames and icons. The old textures come from `<old commit>`                                                                                                                                         |
| `python changelog_images.py screens <mod repo> <version>`                        | Draws the 2.1.7 pictures: the header, the Farmer, food star and seasoning cards from the mod textures (the bread comes from the Minecraft resources jar in `<mod repo>/build/moddev/artifacts`), and crops of the gallery and visual QA shots in `<mod repo>/extras/run/screenshots` |
| `python preview_changelog.py <version>`                                          | Puts `pages/changelog-<version>.md` in the Changelog tab of `preview.html`, and `pages/changelog-<version>-1.20.1.md` in the 1.20.1 tab when it exists, with the pictures linked locally so they show before a push                                                                  |
| `python banner.py <tree screenshot>`                                             | Dims the shot and lays `images/banner_title.png` over it                                                                                                                                                                                                                             |
| `python gallery_images.py <mod repo>`                                            | Replaces `images/gallery` with the ten captures listed in the script, after checking they all exist                                                                                                                                                                                  |
| `python editor_gif.py <frames folder> <cursor csv> <out.gif> --box L T R B`      | Draws the recorded cursor and a gold ring on each click over the editor demo frames, crops them to the box at full size and makes the GIF. The 2.1.7 GIF uses `--box 320 0 1280 720` on `extras/run/media/editor_demo`                                                               |
| `python make_gif.py <frames folder> <out.gif>`                                   | Turns a folder of PNG frames into a GIF of at most 8 MB (800 px wide, 20 fps; it drops to 15 fps, then 640 px, to fit). `--self-test` checks it                                                                                                                                      |

The pictures come from three runs in the mod repository:

| Command                                              | What it captures                                                                                                                                                                                                                                       |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `./gradlew runClient -Pgallery -Pqa=tree`            | The tree shots `extras/run/screenshots/gallery_*.png` and the banner tree `gallery_banner_tree.png`                                                                                                                                                    |
| `./gradlew runClient -Pmedia -Pshaders`              | The world scenes `extras/run/screenshots/media_*.png` and the GIF frames in `extras/run/media/<name>/`, with Iris and Complementary Reimagined (put the shader zip in `extras/run/shaderpacks` and `CLOUD_STYLE_DEFINE=0` in its `.txt` settings file) |
| `./gradlew runClient -Pmedia -Pqa=editor`            | The editor demo frames `extras/run/media/editor_demo/` and the cursor positions `extras/run/media/editor_demo_cursor.csv`; it opens the editor, never applies, and resets the default tree at the end                                                  |
| `./gradlew runClient -Pvisualqa -Pqa=sign,community` | The birth chart and shared constellation shots `extras/run/screenshots/celestialskilltree_qa_ingame_*.png`                                                                                                                                             |

The GIFs in `images/description` are `chart-zoom`, `route-confirm`, `star-shower` and `eclipse-begins`, built from the
frame folders `chart_zoom_out`, `route_confirm`, `star_shower` and `eclipse_begins`.

## Gallery

| Image                 | Title                    | Description                                                                                       |
| --------------------- | ------------------------ | ------------------------------------------------------------------------------------------------- |
| `01-star-chart.png`   | The Star Chart           | Every class is a constellation and every skill a star. The whole chart comes from the world seed. |
| `02-star-shower.png`  | Star Showers             | About once every 12 days the sky fills with falling stars.                                        |
| `03-eclipse.png`      | Eclipse                  | Monsters walk in daylight, but respecs are free until dusk.                                       |
| `04-route.png`        | Plan before you spend    | Mark a route, see its price, and watch it light up on Confirm.                                    |
| `05-constellated.png` | Constellated Monsters    | Tougher monsters that drop a Star Fragment.                                                       |
| `06-keystone.png`     | Keystones                | Strong effects with a drawback, at the outer edge of each class.                                  |
| `07-black-hole.png`   | Black Holes              | Boost the skills around them and seal the rest.                                                   |
| `08-stats-panel.png`  | Character Stats          | Every bonus from the tree, the birth sign and conditional effects in one panel.                   |
| `09-birth-chart.png`  | Birth Chart              | One of twelve signs on your first login, with a bonus that stays forever.                         |
| `10-community.png`    | The Shared Constellation | The whole server lights ten stars together.                                                       |

`python gallery_images.py <mod repo>` copies them from the captures listed under Scripts.
