# Thermal to Mekanism

[Home](Home) | [Changes from 1.18.2](Changes-from-1.18.2) | [Tinkers to Metallurgy](Tinkers-to-Metallurgy) | [Removed and Remapped](Removed-and-Remapped) | [Known differences](Known-Differences)

## Why

The original pack used the **Thermal Series** (Thermal Foundation, Expansion, Innovation, Integration and Locomotion).
**Thermal has no Minecraft 1.21.1 version.** The port replaces it with **Mekanism** and **Mekanism Generators**.
Items and devices that Mekanism does not cover were rebuilt as pack items. They live in the `cae` namespace.

Old worlds are not affected, because this is a new version of Minecraft. Quests, loot and recipes that named a Thermal
item now name its replacement.

## Machines

The pack uses machines as "gate" items. You craft a machine by combining a casing with an input item. These
Thermal machines became:

| Thermal machine | Now |
|---|---|
| Machine Frame | Mekanism Steel Casing |
| Redstone Furnace | Mekanism Energized Smelter |
| Pulverizer | Mekanism Crusher |
| Sawmill | Mekanism Precision Sawmill |
| Induction Smelter | Mekanism Metallurgic Infuser |
| Crystallizer | Mekanism Chemical Crystallizer |
| Centrifugal Separator | Mekanism Isotopic Centrifuge |
| Phytogenic Insolator | Mekanism Combiner |
| Pyrolyzer | Mekanism Resistive Heater |
| Multiservo Press | Mekanism Osmium Compressor |
| Fractionating Still (Refinery) | PneumaticCraft Refinery |
| Magma Crucible | Create: Metallurgy Industrial Crucible (made from its own recipe, not the radiant machine) |
| Blast Chiller | Create: Metallurgy Casting Table (made from its own recipe, not the radiant machine) |
| Brewer | Mekanism Chemical Infuser |
| Fluid Encapsulator (Bottler) | Create Spout (made on the copper tier, not the radiant machine) |
| Sequential Fabricator (crafter) | Mekanism Formulaic Assemblicator |

Some pack recipes ran inside Thermal machines. They were remade where they are needed:

- **PCB centrifuge** (etched board into separated board and chromatic waste): a Create basin mixing recipe.
- **PCB dryer** (masked PCB into dried board): a Mekanism Metallurgic Infuser recipe with carbon.
- **Corundum duplication** (the Crystallizer): a Create mixing recipe, a cluster with 1000 mB of water makes 2.
- **Flower duplication** (the Insolator): a Mekanism Combiner recipe with bone meal.
- **Honey** from honeycomb or honey blocks, and **molten redstone**: Create mixing.
- **The oil chain** is PneumaticCraft already. Its Thermal fluids became `cae` fluids (light oil, heavy oil, refined
  fuel, creosote, sap, resin, syrup, tree oil). Crude oil is PneumaticCraft's oil.

## Power and storage

Thermal's dynamos are replaced **by role**, with Mekanism Generators:

| Thermal | Now |
|---|---|
| Stirling Dynamo (the first power source in the quests) | Bio Generator |
| Magmatic Dynamo | Heat Generator |
| Compression Dynamo | Gas-Burning Generator |
| Numismatic Dynamo | Solar Generator |
| Lapidary Dynamo | Advanced Solar Generator |
| Gourmand Dynamo | Wind Generator |
| Disenchantment Dynamo | Rotational Complex (a stand-in; there is no real counterpart) |
| RF Coil | Electromagnetic Coil (with the RF Coil's recipe: 1 gold ingot and 2 redstone) |
| Energy Cell | Mekanism Basic Energy Cube |
| Fluid Cell | Mekanism Basic Fluid Tank |
| Aqueous Accumulator (water generator) | Mekanism Electric Pump |

Nobody burns coins for power any more, so the numismatic dynamo is only a name for the solar generator.

### Augments

| Thermal augment | Now |
|---|---|
| Cycle augment | Mekanism Speed Upgrade |
| Machine upgrade 1, 2, 3 | Mekanism Basic, Advanced and Elite Tier Installers |
| Item and fluid filter augments | Mekanism Filter Upgrade |

Mekanism lets you put at most 8 speed upgrades in one machine, so a stack of many from a quest reward is more than one
machine can use. Thermal's own augments are back too (`cae:` items with Thermal's names and recipes), for the rebuilt
devices below.

## Coins, metals and parts

**Coins.** The Silver, Gold and Bronze Coin are now `cae` items. They have no crafting recipe, on purpose: they come from
quests and loot, and they are the money for the trade cards. Create: Metallurgy can melt them.

**Metals.** Mekanism already has tin, lead, steel and bronze. For the metals that nothing else in the pack has, the port
adds items for **silver, nickel, invar, constantan, signalum, lumium and enderium** (ingot, nugget, dust, plate and
block, plus raw silver and raw nickel). They work with Create and Mekanism: smelting, crushing, washing, pressing and
Mekanism enriching. The alloys signalum, lumium and enderium are made by Create mixing, and constantan by heated mixing.
Invar is made through the PneumaticCraft invar slurry, as in the original.

Silver and nickel **ore** generate as Thermal had them (4 veins of 8 per chunk; silver from Y -60 to 40, nickel from Y
-40 to 120), as pack blocks with Thermal's look. They drop raw metal (fortune works) and need an iron pickaxe. Chunks generated
before 1.1.0 get them the first time they load.

**Other parts**, all `cae` items: rubber and cured rubber, tar, rosin, saw blades, drill heads, copper gears, the
experience crystal (used by the backpack experience pump upgrade), blizz and basalz rods and the powders (and blitz powder).
The Blitz Rod became the vanilla **Breeze Rod**.

**Hardened glass.** Obsidian, Enderium, Lumium and Signalum Glass are `cae` blocks with the same toughness. They keep the
tooltip "Completely Indestructible by Withers" and Thermal's connected-texture look (through Fusion). They have
no crafting recipes, as in the original: you find them as quest rewards and loot.

**Explosives.** All of Thermal's explosives are `cae` blocks and items with Thermal's names, recipes and effects:
Glacial, Inferno, Radiant, Disruption, Nuclear, Tectonic, Fulminating, Phyto, Redstone and Slime TNT, their grenades,
and TNT minecarts for all ten. The TNT are placed and lit like vanilla TNT (flint and steel, redstone, fire, other
explosions or a dispenser); grenades are thrown with a right click and go off where they land. Radius 9 for the TNT,
5 for grenades and 8 for the minecarts, as in Thermal. Ice and Fire TNT in the overworld keep the pack's own 3 block
version.

## Devices that were rebuilt

These are blocks of the pack's own mod and behave like Thermal 1.18.2's, with the numbers taken from the originals:
Thermal's screens (progress bars, fluid gauges, the redstone and augment tabs), redstone control, augment slots,
filters where Thermal had them, and the same speeds. They use no power, like Thermal's devices, look like Thermal's and
change look while they work. Hoppers and pipes can reach them from every side, as in Thermal. A broken device keeps
its augments and settings.

### Arboreal Extractor (was the Tree Extractor)

Place it against a tree trunk. It fills an 8000 mB tank with the tree's fluid: sap, resin, and the special fluids of the
pack's magic trees. Fill a bucket by right clicking, or take the fluid with pipes. Bone meal or compost speeds it up:
right click with it, or put it in with a hopper or a pipe. Sneak and right click with an empty hand to take it back.
It uses no sapling.

### Igneous Extruder (was the Rock Generator)

Makes stone items. It needs a lava source next to it, and water (or ice) on another side, like Thermal's Igneous
Extruder. Cobblestone, stone, blackstone, basalt and deepslate work as in Thermal. The pack's own stone types (the 19
from the original list) appear when the right block is underneath. It makes one item every second, and hoppers
and pipes can take them out.

### Aquatic Entangler (the fisher)

Fishes on its own. Water must be in front of it. Add bait (Aquachow, Deep Aquachow or a Junk Net) for better or different
loot. It has 15 output slots. Hoppers and pipes put bait in and take the catch out on any side; the bait stays in.

### Hive Hopper

Put it under a beehive or bee nest. When the hive is full of honey, it takes 2 honeycomb and 250 mB of Create honey and
resets the hive.

### Batch Composter

Put compostable items in. It makes compost, which you can see fill up inside it. Hoppers and pipes put items in and take
the compost out on any side.

### Decoctive Diffuser

Fills the area around it with the effects of the potion in its tank. It uses 25 mB of potion every 3 seconds, with a
radius of 4 blocks. Glowstone dust makes the effect stronger. Redstone dust makes it last longer. It takes the Create
potion fluid. You can also right click it with a potion bottle.

### Nullifier

Destroys any item or fluid put into it. Hoppers and pipes can feed it. Right click with a stack to destroy the stack.
With an item filter augment it only destroys what its filter allows.

### Vacuumulator (the Device Collector)

Pulls item entities around it into its inventory, with an item filter (the trial rooms' kit chests hold one set up as
in the original).

### Phyto-Soil Infuser

Charges the Phyto-Soil around it, which makes crops on it grow faster. Phyto-Soil and Phytogro are back as pack items.

### Tinker's Workbench

Puts augments into items that take them and fills or charges items, as Thermal's did.

For the exact differences from Thermal's devices, see [Known differences](Known-Differences).

## What was not rebuilt

- **Rose gold, cinnabar, niter, apatite**, the press dies and the mushroom spores. The original pack hid or removed them
  anyway.

## Where to look in the files

For people who want the details: the scripts are `thermalReplacements.js`, `thermalDevicesA.js` and
`thermalDevicesB.js` in the pack's `kubejs` folder (`startup_scripts` and `server_scripts`).
