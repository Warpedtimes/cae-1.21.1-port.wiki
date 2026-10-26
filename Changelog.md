# Changelog

[Home](Home) | [Changes from 1.18.2](Changes-from-1.18.2) | [Known differences](Known-Differences) | [Install](Install)

## 1.3.2

Released 27 October 2026. A 1.3.1 client still joins; update to get the singleplayer fixes and the Discord status.

- **Discord status** shows the pack again: "Playing Create: Arcane Engineering" with the pack's logo and emblem and the
  original pack's lines, instead of Simple RPC's plain Minecraft defaults with your player head.
- **Server option: the wooden axe lifts the geode catalysts** (off by default). After an op runs
  `/caecatalystlift on`, right-clicking a veridium, asurine, ochrum or crimsite catalyst with a wooden axe lifts it
  10 blocks up, as with the skystone catalyst, for geodes that are flooded. The setting is saved in the world;
  `/caecatalystlift off` turns it off again. In singleplayer the world's owner can use it without cheats.
- **Singleplayer fixes** (from a singleplayer audit; everything before was tested on the server):
  - Tinkers' (CAE Tools) left-click abilities work in singleplayer: the longbow, crossbow, fishing rod, the staffs and
    the melting pan never ran their left-click-on-a-block effects there, because the game's own copy of you and the
    world's copy shared one set of tool data.
  - Glow, ender and signal air from a bomb thrown just before leaving a world now goes away after you come back,
    instead of staying (signal air kept powering blocks).
  - Create's Mysterious Conversion page in JEI shows soul sand to soulless sand once, and now on servers too (it was
    missing there, and repeated in singleplayer).
  - Backups: once an hour instead of every 30 minutes, without Distant Horizons' far-terrain data and without the
    preview picture (each backup was a full extra copy of that data).
  - Changes reach the disk within about a minute and a half instead of up to five and a half, so a crash loses less.
  - New installs simulate 8 chunks around you in singleplayer (as on the server) instead of 12.
  - Distant Horizons no longer posts its "mod detected" and "garbage collector" warnings in chat at every join.
  - [Install](Install#singleplayer) has a Singleplayer section.

## 1.3.1

Released 25 October 2026. Every teammate needs the 1.3.1 client for map sharing. When you import it, copy your `xaero`
folder over from the old instance (see [Install](Install#updating)) so your own map joins your team's.

- **Teammates share one map.** Players in the same FTB team see each other's explored map on Xaero's World Map and
  minimap: a new area shows up for the others within seconds, and a teammate who was offline gets it on joining,
  even on an empty map. Caves and every dimension are shared. Unified Xaero Worldmap replaces Xaero's Maps:
  Multiplayer+, which shared with the whole server and didn't fill in a new player's map. Waypoints stay your own.

## 1.3.0

Released 25 October 2026. Everyone needs the 1.3.0 client: a 1.2.x client can't join a server running it.

- **Tinkers' tools and weapons are back** as CAE Tools: the Tinker Station, Part Builder and Tinker's Anvil, the
  tools from pickaxes to longbows, and their modifiers. Metal parts are cast on Create: Metallurgy's casting table,
  with gold casts as the molds; other materials are shaped in the Part Builder. The smeltery, armor and gadgets
  stay out. Cobalt ore is back in the Nether and slime islands in every dimension, in chunks that haven't been
  explored yet. See [Tinkers to Metallurgy](Tinkers-to-Metallurgy).
- **Bundles are switched on** (6 rabbit hide and 2 string), so Leather Pockets (a bundle and an iron ingot) and the
  task that asks for a bundle work. 1.21.1 keeps bundles behind the vanilla "bundle" experiment; the server's world has
  it on, and new worlds start with it, singleplayer ones included (it is ticked under Experiments on Create World).
- **Rabbit hide can be cut from leather**: one leather makes four hides on the Mechanical Saw, or on a cutting board
  with a knife.
- FindMe's search (Y over an item) reaches 24 blocks instead of 8.
- **Funnels on one block take turns**: four funnels pulling a trickle out of one chest share it instead of the first
  getting everything, and with plenty of items they all pull at once.
- Distant Horizons no longer leaves a see-through band or black gaps past the normal view distance without shaders.

## 1.2.8

Released 23 October 2026. The trial and Potion of Luck fixes are server side; the tooltip and framed block changes need
the 1.2.8 client; any 1.2.x client joins.

- **Quest rewards are blocked during the void trial again.** A script error stopped the block from ever taking effect in
  1.21.1, so the earlier trial fixes (rewards staying blocked, party members) never applied either. They do now.
- **Framed blocks disguised as a Create casing join up** with each other and with real casings, the way the casings do.
  FramedBlocks ships this switched off; the pack turns it on.
- The pack's hint lines in item tooltips are gray instead of purple.
- The Source Gem no longer shows Ars Nouveau's line about the Imbuement Chamber, which doesn't make Source Gems in this
  pack.
- The Fragment of Patience tooltip is split into separate lines.
- The Potion of Luck from loot chests has a gray description instead of a purple one.

## 1.2.7

Released 23 October 2026. Fixes from a fifth audit. Server side except the Pixie ponder scene and the Portstone JEI
entry, which need the 1.2.7 client; any 1.2.x client joins.

- **Backpack upgrades by right-click stick at once.** Leather, string, a leather pocket, an obelisk or a PCB used on a
  placed backpack only took effect after its chunk reloaded; breaking or picking up the backpack before then gave back
  the old one, and the item was gone.
- **The pack's bombs respect claims.** Nuclear and Tectonic TNT, grenades and minecarts, and the Glacial and Inferno
  grenades and minecarts, no longer change blocks in another team's claimed chunks unless that team allows explosions. In your own team's (or an ally's) claim they work as
  before. TNT lit by redstone or fired from a dispenser, and TNT minecarts, have no owner, so they stay out of every claim
  that doesn't allow explosions, like vanilla TNT. The ice and fire TNT conversions are not affected.
- The Tinker's Workbench could copy augments onto a second item when two clicks landed in the same tick.
- No more free redstone: Regions Unexplored's raw redstone block (made from 4 redstone) no longer counts as redstone ore.
- No more soul sand from dirt: Mekanism's soul soil to soul sand crushing is gone (soul sand comes from the Nether and
  wraiths, as in 1.18.2).
- Architect's Palette vertical slabs: 3 slabs make 3 vertical slabs again (6 made slabs out of nothing).
- Waystones' Portstones are removed with the other placeable teleporters.
- Wraiths spawn as often as in 1.18.2 (weight 8; it had dropped to 5).
- Every Arcane Temple Map points to the nearest temple, even one someone has already visited (it used to send each later
  player to the next temple, tens of thousands of blocks further).
- A Heater now notices lava, magma or fire placed next to it after it was built.
- Shift-clicking no longer tops up a device's output slot.
- The Pixie ponder scene shows how pixies are made in this version (no Utrem Jar step).
- Smaller fixes: Create's mud mixing recipe works; the Create: Easy Structures epic chest's book has the intended
  enchantments; the admin tip names `clearItems.js`; drawing a temple map no longer flashes a cartography screen; a few
  per-tick entity scans are cheaper.

## 1.2.6

Released 23 October 2026. Fixes from a fourth audit. Almost all server side (scripts, quests, configs and the core
mod's server logic); any 1.2.x client joins. The Pixie tooltip and Distant Horizons' auto-updater setting need the 1.2.6
client.

- **Finishing the pack no longer leaves a trap.** Every trial room set your respawn point inside the void and the finale
  never cleared it, so the next death after finishing sent you back into the void with no way out. The finale clears
  it now, and players who already finished get it cleared the next time they log in.
- **A second player entering the dungeon no longer resets the first one.** It used to pull everyone in the void back to
  the egg room, reset their respawn point, rebuild the room over their machines and delete every dropped item there.
  Now it only moves the player who walked in. Using a keystone stack still moves everyone in the void to the next room
  together: the trial is one shared dungeon per server.
- Quest rewards blocked during the trial could stay blocked for good (leaving the party mid-trial, or a crash). The block
  now lifts from the team that was blocked, and a team left blocked with nobody in the trial is unblocked when a member
  logs in.
- **Sophisticated Storage's copper tier is nerfed like the others.** Copper is new since 1.18.2 and kept the mod's own
  size, so a copper chest, barrel or shulker box held more than an iron or gold one (45 slots against 27 and 36). It now
  has 27 slots and no upgrade slot, the same as wood; iron and up keep the 1.18.2 pack's sizes. A copper container placed
  before this update keeps its 45 slots. Don't tier-upgrade one of those to iron or gold: the upgrade shrinks it and the
  items in the lost slots are deleted. Empty the last two rows first, or upgrade it straight to diamond.
- The Orb of Temporary Flight keeps its flight after logging out or dying, for the rest of its time, and a Magic Feather
  no longer lands you while it runs. It warns you ten seconds before it ends, and gives slow falling if you're in the air
  when it does.
- **Liquid Resent works with a normally lit Blaze Burner** under the Industrial Crucible, as the quests say ("heated"). It
  needed a superheated one.
- Architect's Palette vertical slabs can be crafted again (none of their recipes loaded).
- Entangled blocks are back to the 1.18.2 pack's limits: both ends in the same dimension, at most 64 blocks apart. Pairs
  you already bound keep working.
- The Vacuumulator no longer corrupts a big merged XP orb it only partly picks up.
- The Explorer Map in Create: Let The Adventure Begin's rare loot points at a real structure again (it was a blank map).
- Text: the Pixie's tooltip says Item Drain (not Basin), and chapter 0 no longer promises ore doubling from Create:
  Metallurgy (it melts a raw ore into one ingot of metal plus slag). The quests now say a Foundry Basin needs a Foundry
  Lid on top to melt (or a Foundry Mixer to alloy), and which hatches the Advanced Assembler, Particle Accelerator, Arcane
  Reactor and Essence Extractor need.
- Distant Horizons no longer offers to update itself: a version newer than the server's can break the connection.
- The light, ender and signal air left by grenades and bombs is removed even if you walk away or the server restarts
  within ten seconds.
- Less server work every tick: the spell-orbit and Essential Orb checks looked at every entity in every dimension.
- Smaller fixes: a server stop while the sun temple is first placed no longer leaves it half-built; devices re-read
  their redstone signal after their chunk loads; a quest catalyst's stone no longer vanishes if you walk away during it;
  the Singularity core no longer re-sprouts over its neighbours on every load; a memory leak per login in the Magic
  Feather.
- **Corundum caves are their 1.18.2 size again.** Newer Quark made its corundum caves about six times smaller, so the
  crystals the early quests ask for were hard to find. Only chunks generated after the update get the bigger caves; in
  explored or pregenerated areas, look in caves between Y -48 and 64.

## 1.2.5

Released 22 October 2026. Fixes from a third audit, plus a vein mining key. Server-side scripts, quests and data, plus
the core mod and some client scripts (tooltips, JEI); any 1.2.x client joins, but the new tooltips, JEI fix and the vein
mining key need the 1.2.5 client.

- **The void trial is safer.** The egg room could fail to appear (its chunk wasn't loaded yet), leaving the player
  falling with their spawn point in mid-air. It now loads first and is placed again if it's missing. If the server
  stops while a trial room is being built, the step finishes when the player logs in again.
- In an FTB Teams party, one player entering the void trial blocked everyone's quest rewards, and the first one to
  finish unblocked them for all. They now stay blocked until the last member in the trial finishes it.
- The STC no longer deletes itself (and the recipe in progress) after 8 ordinary right-clicks. Resetting it now takes 8
  sneak-right-clicks with an empty hand, counted per player, and is refused while it works.
- The portal core, the STC, the void portal frame and the trial's start and end blocks can't be blown up any more. The
  Nuclear Explosive no longer deletes unbreakable blocks (the geode catalysts), and in the void trial explosions keep
  the protected blocks.
- **Glowstone is renewable again**: drop gunpowder into soul fire, or blow it through soul fire with an Encased Fan.
  This replaces Infernal Expansion's glow fire.
- Redstone melts in a Foundry Basin into liquid redstone, and casts back into a redstone block, as the Chapter 2 quest
  says.
- The void rooms' knives and silk-touch pickaxes are unbreakable again (their 1.18.2 "eternal" modifier was lost). The
  final room has a spare whirlisprig spawner core in a chest beside its spawner.
- Magic Feather: logging in near a beacon no longer drops you for a few seconds before flight comes back.
- The PneumaticCraft heat pipe under a boiler keeps working after a singleplayer world is closed and opened again.
- Emptying a pixie no longer makes a free Utrem Jar.
- A Source-Time Crystal solved in the Arcane dimension or the void gives ancient debris instead of nothing.
- The diamond-block portal works only in the Overworld and the Nether, needs a free 7x8 space, and no longer lights a
  fire as well.
- The Vacuumulator takes all the experience of merged orbs. Augmented devices stack again after a reload. Time in a
  Bottle grows crops properly. The Arboreal Extractor can't crash on an unknown boost item.
- Each player's Alloy Radar has its own cooldown.
- Stage-locked items stay visible in JEI after `/reload`.
- Quests now match the port: the PCB impurities, flower and corundum steps name the Create mixer, the Menril quests
  ask for the right blocks, the vial chain, the sealed machine, the drill tiers, the STC and void portal step and other
  texts are corrected. Tooltips that described 1.18.2 machines are updated.
- **Vein mining key**: the "Toggle Vein Mining" key turns vein mining on and off (it starts on); enchanted tools show
  which.

## 1.2.4

Released 21 October 2026. Fixes from a second audit. Server-side scripts plus the core mod; any 1.2.x client joins (the
augment fix needs the 1.2.4 client).

- Magic Feather flight no longer stays on after logging in away from the beacon or without the feather.
- Only one Time in a Bottle in an inventory gains time (two new bottles both filled). A bottle used on a block it
  can't speed up (a chest, a sign) no longer uses up time.
- The wooden axe moves a Skystone Catalyst only into free space (air or water) inside the world; it used to overwrite
  what was there, or lose the catalyst above the build limit.
- Wraiths turn soulless sand into soul sand in the Nether too, also when standing on top of it.
- A task scroll opened in the first second after a server start is no longer used up for nothing.
- The Essential Orb takes only the singularities it needs, not the whole dropped stack.
- Shift-clicking an augment into a device with the augment tab open no longer leaves a ghost item (needs the new
  client). The Heater's debug lines show only while sneaking.
- Copying corundum in a basin now needs superheat, and copying flowers needs heat. In 1.18.2 both took a powered
  radiant-tier Thermal machine; the port had made them free.

## 1.2.3

Released 21 October 2026. Fixes from a progression audit. Server-side scripts and data, plus one core mod change (Tinker's Workbench); any 1.2.x
client joins, and worlds keep working.

- **Chapter 5 onwards could not be finished.** The multiblocks' item, fluid, energy and entity hatches had no recipe,
  so no multiblock could form. They are craftable now, and the sun temple's Singularity Tank Chamber has its hatches.
  The Essential Orb ritual now makes a full bucket of Portal Actuation Fluid, not 1 mB.
- **The void trial could not be finished.** Ice and fire TNT now change magma and stone in the void as they did in
  1.18.2. The source room's refined fuel superheats a liquid blaze burner. Whirlisprigs drop prairie grass again (for
  the stem cells).
- **Shortcuts closed.** Create Encased's machine variants now cost the Create machine plus a casing. Create: Metallurgy no
  longer casts andesite alloy blocks. A spout no longer turns into a radiant machine. Ars Nouveau's own spell book
  upgrades are gone, so the pack's book recipes are the only way. Randomium's blacklist works again (no end-game
  drops or duplicates). The Orb of Temporary Flight is used up and gives 5 minutes of flight. The Tinker's Workbench
  holds one item.
- **Earlier unlocks.** Create: Metallurgy's casting table and industrial crucible are made from their own recipes
  again, not the radiant machine, so source gems and the magic chapters don't wait for chapter 3. The early generators
  take an Electromagnetic Coil made like Thermal's RF Coil (1 gold ingot, 2 redstone). Name-tagged wraiths and vexes in
  a heated industrial crucible give Liquid Resent every second again, without dying. "Drilling Machines" opens after
  Chromatic Creation instead of needing every quest of chapter III.
- **Ore veins**: Create Ore Excavation veins are as common as in 1.18.2 (they were thousands of blocks apart), and the
  mod's default veins, which nothing could drill, are gone.
- **Doors**: pairs of Dramatic Doors tall and short doors no longer open half way. Double door opening is off, so each
  door opens on its own.
- Smaller fixes: lootbag rolls that gave nothing, the Artifacts/Reliquary loot share, the Arcane Temple Map searches
  from where it's made (Overworld only), the void trial's quest-reward lock works for FTB Teams parties, the Source
  Time Crystal drops with Silk Touch and pays out in the Nether and End, crushed Amethyst Golems return their Charm, and
  reopening a singleplayer world no longer doubles the task lists.

## 1.2.2

Released 20 October 2026. Only server-side recipes and structure data changed: any 1.2.x client joins a 1.2.2 server,
and worlds keep working.

- **Pressing a copper ingot makes a copper sheet again**, never a bronze sheet. The pack has no bronze (anything that
  needed bronze takes copper), but that swap had also turned Create: Alloyed's bronze sheet recipe into a second
  copper-ingot pressing recipe. Every recipe that makes bronze is gone now, so copper no longer turns into Alloyed's
  bronze blocks, ingots, nuggets or casing, or into Create: Metallurgy's molten bronze. Recipes that use bronze still
  take copper.
- **Far fewer pillagers around Abandoned Temples** (Integrated Dungeons Arise). The whole area around a temple, up to
  225 by 132 blocks and mostly open ground, spawned nothing but pillagers, day and night. Now the temple keeps only its
  own illagers and spawners. Integrated Dungeons Arise's Bandit Village and Illager Campsite and Create: Let The
  Adventure Begin's King's Castle spawn their pillagers only inside their buildings. Pillager outposts are unchanged.

## 1.2.1

Released 20 October 2026. Only the client changed: it joins a 1.2.0 server, and worlds keep working.

- Blocks that still exist in 1.21.1 have their 1.21.1 look again. 1.1.0 and 1.2.0 had painted some of them back to
  their 1.18.2 look; only blocks of mods that are gone keep their 1.18.2 look, since they have no other. Back to the
  1.21.1 look:
  - Create's fluid tanks, pipes, glass and encased pipes, mechanical pump, fluid valve, spout, rope pulley and Redstone
    Link
  - glass, tinted glass and stained glass (Glassential's connected glass again)
  - the mossy blocks (no more biome-tinted moss)
  - Ars Nouveau's sourcestone, archwood trapdoor, relay collector, ritual brazier and arcane core
  - Supplementaries' jar, globe, crank, faucet and gold trapdoor
  - Forbidden Arcanus' arcane crystal block and chiseled arcane polished darkstone, Immersive Weathering's permafrost,
    Biomes O' Plenty's jacaranda leaves, log and saplings and mahogany sapling, Biomes We've Gone's dacite and white
    mangrove bookshelf, Create Deco's brass sheet metal and industrial iron, AE2's sky stone tank and Rechiseled's quartz
    small tiles

## 1.2.0

Released 20 October 2026. Most of the [Known differences](Known-Differences) are ported back from 1.18.2. Worlds from
1.1.0 keep working: devices already placed keep their contents. Players need the 1.2.0 client to join a 1.2.0 server.

- **Thermal's devices** are real blocks of the pack's own mod and work as in Thermal 1.18.2: Thermal's screens with
  progress bars and gauges, redstone control, augments (area, potion, filter, XP, tank, energy and upgrade augments) and
  filters, the same speeds, and the working looks (the extruder's light, the real fluid and potion colours in the
  windows). Back in the pack: the **Vacuumulator** (Device Collector), the **Phyto-Soil Infuser** with Phyto-Soil, the
  **Tinker's Workbench**, **Phytogro**, compost and Aqua-Chow. The Hive Hopper, Decoctive Diffuser and Nullifier behave
  as Thermal's (filters included). The trial rooms' kit chests hold the Vacuumulator again, with its original filter.
- **All of Thermal's explosives** are back: Glacial, Inferno, Radiant, Disruption, Nuclear, Tectonic, Fulminating,
  Phyto, Redstone and Slime TNT, their grenades, and TNT minecarts for all ten. The TNT are placeable blocks again, lit
  like vanilla TNT, and every effect, radius and fuse is Thermal's.
- **Magic Feather** (flight near an active beacon, worn in the charm slot) is back, and the tips quest asks for it again.
- **Compressed Creativity's heater** is back: PneumaticCraft heat in, boiler and basin heat out, as in 1.18.2.
- **Blood Slime Ball** (Coagulated Blood) is back in the Netherrack chapter and its sequenced assembly; Create makes the
  blood.
- **Permafrost** is a Forbidden Arcanus enchantment again: it keeps an Edelwood Lava Bucket from burning, and the ice
  room's books have it again.
- Volcanic Sourcelinks grow **Lava Lilies** again. AE2 seeds show their growth in the tooltip. Ars armour upgrades need
  **Blaze Fiber** and **End Fiber** again.
- Silver and nickel ore are added to chunks made before 1.1.0 the first time they load.
- Quests without a task complete as soon as what they wait for is done; the seven such quests are as in the original.
- PneumaticCraft's Creative Compressed Iron Block opens its screen. Right-clicking an unformed Multiblocked2 controller
  shows the structure it needs.
- Structures: Dave's helmets, boilers and vents and the Supplementaries wall lantern are back in the overworld
  structures; every restored block has its 1.18.2 collision and outline; Create's tanks, pipes and pump, Ars' relay
  collector and ritual brazier, Supplementaries' jar, globe and crank, Immersive Weathering's tinted mossy blocks and the
  last drifted textures have their 1.18.2 looks.

## 1.1.0

Released 20 October 2026. Worlds from 1.0.0 keep working: no blocks or items were removed. The new ores and the sparser
structures appear in newly generated chunks.

- **Create Aeronautics** is not in the pack, but it was tested with it and works as an optional add-on.
  [Added mods](Added-Mods#optional-create-aeronautics) lists the versions and the compatibility patches to add.
- Structures are much sparser: **Sparse Structures** was added (global factor 3, with the pack's own structures and
  progression ones kept as they were). See [Worldgen and Structures](Worldgen-and-Structures).
- Chests in Create structures (Easy Structures, Let The Adventure Begin, Structures Arise) now also roll the pack's
  Create loot, so looting them is worth it.
- Fixes for the finale:
  - the original structures' FramedBlocks (walls, stairs and trims in the egg room, the dry room, the factories and the
    sun temple) kept their 1.18.2 data and showed up as see-through empty frames; they have their looks again
  - chests in the trial rooms had empty slots for items from mods that are gone; those items are swapped for their
    replacements (Thermal TNT, Nullifier, collector and filter, Orb of Temporary Flight, magic feather → elytra, ...)
  - Create tanks, pipes, depots, chutes and other modded blocks in the structures kept 1.18.2 item and fluid data, so
    the creative fluid tanks in the trial rooms and the sun temple's essence tanks came up empty; they are full again
  - a Supplementaries jar in the egg room kept 1.18.2 data that made the game stop placing the room halfway, which left
    big holes and the first trial without its chest; every structure of the pack now places completely (tested)
  - the Whirlisprig spawner in the trials has its spawner core set again, and the trials' Redstone Links have their
    frequencies
  - dispensers fire the pack's TNT and grenades (Thermal's TNT could be dispensed), so the ice trial's dispensers drop
    ice TNT onto the magma again
  - the Source Time Crystal was invisible (its see-through texture was drawn as cutout); the oil pump and oil tower were
    invisible once their multiblock formed
  - opening the Source Time Crystal's ponder crashed the game (the spell turret in the scene kept 1.18.2 data); every
    ponder scene of the pack now opens (tested)
  - the end-game structures were checked block by block against the original: blocks from mods that are gone (Tinkers
    tanks, now holding their soul essence and fuel, Create Deco catwalks and decals, Forbidden Arcanus' darkstone rods,
    Dave's gauge, soft air and the ice room's smoke) are back, Chipped's pillars and tiles connect as they did, and a few repainted textures
    are the old ones again
  - the arcane temple's water stays in its channels, and the sun temple's dead bushes and the insanity room's palm
    saplings no longer pop off when the structure is placed (palm saplings can be planted on dirt again, as in 1.18.2)
  - the trial rooms' kit chests had lost their collectors and nullifiers, and the ice room's book pile a book; they are
    back (the book is Frost Walker now: Forbidden Arcanus no longer has Permafrost)
  - the void rooms protect the restored blocks again (decals, catwalks, the gauge, the smoke, the Tinkers tanks and the
    darkstone rods), as in the original
  - rooms that were already placed in a world keep the old look until they are placed again
- Quests checked against the original, one by one:
  - an Amplified Skeleton is made as in the original again: a Soul right clicked on one of Dave's skeletons (all six are
    back). The port had moved it to a skeleton skull
  - the time crystal chapter asks for Dave's Laying Skeleton again, and a hidden finale quest and chapter M3's icon use
    Dave's Warning sign again; the Tips chapter shows Dave's arrow signs, as in the original
  - the finale's Vexing Juice quest asked for another amethyst block than the one the juice makes, and the Source Candy
    Rock took plain moss and amethyst blocks instead of the ones the juices make; both are as in the original again
- Distant Horizons, C2ME, ImmediatelyFast, Lithium and Noisium were added (Farsight was already in the pack). Distant Horizons' server-side
  generation is capped at 512 chunks so it doesn't swamp the server. The pack's own mod also fixes a clash between Distant
  Horizons and Chunky that threw players off a server when Create Aeronautics (Sable) was added.
- Closer to the original (see [Known differences](Known-Differences)):
  - silver and nickel ore generate again, with Thermal's look and numbers (in newly generated chunks)
  - AE2 crystal seeds grow into the bigger crystal looks
  - the Lava Lily drops when the block under it goes, and drops itself when broken
  - Blaze Fiber and End Fiber are back, with their recipes and loot
  - Almost Unified also merges loot (steel and the other shared metals)
  - PneumaticCraft's Creative Compressed Iron Block no longer crashes the client when right clicked

## 1.0.0 (first public release)

The port began on 18 October 2026. This is the first version shared publicly. It is
**Create: Arcane Engineering (1.21.1 Port)**, for Minecraft 1.21.1 with NeoForge 21.1.262, released 19 October 2026.

### Porting

- The whole pack moved from Minecraft 1.18.2 (Forge) to 1.21.1 (NeoForge, Java 21).
- The pack's own mod was rewritten for NeoForge.
- All KubeJS scripts, data files and configs were ported. KubeJS 7 and FTB Quests 2101 are used.
- All 718 quests, with 786 tasks, were ported. Quest icons and item filters were moved to the new formats.
- Thermal was replaced by Mekanism and Mekanism Generators. See [Thermal to Mekanism](Thermal-to-Mekanism).
- Tinkers' Construct was replaced by Create: Metallurgy. See [Tinkers to Metallurgy](Tinkers-to-Metallurgy).
- Multiblocked machines were rebuilt on Multiblocked2. All 17 machine screens work on a dedicated server.
- The structures of the pack were moved to the new block names (30 templates, nothing turned into air).
- The main menu and loading screen were ported to FancyMenu 3.
- A fix for a startup freeze between Mekanism and Multiblocked2 (it happened in about 1 start in 5).

### Rebuilt content

- Thermal devices: Arboreal Extractor, Rock Generator, Aquatic Entangler, Hive Hopper, Batch Composter, Decoctive Diffuser
  and Nullifier.
- Thermal coins, metals, rubber, parts, hardened glass and explosives, as `cae` items.
- AE2 crystal seeds and the Lava Lily.
- Forbidden and Arcanus: reinforced deorum tools, Orb of Temporary Flight, Pixie and Corrupted Pixie.
- Time in a Bottle in the pack's own mod.
- PneumaticCraft heat for Create boilers.
- Original values in place of guesses: a review against the 1.18.2 pack found guessed numbers (tree extractor, rock
  generator, alloys, explosives and more). They were replaced with the original's.
- Modern Train Parts, Custom Window Title and Swing Through Grass are back.

### World

- Regions Unexplored and Tectonic were added. Barren biomes are rarer and smaller.
- More and bigger structures (Create themed mods, Integrated Dungeons, YUNG's, Towns and Towers and more).
- Wild waystones can appear in every overworld biome.

### Fixes from the testing sweeps

Every part of the pack was run in game in test suites. Found and fixed:

- "Buy a Task" gave nothing.
- Create: Metallurgy casting of tin, lead and osmium was broken by Almost Unified.
- The chapter 5 orb never passed the ender TNT stage.
- The explosives summoned nothing for players who are not operators.
- Backpack upgrade crafts and the crystal's spell orbit used methods KubeJS 7 hides.
- Several quests could never complete (quests without tasks). They were fixed or made optional.
- Arcane titles went to the wrong player.
- Delayed steps in the void rooms and the arcane arrival platform did not run, so the rooms were never built.
- Quest rewards were never blocked in the void.
- Quest station recipes did not match.
- Crushing wheel loot for whirlisprigs and amethyst golems did not work with Ars Nouveau 5.
- The tree extractor and the rock generator threw an error on every tick.
- Loot bags open again.
- The Time Crystal puzzle works from start to end.
- The reinforced deorum tools work again.
- Machine screen titles ran off the edge of the screen.
- The quest station showed its raw name.
- Integrated Dungeons' structure map trades logged errors and used the wrong map icon.
- Quark's "Configure Quark Here!" bubble covered the Multiplayer button.
- Joining a server froze it for a few seconds while it read huge advancement files. They are dropped (from about 13,000
  to about 1,100 advancements).

### Quality of life

- Particle Rain, Ok Zoomer (zoom key) and Full Brightness Toggle (full brightness key). See [Added mods](Added-Mods).
- Xaero's Minimap, World Map and Maps: Multiplayer+, so that players can share their explored map on a server.
- The shader pack Complementary Reimagined is on by default.
- Chunky, with pre-generation that runs only while no player is online.
- The temple map for the quest "The end?" comes as a Cartographer's Quill.

### Known issues

See [Known differences](Known-Differences).
