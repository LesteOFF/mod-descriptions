# Celestial Skill Tree media refresh

## Intent

The CurseForge and Modrinth pages still show the old node frames and icons, and most pictures are flat interface
screenshots. The page should catch the eye the way Punchy Moves does: the mod happening in the world, short GIFs
of one motion each, the interface only as support. The star chart stays the first picture.

## Goals

- Gallery of 10 static PNGs, the star chart first, then in-world scenes.
- Description pictures redrawn with the new frames and icons, plus four short GIFs.
- Everything reproducible from the mod repository with one Gradle run and the existing scripts.

## Non-goals

- No new text sections in the description. Existing sections keep their wording unless a picture changes what
  they say.
- GIFs are not uploaded to CurseForge or Modrinth: they live in this repository and the description links them
  from `raw.githubusercontent.com`, like the PNGs.
- No changes to the mod jar. Shaders and capture code live only in the dev harness.

## Anti-goals

- GIFs heavy enough to stall the page (over about 8 MB) or longer than about 5 seconds.
- Shots where shaders hide the mod's own sky (eclipse, falling stars).

## Scenes

Gallery (`images/gallery/`, PNG):

| # | Scene |
|---|---|
| 01 | Star chart with the new icons |
| 02 | Star shower over an open landscape at night |
| 03 | Eclipse over a village, zombies walking in daylight |
| 04 | Falling star coming down near the player |
| 05 | Constellated monster, close |
| 06 | Keystone with its tooltip |
| 07 | Black hole and astral gate |
| 08 | Stats panel |
| 09 | Birth chart |
| 10 | Shared constellation |

The Legendary Tabs and JEI shots leave the gallery.

Description GIFs (`images/description/`, about 800 px wide, at most 5 s):

- Star chart: the chart opens and zooms out to the whole constellation.
- Keystones: a route is marked and lights up on Confirm.
- Living sky: a falling star comes down; an eclipse begins.

The existing framed description pictures (star chart, classes, keystones, strange stars, living sky, birth signs,
community) and the banner are redrawn from fresh captures.

## Approaches considered

1. Record the game window with ffmpeg while a script plays. Simple, but window borders, sync and dropped frames.
2. The harness saves each frame itself and ffmpeg only builds the GIF. Chosen: frame exact, no window chrome,
   reproducible.
3. Manual capture in the user's own world. Prettiest but not reproducible and needs the user for every redo.

## Decisions

- A new scripted scene runner in the dev harness, on a `-Pmedia` flag, teleports, sets time and weather, places the
  camera, triggers the event and captures stills or frame sequences.
- Iris with Complementary Reimagined, on a `-Pshaders` flag, runtime only in the dev harness. A spike first checks that
  the eclipse and falling stars still draw under the shader; scenes where they don't are shot without it.
- Spike result (2026-12-05): with Iris 1.8.14-beta.1, Sodium 0.8.13 and Complementary Reimagined r5.10.1 the
  mod's eclipse and falling-star trails both draw, so every scene uses shaders. The shader's clouds cover the sky,
  so media scenes turn clouds off. Sodium and Iris go in `run/mods` (synced by Gradle), not on the classpath,
  because their nested API jars only load from the mods folder.
- A fixed world seed; scene locations are picked by Claude.
- A script in `scripts/` turns frame folders into GIFs with an ffmpeg palette.
- The user reviews the shots before the pages change.

## Left to the builder

- Exact coordinates, camera angles and timings of each scene.
- Frame rate and dithering of the GIFs inside the size budget.
- Which existing harness steps to reuse for the interface shots.
