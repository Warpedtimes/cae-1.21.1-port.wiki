# Added mods

[Home](Home) | [Changes from 1.18.2](Changes-from-1.18.2) | [Worldgen and Structures](Worldgen-and-Structures) | [Credits](Credits)

These are the mods the port added, or brought in to replace something. Authors and links for every mod are on the
[Credits](Credits) page. Mods that came from the original pack are not listed here.

## Replacing Thermal and Tinkers

| Mod | What it does here |
|---|---|
| Mekanism | Replaces Thermal's machines. See [Thermal to Mekanism](Thermal-to-Mekanism). |
| Mekanism Generators | Replaces Thermal's dynamos. |
| Create: Metallurgy | Replaces Tinkers' smeltery and casting. See [Tinkers to Metallurgy](Tinkers-to-Metallurgy). |
| CAE Tools | Tinkers' Construct's tools and weapons, built for this pack (with Mantle inside). Metal parts are cast on Metallurgy's table. |
| Multiblocked2 | Replaces Multiblocked and Custom Machinery. All the pack's machines were rebuilt on it. |
| FTB Filter System and FTB XMod Compat | Quest item filters (replacing Item Filters), and the link between FTB Quests and KubeJS. |
| Create: Prismatic Shine | Replaces Create: Crystal Clear. |

## Client extras (quality of life)

These only run on your own computer. You can play on a server without them being on the server.

| Mod | What it does |
|---|---|
| Particle Rain | Rain and snow made of particles, for a punchier look. |
| Ok Zoomer | A zoom key. Default key on a fresh install: the key under Escape (`). |
| Full Brightness Toggle | A key that turns full brightness on and off. Default key on a fresh install: N. |
| Iris Shaders and Sodium | Shaders and the renderer. They replace Oculus and Rubidium or Embeddium. |
| Custom Window Title, Swing Through Grass | In the original pack; brought back. |

You can change all keys in **Options, Controls, Key Binds**.

## Optional: Create Aeronautics

**Create Aeronautics is not in the pack, but it works with it** if you want planes, hot-air balloons, propellers and
land vehicles. It was tested with the pack: the game starts, players can join a server, builds assemble, fly, fall and
float, they render with shaders on and off, and they survive a restart. Its blocks use their own recipes; they are not
part of the pack's machine progression.

To add it, put these in the `mods` folder of **every player and the server** (all from Modrinth; the versions are the
ones that were tested):

| Mod | Version | Why |
|---|---|---|
| Create Aeronautics | 1.3.2 | The mod itself (it includes Simulated and Offroad). |
| Sable | 2.0.6 | The physics engine it runs on (required). |
| Create Stuff 'N Additions x Sable & Aeronautics Compat | 1.0.4 | The pack has Create Stuff & Additions, which crashes without it. |
| Create: Crafts & Additions and Aeronautics Compat | 1.0.0 | Docking connectors carry Crafts & Additions power. |
| Create Additions - Sable Compat | 0.1.13 | Crafts & Additions wires connect to and between moving builds. |
| Sable: Physics Compat | 1.3.0 | Sensible weights for blocks from other mods. |
| Create Aeronautics: Compatibility | 1.1.3 | PneumaticCraft and a few other mods on moving builds. |
| Create Aeronautics: Mekanism Compatibility | 0.1.21 | Mekanism machines and pipes on moving builds. |
| Create Aeronautics x Curios API Compat | 2.0 | The aviator's goggles and linked typewriter in Curios slots. |
| Aeronautics Hot Air Fix (players only) | 1.1.1 | Hides the hot-air overlay inside balloons, which glitches with shaders. |
| Jade Sable Compat (players only) | 1.3.0 | Jade shows the right block on moving builds. |

Known issues with it:

- With Iris shaders on, a few Aeronautics effects (such as rope and spring shadows) can look wrong. Turning shaders off
  fixes them.
- Distant Horizons, Sable and Chunky together threw players off a server a few seconds after joining. The pack's own
  mod fixes this, so use the pack's version of `cae-3.0.0.jar` (1.1.0 or later).
- Once, a server with Sable took more than five minutes to save the world when stopping. Make a backup before adding
  it to a world you care about.

## Performance and view distance

Added in 1.1.0.

| Mod | What it does |
|---|---|
| Distant Horizons | Shows far-away terrain as simplified models, well past the normal render distance. Complementary shaders support it. |
| C2ME | Loads and generates chunks on several threads. This NeoForge port is an alpha. |
| Noisium | Speeds up world generation. |
| Lithium | Speeds up game logic (mobs, blocks, physics of vanilla things). |
| ImmediatelyFast (client only) | Speeds up drawing the HUD, text and other simple things. |

Farsight, which keeps chunks your game has already received beyond the server's view distance, was already in the pack.

## Maps

| Mod | What it does |
|---|---|
| Xaero's Minimap | The minimap. On a server it also shows other players on the map. |
| Xaero's World Map | The big map. |
| Xaero's Maps: Multiplayer+ | Shares explored map tiles between players through the server. Players without it can still join. |

Xaero's mods must be the **same version** on the server and on every client. Do not add your own copies.

## Worldgen

| Mod | What it does |
|---|---|
| Regions Unexplored | About 64 new biomes. |
| Tectonic | Terrain with taller mountains and bigger land masses. |
| Oh The Biomes We've Gone | Replaces Oh The Biomes You'll Go. |
| Oh The Trees You'll Grow, CorgiLib | Needed by Oh The Biomes We've Gone. |
| Lithostitched | Needed by Terralith, and used to thin out barren biomes. |

## Structures

Added so that there is more to find, and bigger things to find. More on [Worldgen and Structures](Worldgen-and-Structures).

- Create: Structures Arise
- Create: Let The Adventure Begin
- Create: Easy Structures
- Integrated Dungeons and Structures, Integrated Dungeons Arise, Integrated Seven Seas, Integrated Stronghold, Integrated
  API and Integrated Patches
- Towns and Towers
- YUNG's Better Dungeons, Mineshafts, Nether Fortresses, Ocean Monuments, Desert Temples, Jungle Temples and Witch Huts
  (with YUNG's API)
- The Lost Castle
- Moog's Soaring Structures and Moog's Nether Structures (with Moog's Structure Lib)
- Structory: Towers

## Server tools

| Mod | What it does |
|---|---|
| Chunky | Pre-generates the world. The pack pauses it while players are online. |

## Continued versions of old mods

These mods stopped at an old version. Another project carries each one on, and the pack uses that one:

- Construction Wand: KOTS (Construction Wand)
- Decorative Blocks Reborn (Decorative Blocks)
- Glassential Renewed (Glassential)
- Immersive Weathering: Renewed (Immersive Weathering)
- Steam 'n' Rails (NeoForge) (Create: Steam 'n' Rails)
- Amendments: Supplementaries moved wall lanterns, skull piles, candles, ceiling pots and banners into this mod.
- Modern Train Parts: in the original pack, and brought back.
- Forgified Fabric API: Do a Barrel Roll needs it on NeoForge.

## Libraries

Some mods are only here because another mod needs them. Examples are Athena, AzureLib, CraterLib, GlitchCore, GuideME,
KilaGraph, Kotlin for Forge, Melody, Resourceful Lib, Searchables, YetAnotherConfigLib and Zeta. They add nothing you
use directly.
