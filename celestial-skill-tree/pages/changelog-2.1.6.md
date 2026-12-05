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
- Skills and stats that borrowed the halo or crystal icon have their own now: Zenith, Sun Spirit's Blessing, Crowned, Starlit Plating, Aureal Flow, and the Forbidden Arcanus aureal regeneration, Curios ring and Curios charm rows in the stats panel. Headless Fury uses the Cornered icon.

## Changed

- Nine hidden skills are stronger: Vampiric Grip, Lyra's Song, Mark of Nihility, Mark of Desire, Mark of Chaos, Yeti Pelt, Phantom Guard, Captain's Flourish and Shipbreaker Survivor.
- The minor, notable, keystone, class hub and gateway frames are new, and the black hole, focus ring, rank pip, portal link and glow ring textures were redrawn to match. Frames are drawn at a higher resolution and line up with the screen's pixel grid, so their edges stay sharp at any zoom.
- 135 skill icons were redrawn, including every class hub, keystone and spell school icon. All icons now come from one texture atlas, which makes the tree cheaper to draw.
- Icons grow with the frame in smaller steps. At some zoom levels an icon used to drop to half the size of its frame; now it fills the frame.
- Icons stay visible when you zoom far out. Below their real size they're drawn smoothed, so they don't break into stray pixels.
- When the tree opens on the whole constellation, it no longer starts zoomed out past 0.4, so the nodes stay readable.
- The stats panel sends its text to the GPU in one batch per frame. It used to send each line separately.

## Fixed

- `/kill` and the void now kill a player whose Shipbreaker Survivor is ready.
- Milk and other drinks that don't feed no longer trigger skills that work when you eat, such as Stigma of Flesh.
