# Tinkers' Construct to Create: Metallurgy

[Home](Home) | [Changes from 1.18.2](Changes-from-1.18.2) | [Thermal to Mekanism](Thermal-to-Mekanism) | [Removed and Remapped](Removed-and-Remapped) | [Known differences](Known-Differences)

## Why

The original pack used **Tinkers' Construct** for its smeltery, melting and casting. **Tinkers' Construct has no
Minecraft 1.21.1 version.** The port uses **Create: Metallurgy** instead. It fits the rest of the pack, and every early
smeltery quest can be done with it.

Only the melting and casting were replaced. Tinkers' tools and weapons are back as **CAE Tools** (since 1.3.0), built
for this pack; the smeltery, armor and gadgets are not.

## Tools and weapons (CAE Tools)

- **Tables.** The Tinker Station, Part Builder and Crafting Station are made as in Tinkers. The Tinker's Anvil, for
  the big tools of four parts, is three blocks of brass (or another alloy) over four seared
  blocks: smelt grout into seared bricks, and four bricks make a block.
- **Metal parts** are cast on Create: Metallurgy's **Casting Table**. The mold is a gold cast: pour 90 mB of molten
  gold over a part on the table, and the part is used up. Melt metals in the Foundry Basin or Industrial Crucible as
  usual; manyullyn, hepatizon and Tinkers' other alloys mix in Metallurgy's alloying.
- **Other materials** (wood, stone, bone, string and so on) are shaped in the Part Builder with a pattern.
- **Where to find things.** Cobalt ore is in the Nether, and slime islands float over the Overworld and its oceans,
  the Nether's lava seas and the End, in chunks that haven't been explored yet. Ancient tools turn up in chests.
- **Necrotic bone.** Tinkers' necrotic materials and modifier take the pack's necrotic bone (haunt a bone), since
  wither skeletons drop Architect's Palette's withered bones.

## What replaced what

| Tinkers' Construct | Create: Metallurgy |
|---|---|
| Smeltery Controller, Seared Melter | Foundry Basin (items melt in it under a Foundry Lid, heated by a blaze burner) |
| Foundry Controller | Industrial Crucible |
| Seared and Scorched Table | Casting Table |
| Seared and Scorched Basin | Casting Basin |
| Faucet | Faucet |
| Seared Bricks | Refractory Mortar (the block the Foundry Basin is crafted from) |
| Grout | Refractory Mortar Ball |
| Multi-use ingot cast | Graphite Ingot Mold |
| Molten iron, gold, nickel, copper, zinc | The same molten fluids from Metallurgy, with buckets |

Some parts of the Tinkers smeltery were only seen in Ponder scenes and structures (channel, duct, chute, drain and fuel
gauge). There they became Create parts: fluid pipe, andesite funnel, chute, item drain and fluid tank.

## Recipes that were kept

The pack's own Tinkers recipes were written again for Metallurgy, with the original amounts and times where Metallurgy
allows it:

- Melting and casting of **redstone** (using the pack's molten redstone) and the redstone block.
- Melting and casting of **diamond**. Metallurgy has no molten diamond, so the pack adds one (`Molten Diamond`). The
  "engineering circuit" assembly uses 100 mB of it.
- Melting **entities** in the Industrial Crucible: a living wraith or vex in a heated crucible gives 10 mB of Liquid
  Resent every second without dying, like the smeltery did (name-tag them). The Create contraption entities
  give Inertia Essence. Bees give honey.
- Melting **tar** into superheated anthracene.
- The 60 **ore stone** meltings (veridium, asurine, crimsite and ochrum blocks into molten copper, zinc, iron or gold).
- The runic tablet and 200 mB of source into a source gem, and the nugget cast with 90 mB of molten gold.
- Honey from a bee or a honey block, and the omelette basin recipe.
- Haunting a bone for the **Necrotic Bone**.

## Differences you will notice

- **Heat.** Tinkers used fuel from the smeltery. Metallurgy uses **blaze burners**. Everything melts at "heated", except tar
  and diamond, which need "superheated" (a burner with blaze cake, or the crucible with superheating).
  The cut-off was chosen by reading Metallurgy's own recipes.
- **Melting times** follow Metallurgy's speed (about 4 ticks for every 9 mB) for tar, the ore stones and diamond.
- **Entity melting.** In Metallurgy the crucible hurts the entity and gives the fluid when it dies. The pack's recipes
  deal 1 damage per tick (the original had none), so the entities can actually die.
- **Ichor Slime Ball** is now a **Magma Cream**.
- The **Necrotic Bone** is the pack's `cae:necrotic_bone`, made by haunting a bone with Create. Wither skeletons drop
  Architect's Palette's withered bones instead, as they did in the 1.18.2 pack (Architect's Palette changed their bones
  before Tinkers could).
- The **greenheart, skyroot and bloodshroom** logs that one task asked for are now Oh The Biomes We've Gone's green
  enchanted, blue enchanted and redwood logs.

## Where to look in the files

The scripts are `tinkersReplacements.js` and `portReplacements.js` in the pack's `kubejs` folder. Their comments say
which numbers are the original's and which are a substitute (they are marked `1211 substitute`).
