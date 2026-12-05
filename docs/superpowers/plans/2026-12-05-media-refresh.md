# Media Refresh Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Recapture the Celestial Skill Tree page media with the new icons: a 10-shot gallery led by the star chart and
followed by in-world scenes, refreshed description pictures, and four short GIFs.

**Architecture:** A new `MediaQa` script in the mod's dev harness (`-Pmedia`) builds a normal-terrain world, stages each
scene with commands and camera moves, and writes stills plus PNG frame sequences. Iris and Complementary Reimagined
load only in that run (`-Pshaders`). Python scripts in `mod-descriptions/celestial-skill-tree/scripts` turn frames
into GIFs and stills into the page pictures.

**Tech Stack:** NeoForge 1.21.1 dev harness (Java 21), Iris + Sodium for NeoForge 1.21.1 from the Modrinth maven,
Python 3 with Pillow 13, ffmpeg.

**Spec:** `mod-descriptions/docs/superpowers/specs/2026-12-05-media-refresh-design.md`

## Global Constraints

- Never run `git add`, `commit`, `checkout` or merge: each task ends by listing its files for the user's migration
  script instead of committing.
- No comments in code; clean code; reuse `QaScript`, `QaCategory`, `InWorldQa` and `TreeScreenQa` patterns.
- Shader and media code live only in `src/devHarness` and `build.gradle` run config; the mod jar does not change.
- GIFs: about 800 px wide, at most 5 s, at most 8 MB each.
- Gallery file names keep the `NN-name.png` pattern; the pages link `raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/...`.
- Page text changes only where a picture changes what it says.
- Reply to the user in Brazilian Portuguese; page text stays in English.

## Review Focus

- The game window is smaller than 1920×1080 or scaled by Windows: captures must use the render target size, not the
  window size, and GIF scaling must keep the aspect ratio.
- A scene event never happens (falling star lands out of view, eclipse not active): the step must time out with a
  clear `ABORTED` line instead of capturing an empty sky.
- Shaders hide the mod's sky: the spike result decides per scene; scenes marked plain must run with shaders off.
- A frame sequence left from an earlier run: the recorder must clear its folder before writing, or the GIF mixes runs.
- A GIF over 8 MB: `make_gif.py` must lower fps, then width, until it fits, and fail loudly if it cannot.

---

### Task 1: Shader spike

**Files:**
- Modify: `celestial-skill-tree/build.gradle` (client run: `-Pshaders` adds Iris and Sodium as `devHarnessRuntimeOnly`
  from `maven.modrinth`, `-Pmedia` sets `celestialskilltree.media`)
- Create: `celestial-skill-tree/run/shaderpacks/` content downloaded at run time, never committed (`run/` is ignored)

- [ ] **Step 1:** Add the Modrinth maven and the two runtime dependencies behind `project.hasProperty('shaders')`;
  pick the newest Iris and Sodium builds for NeoForge 1.21.1.
- [ ] **Step 2:** Download Complementary Reimagined into `run/shaderpacks` and write `run/config/iris.properties`
  with `enableShaders=true` and `shaderPack=<zip name>`.
- [ ] **Step 3:** Run `./gradlew runClient -Pvisualqa -Pgallery -Pqa=sky -Pshaders` and look at
  `run/screenshots/gallery_eclipse_sky.png` and `gallery_falling_stars.png`.
  Expected: the moon covers the sun and falling-star trails are visible. Record per scene `shaders` or `plain` in the
  spec's Decisions section.
- [ ] **Step 4:** List changed files for the user.

### Task 2: Frame recorder and GIF builder

**Files:**
- Create: `celestial-skill-tree/src/devHarness/java/dev/lesteoff/celestialskilltree/client/FrameRecorder.java`
- Create: `mod-descriptions/celestial-skill-tree/scripts/make_gif.py`

**Interfaces:**
- Produces: `FrameRecorder.start(String name, int frames, int every)` writes `run/media/<name>/frame_NNNN.png` from the
  main render target on `RenderFrameEvent.Post`, clearing the folder first; `FrameRecorder.done(): boolean`.
- Produces: `python make_gif.py <frames dir> <out.gif> [--width 800] [--fps 20] [--max-mb 8]`.

- [ ] **Step 1:** Write `make_gif.py` with a `--self-test` flag that draws 60 Pillow frames into a temp folder,
  builds the GIF and asserts: frame count 60 at 20 fps, width 800, size under the budget.
- [ ] **Step 2:** Run `python make_gif.py --self-test`. Expected: FAIL (not implemented).
- [ ] **Step 3:** Implement with ffmpeg `palettegen`/`paletteuse` (`stats_mode=diff`, `dither=bayer`); on oversize,
  retry at 15 fps then at 640 px, then exit non-zero naming the size.
- [ ] **Step 4:** Run the self-test. Expected: PASS.
- [ ] **Step 5:** Implement `FrameRecorder` with `Screenshot.takeScreenshot(renderTarget)` into `NativeImage.writeToFile`.
- [ ] **Step 6:** Verify inside Task 3's first run that `run/media/<name>` holds exactly `frames` files.
- [ ] **Step 7:** List changed files for the user.

### Task 3: Media scenes in the world

**Files:**
- Create: `celestial-skill-tree/src/devHarness/java/dev/lesteoff/celestialskilltree/client/MediaQa.java`
- Modify: `VisualQa.java` (start `MediaQa` when `celestialskilltree.media` is set, like the gallery branch)
- Modify: `InWorldQa.java` (expose world creation with a preset and seed instead of the fixed flat world)

**Interfaces:**
- Consumes: `QaScript`, `InWorldQa.enterWorld()`, `FrameRecorder` (Task 2).
- Produces: stills `run/screenshots/media_<scene>.png` and frames `run/media/<gif>/`:
  `media_star_shower`, `media_eclipse_village`, `media_falling_star`, `media_constellated`;
  GIF folders `falling_star`, `eclipse_begins`.

- [ ] **Step 1:** World: `WorldPresets.NORMAL`, a fixed `MEDIA_SEED`, difficulty normal, creative player, `doDaylightCycle`
  and `doMobSpawning` false; HUD hidden; 1920×1080 render target.
- [ ] **Step 2:** One `QaScript` step chain per scene: teleport, time, weather, camera (`tp @s x y z yaw pitch`),
  trigger (`celestialskilltree world shower|eclipse|star @s|constellated`), wait for `skyEvent()` or the entity, then
  capture or record. Each wait uses a timeout so a missing event aborts with its scene name.
- [ ] **Step 3:** Village: find the nearest `minecraft:village_plains` on the integrated server and stage the eclipse
  with three zombies summoned in the street.
- [ ] **Step 4:** Run `./gradlew runClient -Pmedia -Pshaders`. Expected: report `RESULT: PASSED`, four stills, two frame
  folders.
- [ ] **Step 5:** List changed files for the user.

### Task 4: Star chart GIFs and gallery stills

**Files:**
- Modify: `MediaQa.java`

**Interfaces:**
- Consumes: `TreeScreenQa` (`fit`, `setup`, route helpers already used by `VisualQa`), `FrameRecorder`.
- Produces: GIF folders `chart_zoom_out`, `route_confirm`; stills reuse the existing `gallery_*` tree shots.

- [ ] **Step 1:** `chart_zoom_out`: open the chart on the starting star and step the zoom down to the fit level over
  80 frames while recording.
- [ ] **Step 2:** `route_confirm`: mark a three-node route to a keystone, record, press Confirm, keep recording until
  the nodes light.
- [ ] **Step 3:** Run `./gradlew runClient -Pmedia -Pqa=tree`. Expected: both folders filled and the tree shots written.
  Gallery 10 (shared constellation) comes from `./gradlew runClient -Pvisualqa -Pqa=community`
  (`celestialskilltree_qa_ingame_community_lit_1280x720.png`).
- [ ] **Step 4:** List changed files for the user.

### Task 5: Build the page pictures

**Files:**
- Modify: `mod-descriptions/celestial-skill-tree/scripts/description_images.py` (read the new captures)
- Create: `images/description/{chart-zoom,route-confirm,falling-star,eclipse-begins}.gif`
- Replace: `images/gallery/*.png` with the 10 scenes of the spec, `images/banner.png`, framed description PNGs

- [ ] **Step 1:** Run `make_gif.py` for the four folders. Expected: four GIFs inside the budget.
- [ ] **Step 2:** Run `description_images.py <mod repo>` and `banner.py`. Expected: framed pictures show the new frames.
- [ ] **Step 3:** Show every new picture to the user and wait for approval; redo scenes they reject.

### Task 6: Update the pages

**Files:**
- Modify: `pages/description.md`, `pages/modrinth-description.md`, `pages/gallery.md`, `README.md` (gallery table)

- [ ] **Step 1:** Embed the four GIFs in the star chart, strange stars and living sky sections with alt text.
- [ ] **Step 2:** Rewrite `gallery.md` and the README table for the new 10 shots; drop Legendary Tabs and JEI.
- [ ] **Step 3:** Open `preview.html` and check every link resolves locally.
- [ ] **Step 4:** List changed files for the user.
