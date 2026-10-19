# Known differences

[Home](Home) | [Changes from 1.18.2](Changes-from-1.18.2) | [Thermal to Mekanism](Thermal-to-Mekanism) | [Removed and Remapped](Removed-and-Remapped)

This is the honest list of what is **not** like the original 1.18.2 pack. Nothing here blocks the quests.
In testing, every quest item can be made, except two that are unobtainable by design (`avaritia:zyzzium_ingot` and
`minecraft:barrier`).

## Machines and devices

- **Thermal devices are simpler.** The rebuilt Arboreal Extractor, Rock Generator, Aquatic Entangler, Hive Hopper, Batch
  Composter, Decoctive Diffuser and Nullifier have:
  - no augments
  - no redstone setting: they always ignore redstone, which was Thermal's default
  - plain inventory screens, with no progress bar. The Arboreal Extractor's and the Decoctive Diffuser's boost slots have
    no screen at all: use a hopper, a pipe or (on the extractor) a right click
  - most of them work in steps of one second instead of every tick, which gives the same speed on average
- **Working look.** The devices change look while they work, as in Thermal, with a few small differences:
  - the Rock Generator gives no light while it works
  - the Arboreal Extractor's window always shows resin, whatever the tree gives
  - the Decoctive Diffuser's little windows stay dark instead of showing the potion's colour
  - the Arboreal Extractor's look can take up to 5 seconds to change after its tree is cut or grows
- **Hive Hopper.** It waits until there is room before it empties a hive. Thermal emptied it and threw the honey away.
- **Decoctive Diffuser.** No filter and no area or strength augments.
- **Nullifier.** No filter.
- **Arboreal Extractor.** The Tinkers ender slime tree is not supported. Phytogro does not boost it: the item is not in
  the pack. Bone meal and compost do.
- **Phyto-Soil Infuser and Tinker's Workbench** are not in the pack. See [Thermal to Mekanism](Thermal-to-Mekanism).
- **Mekanism speed upgrades.** About 100 quest rewards were Thermal Cycle Augments. They are now Mekanism Speed Upgrades,
  and one Mekanism machine takes at most 8.
- **Explosives.** Ice, Fire, Glowstone, Ender and Nuclear TNT and the grenades are re-made with new code. The effects are
  the same idea, but the radii were chosen by the port.
- **Create boilers** are heated by a PneumaticCraft Heat Pipe, not Compressed Creativity.

## Items and materials

- **Silver and nickel ore** are pack blocks with Thermal's look, drops and worldgen numbers, because Thermal has no
  1.21.1 version. They only generate in chunks made after 1.1.0.
- **Steel** comes from three mods (Mekanism, Alloyed and Create: Metallurgy). Almost Unified merges them: recipes and
  loot give Mekanism's steel and the other two are hidden.
- **Rose gold, cinnabar, niter and apatite** are gone. The original pack hid them anyway.
- **Blood Slime Ball** is a Magma Cream now, in the Netherrack chapter's quest and its sequenced assembly. Tinkers'
  slimes are gone, and nothing else used it.
- **Magic Feather** is gone: the mod has no 1.21.1 version. The quest that asked for it now asks for an elytra.
- **Tinkers smeltery** is Create: Metallurgy. Heat comes from blaze burners, and melting times follow Metallurgy.
  See [Tinkers to Metallurgy](Tinkers-to-Metallurgy).
- **Molten diamond** is a fluid added by the pack, because Metallurgy has none.

## AE2 seeds, Lava Lily and Ars Nouveau

- **AE2 crystal seeds** are pack items. They grow and change look as in AE2 1.18, but the tooltip doesn't show the
  progress.
- **Lava Lily**: Volcanic Sourcelinks do not grow lilies. Ars Nouveau 5's sourcelink has no such feature.
- **Blaze Fiber and End Fiber** are back, with their recipes and loot. Ars Nouveau 5's apprentice and archmage armour no
  longer use them, so they are only crafting materials now.

## World

- **Biomes are different.** Different mods make up the overworld. See [Worldgen and Structures](Worldgen-and-Structures).
- **The arcane temple is very rare**, as in the original. Some seeds put it very far away. The temple map searches 5000
  chunks.
- **Structure blocks** look like the original's. Chipped's old variants are the identical blocks of today's Chipped,
  connected textures included. The blocks of mods that are gone (Dave's Building Extended, Dustrial Decor, old Create
  Deco, Infernal Expansion, Spirit, Oh The Biomes You'll Go, Tinkers' clear glass and tanks and others) are back under
  their old names, with their old textures and recipes. The end-game rooms' Tinkers tanks hold their soul essence and
  fuel again, and the arcane temple's water stays in its channels. Still different:
  - in overworld structures, a few props: Dave's helmets, boilers and two of its vents and a Supplementaries wall
    lantern are vanilla blocks instead
  - the rebuilt furniture-like blocks (Dave's skeletons, books, signs, log piles) have no collision
  - a few blocks look as their mod draws them today: Create's tank windows and pipes, Ars Nouveau's relay collector
    and ritual brazier, Supplementaries' globe, crank and jar, and water, lava and prismarine
  - the ice room's Permafrost book is Frost Walker: Forbidden Arcanus no longer has Permafrost
  - the trial rooms' kit chests hold the same parts, without the old preset settings (a collector's filter)

## Left as in 1.18.2

These small things were already like this in the original, and were left alone:

- coins have no crafting recipe (the original removed them too); quests, trades and loot give them
- seven quest markers have no task. Today's FTB Quests never completes such a quest, so four are optional now, and the
  three in the Netherrack chapter that other quests wait for have a checkmark to tick
- sticks can be placed (Supplementaries)
- food that should remove an effect never cured poison

## Multiplayer

- Xaero's mod versions must match on the server and the client, or the login is refused. The reason is shown on the
  client's screen. The server log only says "Disconnected".
- PneumaticCraft's Creative Compressed Iron Block (creative only) opens no screen: its screen crashed the client.
- Unformed Multiblocked2 controllers open no screen. This is how that mod works.

