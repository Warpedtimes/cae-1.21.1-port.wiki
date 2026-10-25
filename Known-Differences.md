# Known differences

[Home](Home) | [Changes from 1.18.2](Changes-from-1.18.2) | [Thermal to Mekanism](Thermal-to-Mekanism) | [Removed and Remapped](Removed-and-Remapped)

This is the honest list of what is **not** like the original 1.18.2 pack. Nothing here blocks the quests.
In testing, every quest item can be made, except two that are unobtainable by design (`avaritia:zyzzium_ingot` and
`minecraft:barrier`). Most of what this page used to list has been ported back from 1.18.2; what is left is below.

## Kept on purpose

- **Mekanism instead of Thermal's machines.** About 100 quest rewards were Thermal Cycle Augments, which only fit
  Thermal's machines. They are Mekanism Speed Upgrades now, and one Mekanism machine takes at most 8. The smithing table
  makes Mekanism's tier installers where it made Thermal's upgrade augments. See [Thermal to Mekanism](Thermal-to-Mekanism).
- **Create: Metallurgy instead of the Tinkers smeltery.** Heat comes from blaze burners, and melting times follow
  Metallurgy. See [Tinkers to Metallurgy](Tinkers-to-Metallurgy).
- **Biomes are different.** Different mods make up the overworld. See [Worldgen and Structures](Worldgen-and-Structures).
- **Blocks look as their 1.21.1 mods draw them.** Several mods repainted blocks between 1.18.2 and 1.21.1 (Create's
  tanks and pipes, connected glass, Ars Nouveau's sourcestone, the mossy blocks and others). Blocks that still exist keep
  the new look. Only blocks of mods that are gone were brought back with their 1.18.2 look, so the original structures
  have no holes.

## Machines and devices

- **Thermal's devices** (Arboreal Extractor, Igneous Extruder, Aquatic Entangler, Hive Hopper, Batch Composter,
  Decoctive Diffuser, Nullifier, Vacuumulator, Phyto-Soil Infuser and Tinker's Workbench) are the pack's own blocks and
  work as in Thermal 1.18.2: augments, redstone control, filters, progress bars and gauges, and the same speeds. Not
  there: the owner lock tab, the Decoctive Diffuser's particles, and the RS Control and Side Config augments.
- **Arboreal Extractor.** Leaves you place yourself don't count as a tree, as in Thermal. (1.1.0's version counted them.)
- **Phytogro** is crafted with compost and gunpowder where Thermal used apatite and niter, which the original pack
  removed.
- **Explosives.** The TNT minecarts are vanilla TNT minecarts that carry the Thermal effect, and dispensers don't place
  them. A grenade flies like a snowball, so one that hits a blaze does 3 damage. Signal air (Redstone TNT) shows a
  selection outline.
- **Create boilers** are heated by the Compressed Creativity heater again. A PneumaticCraft Heat Pipe under a tank still
  works too, so boilers built in 1.1.0 stay hot.

## Items and materials

- **Silver and nickel ore** are pack blocks with Thermal's look, drops and worldgen numbers, because Thermal has no
  1.21.1 version. Chunks made before 1.1.0 get them the first time they load.
- **Steel** comes from three mods (Mekanism, Alloyed and Create: Metallurgy). Almost Unified merges them: recipes and
  loot give Mekanism's steel and the other two are hidden.
- **Rose gold, cinnabar, niter and apatite** are gone. The original pack hid or removed them anyway.
- **Blood Slime Ball.** Blood comes from rotten flesh in a heated Create mixer instead of the Tinkers smeltery, and
  compacting turns it into a ball. The blood slime islands are back in the Nether with CAE Tools.
- **Molten diamond** is a fluid added by the pack, because Metallurgy has none.

## AE2 seeds and Ars Nouveau

- **AE2 crystal seeds** are pack items. They grow, change look and show their progress as in AE2 1.18.
- **Ars Nouveau armour.** Ars Nouveau 5 has one armour set that is upgraded in tiers, not three sets. The two upgrades
  take 6 Blaze Fiber and 6 End Fiber, so a full set costs the same 24 fibres as in 1.18.2.

## World

- **Structure blocks** look like the original's, collision included. Chipped's old variants are the identical blocks of
  today's Chipped, connected textures included. The blocks of mods that are gone (Dave's Building Extended, Dustrial
  Decor, old Create Deco, Infernal Expansion, Spirit, Oh The Biomes You'll Go, Tinkers' clear glass and tanks and
  others) are back under their old names, with their old textures, shapes and recipes. Still different:
  - Create 6 draws the fluid valve's pointer and the rope pulley's coil and magnets
  - Supplementaries 4 draws the jar's liquid and the globe's default palette
  - stripped blue archwood logs have four random looks instead of one
  - with shaders on, water, lava and prismarine look different: the pack ships Complementary Reimagined r5.9.3, and the
    original shipped r2.3

## Quests

- A quest without a task completes as soon as the quests it waits for are done. 1.18.2 only noticed at the next login.

## Left as in 1.18.2

These small things were already like this in the original, and were left alone:

- coins have no crafting recipe (the original removed them too); quests, trades and loot give them
- sticks can be placed (Supplementaries)
- food that should remove an effect never cured poison
- the arcane temple is very rare, and some seeds put it very far away; the temple map searches 5000 chunks

## Multiplayer

- Xaero's mod versions must match on the server and the client, or the login is refused. The reason is shown on the
  client's screen. The server log only says "Disconnected".
- Right-clicking an unformed Multiblocked2 controller shows Multiblocked2's structure preview. The 1.18.2 Multiblocked
  showed its own preview page, with a tab for the machine's traits.
