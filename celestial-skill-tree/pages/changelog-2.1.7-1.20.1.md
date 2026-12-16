<p align="center"><img src="https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/header-2.1.7.png" alt="Version 2.1.7"></p>

This is the Forge 1.20.1 release of 2.1.7, with the same content as the NeoForge 1.21.1 one, except for the mods under Fixed. The tree has a seventh sector, the Farmer, for players who farm, breed animals, fish and cook. Food a Farmer cooks can come out with stars of quality and with seasonings that give an effect to whoever eats it. Server owners get an in-game editor for the whole tree, and the tree screen is easier to read.

## Highlights

- The Farmer sector: 17 themes, 30 notables and 6 keystones, with 62 new icons.
- Cooked food with 1 to 3 stars and up to 3 seasonings, shown in a new food tooltip.
- 11 seasonings, each with a stronger second rank, and two skills that make seasonings last longer.
- A new shape for the tree: each sector climbs through 3 to 5 arcs, and a black hole is the gate to the next arc.
- Strong minor skills, a new kind of skill between a minor and a notable, with a gold square frame.
- An in-game tree editor: the server owner can change every skill of the tree without touching JSON.
- The tree screen shows the way to any skill, and a class list shows how far you are in each class.

![The new shape of the tree, with its arcs](https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/tree-shape-2.1.7.png)

## The tree editor

The server owner can now build and change the tree inside the game. Run `/celestialskilltree editor`, open the tree with its usual key, and you are in the editor: every skill is visible, nothing costs points, and nothing changes for the players until you press Apply. The first time, it asks whether to start from the tree the world already has or from an empty sky, and a short tour shows where everything is.

<p align="center"><img src="https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/editor-2.1.7.gif" alt="Selecting a skill, dragging it, creating a new one and giving it +2 hearts in the editor"></p>

In the clip: click a skill to open its panel, drag it to a new place, right-click empty space to create a skill, give it a ready-made effect, and Apply when you are done.

- Move skills by dragging them (Shift snaps to a grid of 10), join two skills with the link tool, and bend a path by dragging its two handles. A path can also be hidden from players and still count.
- Right-click empty space to create an empty skill, a skill that already has an effect, a keystone, a black hole, a starting node or a new class, linked to the nearest skill.
- Select many skills with Ctrl+click, a box drag or Ctrl+A, then move them together or change them all at once from the right-click menu. Ctrl+C and Ctrl+V copy and paste them, also as a mirror that counts as the same skill as the original.
- The panel on the right reads like sentences: name and description, kind, cost and levels, icon, class, what the skill does and its rules. Any skill can use any frame, in any color, at half to three times its size.
- Adding an effect starts with ready-made ones such as "+2 hearts", "+10% speed" or "more chance of food with a star". Every list can be searched and says what each option does in one line, and attributes are grouped into defense, attack, work and movement.
- Rules say what a skill needs, which skills it excludes, when it shows up and how it looks, each picked from a list and shown as a sentence.
- "Player tooltip" shows the skill as players will see it, and "Mark as bought" lets you try a build without spending points.
- Ctrl+Z and Ctrl+Y undo and redo. Apply checks the whole tree first: if something is wrong, nothing is saved and a report lists the problems, some with a button that fixes them. Players get their points back for skills that left, and the last 10 trees are kept in `config/celestialskilltree/tree_backups/`.
- Images and loose texts can sit behind the skills, and "Open the tree here" chooses where the tree opens for players. F1 lists every shortcut, and only one person edits at a time.

![The skill panel of the editor](https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/editor-2.1.7.png)

![Ready-made effects and the list of rules](https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/editor-menus-2.1.7.png)

The tree you apply is saved in `config/celestialskilltree/tree/`, like a quest book in a quest mod. New worlds use it, a modpack ships it by copying that folder, and older worlds switch to it with `/celestialskilltree tree use_default`. `/celestialskilltree tree reset` removes it, and each world draws its own tree again.

## The tree screen

- Point the mouse at a skill you don't have yet, and the cheapest way to it from the skills you own lights up in gold. Shift+click marks that whole way at once. The same hover draws white lines to the skills it unlocks next.
- Without hovering, the lines tell you where you can go: amber for what you already learned, gold from your skills to a skill you can learn right now, dark for everything else.
- A locked skill's tooltip says what is missing, such as "Learn Bastion first" or "Spend 10 points in Guardian first".
- A new button on the left opens a list of the classes, each with a bar of how many of its skills you learned. Click a class to fly there.
- The help (H) explains every color, mark and line on the tree.

![The gold way to a locked keystone](https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/tree-paths-2.1.7.png)

![The class list](https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/class-list-2.1.7.png)

## The Farmer

The seventh sector is for players who farm, breed animals, fish and cook. Its skills make crops drop more and grow around you when you harvest, give experience for harvesting, breeding, fishing and cooking, and give twins when you breed animals. A harvest also counts when a mod such as Harvest with Ease, RightClickHarvest or Quark picks a ripe crop with a right click and replants it, or when the crop picks itself, like Farmer's Delight tomatoes and Farm & Charm strawberries. A slice of cake or pie eaten from the block counts as a meal.

![Farmer themes and keystones](https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/colonist-2.1.7.png)

- Themes: Bountiful Fields, Quickening Hands, Sun and Soil and Orchard Keeper for the fields; Herd Keeper, Animal Bond, Stable Hand and Shepherd's Crook for the herd; Patient Line, Deep Waters, Sea Bounty and Rod and Reel for fishing; Home Cook, Spice Rack, Well Fed, Baker's Oven and Field Rations for the kitchen.
- Keystones:
  - Grand Chef: food you cook gets stars much more often and takes one more seasoning, but you deal 10% less damage.
  - Everbloom: every harvest grows the crops within 5 blocks, but you attack 10% slower.
  - Herd Lord: animals you breed have a 25% chance of twins, but you move 5% slower.
  - Land Bound and Sea Bound exclude each other: one favours harvests, the other fishing, and each makes the other activity worse.
  - Fertile Core is the sector's black hole.

### Food with stars

Food a Farmer takes out of a crafting table, furnace, smoker or another mod's cooking station can come out Homemade (1 star), Well-made (2) or Masterwork (3). The Culinary Quality stat sets the chance of the first star, and each further star has half the previous chance. The stars stay on the item, so anyone can eat it; food bought from villagers comes out plain.

![Food with one, two and three stars](https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/food-2.1.7.png)

### Seasonings

Each seasoning skill adds its effect to the food you cook, up to 2 per dish (3 with Grand Chef). Stars make seasonings last longer: 1.5 times at 2 stars, twice at 3.

![The eleven seasonings](https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/seasonings-2.1.7.png)

| Seasoning | Effect | Food |
| --- | --- | --- |
| Spicy | Strength I, 30s | any |
| Comforting | Regeneration I, 10s | any |
| Hearty | Absorption I, 30s | any |
| Warming | Fire Resistance, 30s | any |
| Nourishing | Nourishment, 60s (Farmer's Delight) | any |
| Refreshing | Water Breathing, 30s | cooked fish |
| Light | Speed I, 45s | fruit, vegetables and berries |
| Sweet | Haste I, 30s | cookies, pies, candy and honey |
| Bright | Night Vision, 60s | carrots and golden food |
| Smoked | Resistance I, 20s | cooked meat |
| Feathered | Slow Falling, 15s | chicken, eggs and pumpkin pie |

- Every seasoning skill has a second rank. At rank 2 an effect with levels goes up one level and lasts two thirds as long (Spicy goes from Strength I for 30s to Strength II for 20s); effects without levels last twice as long. The tooltip shows both ranks.
- Seasoning Duration, a new stat, makes the seasonings in your food last longer. Slow Simmer gives 15% per rank (3 ranks) and Preserves 25%, so with both, Strength II from Spicy lasts 34s.
- Food follows the modpack like the rest of the tree. The extra health from stars grows with the eater's survival attunement, and seasonings grow like hidden skill powers: they last up to 1.5 times as long, Strength gains levels with the eater's damage and Absorption with their survival, up to level 10. The tooltip keeps the base numbers.
- The food tooltip shows the stars and a small icon per seasoning. Hold Shift for the extra health and hunger and each seasoning's effect and time, or turn on `detailedTooltips` in the client config.

### With other mods

- Starcatcher replaces Patient Wait with Steady Line and Patient Angler.
- Stardew Fishing replaces Patient Wait with Reel Master, which gives more experience per catch for the minigame.
- Aquaculture replaces Tide Reader with Aquaculturist, which gives luck while holding a fishing rod.
- Mystical Agriculture adds Essence Harvest.
- Farmer's Delight replaces Steady Hand with Pot Master and adds the Nourishing seasoning.
- Spice of Life: Carrot Edition replaces Full Belly with Varied Palate.
- With Quality Food, the Farmer leaves food quality to Quality Food: its cooking quality skills give luck instead, Grand Chef becomes Lucky Chef, and seasonings still go on the food.

## Strong minor skills

Strong minors are a new kind of skill, between a minor and a notable. They have a gold square frame, and the tooltip calls them Strong Minor.

![The four frames from minor to keystone, and five strong minor skills](https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/strong-minors-2.1.7.png)

- Notables that only raise stats are now strong minors. That covers 49 skills without counting the ones other mods add: 44 from 2.1.6 and 5 of the new Farmer.
- The 44 from 2.1.6 keep their numbers, ranks and price. Gatekeeper still gives 2 hearts plus 4% max health, and Crossbow Drill 10% Crossbow Damage.
- The round purple frame is now for notables that do more than raise a stat, such as giving an effect when you block.
- They sit along the arcs, so you pass through them on the way to a notable or a black hole.
- The `notable` cost in the server config also sets the price of strong minors.
- For datapacks: a notable with only attribute effects becomes a strong minor by itself, unless it is a black hole, stays hidden until something reveals it or can be switched on and off. `"kind": "notable"` keeps the old frame, and `"kind": "major"` forces the new one.

## New

- New stats: Culinary Quality, Twins, Seasoning Slots and Seasoning Duration.
- A `colonist` section in the server config: `qualityStep`, and `heal`, `food` and `seasoningDuration` for each number of stars.
- A smaller tree per world: `/celestialskilltree tree rings <4-6>` sets how many orbits each sector has (the inner ring counts), and `/celestialskilltree tree size <skills>` sets the most skills per sector. The server config has a default for both (`tree.rings` and `tree.sizePerSector`, 0 means no limit). A size keeps the orbits and makes them shorter, so every orbit still closes; a sector drops an orbit only when even the shortest ones do not fit. Strong minors leave first, starting with those that repeat a stat, then notables of themes that still have another one. Black holes, keystones and the last notable of each theme stay when they fit, and the command lists what left. `reset` goes back to the config, and players get their points back for skills that left.
- A chat message when a new tree gives points back: "The skill tree changed: N point(s) came back to you".
- For datapacks: a file at the same path with `"disabled": true` switches off a class, theme or keystone that another pack (or the mod) adds.
- For datapacks: `data/celestialskilltree/skill_layout/main.json` places skills by hand, with pinned positions, extra paths, removed paths and loose skills, applied on top of the drawn tree. A pin for a skill not in the tree is ignored with a warning.
- For datapacks: `"tier"` (1 to 3) on a notable chooses its arc, and a class may add a `"gate"` block (name, icon, effects) for the gates the tree adds.
- For datapacks: the `seasoning` effect, the `on_harvest`, `on_fish`, `on_breed` and `on_cook` triggers, the `grow_area` and `grant_experience` actions, the `food_level_at_least` condition, and `unless_mod`, which removes a theme, skill or entry when any of the listed mods is installed.

## Changed

- The generated tree has a new shape. The hubs sit close to the middle, inside a short inner ring that joins every sector and has no gate. Each sector then climbs through 3 to 5 arcs, bridged to the next sector on every arc, and every sector has the same number of arcs of the same length, so the tree is round. Between two arcs there is one gate: a black hole just above the arc, between two notables with two minors between them. Learn one or both before the gate, because the one you leave behind is sealed. Each theme with a notable gets a moon, a short branch that ends in that notable and always grows outward. Keystones sit in rows past the last arc, and each sector has at most one portal, on its middle arc.

![A black hole gate between two arcs](https://raw.githubusercontent.com/LesteOFF/mod-descriptions/main/celestial-skill-tree/images/changelog/gate-2.1.7.png)

- Two notables or strong minors always have at least two minors between them. Arcs grow to fit every notable, so a sector can hold up to 170 skills (`nodes_per_class` and a class's `nodes` go up to 170).
- With an odd number of sectors, one sector has no portal instead of two and reaches the others through its bridges.
- A sector needs one gate per climb but has one black hole of its own, so the tree adds the others. They only boost their neighbours, unless the class gives them effects with a `"gate"` block.
- A black hole seals and boosts only its neighbours on the arc, never the stair above it. A black hole without arc links, as in a hand-made tree from a datapack, keeps the old rule.
- The Angler and Essence Tender themes moved from the Artificer to the Farmer.
- The arrows between two linked portals show when you select either portal, learned or not.
- When a world draws its tree again, the sides of a gate stay notables, and old skills saved there or next to them move instead.
- A route you click never crosses a black hole from one side to the other, since that side would be sealed.
- When the whole tree fits on the screen, the common skills shrink a little so the paths between them show. Their icons stay, and nothing changes once you zoom in.
- Learned ranks show as amber pips, the color of learned skills, and gold now only marks what you can learn.
- Existing worlds draw the tree again once. Skills you can still reach stay, and the rest give their points back.

## Fixed

- Tetra tools now get Mining Speed and Tool Preservation, and the tooltip shows both. The bonus follows the heads on the tool: a pickaxe head mines stone faster but does nothing for dirt.
- A Tetra weapon now counts as light or heavy depending on its parts. Heavy blades, spears, tridents, axes, adzes and hammers are heavy, and Tetra's other blades are light.
- Silent Gear tools now get Mining Speed and Tool Preservation. The tooltip already listed these bonuses on most of them, but they had no effect. Swords, katanas and machetes count as light weapons, and axes, spears and tridents as heavy ones.
- Sledge hammers, scythes and javelins from Tinkers' Construct count as heavy weapons, and the melting pan gets the mining bonuses.
- Bows and crossbows from Tetra, Silent Gear and Tinkers' Construct now work with the skills that ask for a bow or a crossbow.
- Shears and other items that had a tree bonus without showing it now list it in the tooltip.

## Coming later

- Other tree shapes are on the way, for players who liked the old one better.
- Choosing which seasonings go on your food will get easier in a later version.
