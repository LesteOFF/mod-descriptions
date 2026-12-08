<p align="center"><img src="https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/header-2.1.6.png" alt="Version 2.1.6"></p>

The tree now keeps up with your modpack, and the hidden skills got a balance pass that started with player comments. Every skill icon and node frame has been redrawn, and the stats panel runs faster.

## Highlights

- New frames for minor, notable, keystone, class hub and gateway nodes.
- 135 skill icons redrawn in a more detailed pixel art style, plus 7 new ones for skills that used to share an icon.
- The stats panel costs about 40% less time per frame. In our benchmark the tree with the panel open went from 81 to 98 fps.

![Node frames in 2.1.5 and 2.1.6](https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/frames-2.1.6.png)

![Skill icons in 2.1.5 and 2.1.6](https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/icons-2.1.6.png)

## New

- The tree grows with the modpack. Each player's damage and survival skills get stronger as the monsters they kill and are hit by get stronger, starting from a floor set by the monsters the installed mods add. With the defaults, a 0.5% damage skill is worth about 4% against monsters with 500,000 health. Drawbacks and utility skills stay as they are, and skill texts keep showing the original numbers. Set `enabled` to false under `attunement` in the server config to turn it off.
- Attunement also covers the hidden skills. Their chances grow more than ordinary ones, so Vampiric Grip can reach 10% lifesteal, and their powers last longer. Powers without a cooldown are held back: Stigma of Flesh heals once every 4 seconds, and Stigma of Metabolism works once every 10 seconds and starts as a small meal, so the two now work together.
- `/celestialskilltree inspect` shows the player's attunement.
- New admin commands, under `/celestialskilltree` or its `/celestial` shortcut. Where a command takes `grant_cost`, it also gives the player the points it spends.
  - `player <targets> node unlock all [grant_cost]` learns every skill the player can reach, every rank included. It keeps the normal rules: where skills exclude each other it takes the first by id, and hidden skills only count once revealed, so run `player <targets> reveal all` before it to include them.
  - `player <targets> node unlock <node> path [grant_cost]` learns a skill along with the cheapest path to it.
  - `player <targets> node unlock random <count> [grant_cost]` learns up to 200 random skills the player is allowed to take. Without `grant_cost` it only picks skills the player can pay for.
  - `player <targets> points set max` sets the player's points so their total matches the server's point limit.
  - `player <targets> sign set random` gives each player a random birth sign.
  - `world community set|add all <xp>` sets or adds XP for every community star at once.
  - `validate fix` repairs online players whose point totals don't add up.
  - `inspect export` saves the points, skills, sign and discoveries of every online player to a CSV file in `<world>/celestialskilltree/`.
- Skills and stats that borrowed the halo or crystal icon have their own now: Zenith, Sun Spirit's Blessing, Crowned, Starlit Plating, Aureal Flow, and the Forbidden Arcanus aureal regeneration, Curios ring and Curios charm rows in the stats panel. Headless Fury uses the Cornered icon.

## Changed

- Nine hidden skills are stronger: Vampiric Grip, Lyra's Song, Mark of Nihility, Mark of Desire, Mark of Chaos, Yeti Pelt, Phantom Guard, Captain's Flourish and Shipbreaker Survivor.
- The minor, notable, keystone, class hub and gateway frames are new, and the black hole, focus ring, rank pip, portal link and glow ring textures were redrawn to match. Frames are drawn at a higher resolution and line up with the screen's pixel grid, so their edges stay sharp at any zoom.
- 135 skill icons were redrawn, including every class hub, keystone and spell school icon. All icons now come from one texture atlas, which makes the tree cheaper to draw.
- Icons grow with the frame in smaller steps. At some zoom levels an icon used to drop to half the size of its frame; now it fills the frame.
- Icons stay visible when you zoom far out. Below their real size they're drawn smoothed, so they don't break into stray pixels.
- When the tree opens on the whole constellation, it no longer starts zoomed out past 0.4, so the nodes stay readable.
- The stats panel sends its text to the GPU in one batch per frame. It used to send each line separately.
- Falling stars cost less to draw and to send. Their trail follows the Particles setting (three sparks per tick on All, one on Decreased, none on Minimal) and stops beyond 128 blocks, while the streak still shows on every setting. The server sends a star's position once a second instead of every tick, and the client moves it in between. Landing sparks only go to players within 128 blocks.
- Sky and tree animations ease in and out instead of starting and stopping at full speed: the sky darkening during eclipses and star showers, the moon fading in, the corona opening, the sparks when a route is confirmed and the sky tabs opening.
- The tree resets the GUI colour and blending before it draws its lines and icons. A mod that leaves the colour changed can no longer tint the tree or hide it.
- The admin commands are grouped under six names: `open`, `validate`, `inspect`, `player`, `world` and `regenerate`. Everything that changes players now starts with `player <targets>`, and every node command accepts several players.

Scripts and command blocks that use the old names need updating:

| Before                                              | Now                                                                                           |
| --------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `audit <player> [lines]`                            | `inspect <player> [lines]` shows the audit log too                                            |
| `integrations`                                      | `validate` lists the integrations too                                                         |
| `points add\|set <targets> ...`                     | `player <targets> points add\|set ...`                                                        |
| `unlock\|refund\|toggle <player> <node>`            | `player <targets> node unlock\|refund\|toggle <node>`                                         |
| `reset <targets>`                                   | `player <targets> reset`                                                                      |
| `cooldowns clear <targets>`                         | `player <targets> reset cooldowns`                                                            |
| `discoveries clear <targets>`                       | `player <targets> reset discoveries` (`reset all` clears the tree, cooldowns and discoveries) |
| `discoveries reveal <targets> <key>`                | `player <targets> reveal <key>`                                                               |
| `sign set\|reroll <targets>`, `extrasign <targets>` | `player <targets> sign set\|reroll\|extra`                                                    |
| `eclipse start`, `shower start`                     | `world eclipse`, `world shower`                                                               |
| `eclipse stop`, `shower stop`                       | `world stop`                                                                                  |
| `star <player>`, `constellate`                      | `world star <player>`, `world constellated`                                                   |
| `community set\|add`                                | `world community set\|add`                                                                    |

## Fixed

- The eclipse no longer shows two suns. The moon used to slide in from the side with its corona already lit, while the sun was still visible next to it. Now the moon fades in over the sun, and the corona opens once the sun is covered.
- `/kill` and the void now kill a player whose Shipbreaker Survivor is ready.
- Milk and other drinks that don't feed no longer trigger skills that work when you eat, such as Stigma of Flesh.
- When the server has no valid skill tree, the tree screen shows a message asking an operator to run `/celestialskilltree validate`, and the message stays in place of "Loading the skill tree…". It used to flash for a moment while the screen kept saying it was loading.
- The tree screen asks the server again every 2 seconds while it loads, so a lost request can't leave it stuck.
- Stigma of Inertia uses the Stone Cage effect from L2Complements, so it now joins the tree only when that mod is installed. Without it, a modpack could end up with no tree at all.
- A mod update that renames or removes an attribute or effect no longer leaves the server without a tree. One unknown id used to stop the whole tree from loading, which already happened on 1.20.1 with Malum, Forbidden Arcanus and Ice and Fire. Now a skill that needs something the installed mod doesn't register is left out with a warning in the log, and the rest of the tree loads.
- Relic experience from Relics 0.12 shares XP with the player again. Relics moved its experience event, so the integration switched itself off at startup. Older Relics versions still work.

---

<p align="center"><b>Spoiler: version 3.0</b></p>

<p align="center"><img src="https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/spoiler-3.0-1p.gif" alt="Spoiler of version 3.0, first person" width="400"> <img src="https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/spoiler-3.0-3p.gif" alt="Spoiler of version 3.0, third person" width="400"></p>
