# Building Variety

<img src="art/building-variety.png" alt="Building Variety" width="320">

A building mod for [MeitouClient](https://meitou.kenshi.wiki) and original Kenshi with RE_Kenshi that adds original buildings to the build menu, every one modelled from scratch in the style of a family of stock Kenshi buildings. None of them reuses a model from the game's towns. Five sets so far:

- **Swamp**: tin-sheet roofs, plastered walls, plank decks high on stilts above the mud, a barn for pack animals, walkways, a jetty, a street lamp, and interior walls, in the style of the swamp towns.
- **Ancient**: round concrete drums under domes of rusted steel, in the style of the game's ancient outposts. The Ancient Tower I and Ancient Keep I work everywhere; in MeitouClient each can be upgraded in place to its II, with cellars dug below the ground, and everything built inside stays where it is.
- **Hive**: lumpy mounds of hardened resin with horns, webs and bark poles, grown from the stock Kenshi Hive hut: homes, halls, a lookout spire, thin and heavy resin defensive walls with a tunnel gate and straight and side-running ramps, a web canopy, lights, vent stacks, storage pods, and resin interior walls.
- **Metal**: salvaged iron in the style of the Black Desert City's scrap houses: upright hull blades, lapped corrugated courses, and vaulted roofs of hull plate. Houses from a repair shack to a tall watchtower, a salvage hall and a hangar that pack animals walk into, an open canopy, thin and heavy bulkhead walls with a blast gate and straight and side-running ramps, a gas flare streetlight, and refinery pieces to dress a scrap town.
- **Desert**: thick plastered walls on dark stone plinths, with timber stairs and roof decks, in the style of the stock Kenshi Storm House and Watchtower: a small one-room hut, a stone proving dais, a wedge blockhouse and a round flank redoubt with fighting roofs for turrets, a walled proving court with a gallery, a barn that pack animals walk into, a stepped keep, a great hall, a manor, a domed rotunda hall, a granary silo, a covered bazaar arcade open along both sides, a drill hall, an armory, and desert defensive walls (Wall I and Wall II) with a Desert Storm Gate and straight and side-running ramps.

Every family of interior wall, the stock Kenshi wooden and metal ones and the swamp and Hive ones, also comes as a long wall, a half wall, a wall with a doorway, a doorway alone, and corner, T and cross junctions, so you can divide and wall off rooms inside any building. Each is named by its material first (Wood, Metal, Swamp or Hive Interior Wall), so a family stands together in the build menu.

> **This is a beta.** More buildings will be added over time, and existing ones will be fixed and touched up as problems turn up. Updates never renumber a building, so whatever you have built stays standing when the mod updates. Bug reports are very much wanted: post them as an [issue here on GitHub](https://github.com/teppuM/BuildingVariety/issues) or on the [MeitouClient Discord](https://discord.gg/DVAHH2n9DR), with a screenshot of what looks wrong and where you were standing.

Supports MeitouClient and original Kenshi 1.0.65 with RE_Kenshi. On original Kenshi, RE_Kenshi is required so the bundled plugin (`BuildingVariety_ShapedInteriors.dll`) can fix interior navigation on bent, multi-door, and open-bay Building Variety structures (it scopes strictly to Building Variety's buildings and goes inert if the standalone Shaped Interiors mod is active). Buildings with cellars or levels beyond what original Kenshi supports (marked MeitouClient Only in the gallery and object list, currently the Ancient Tower II and Ancient Keep II) are hidden from research under RE_Kenshi and are available in MeitouClient only.

## The buildings

Each one is unlocked by stock Kenshi research and costs about what stock Kenshi buildings of its size cost. The [object list](BUILDINGS.md) gives every building set by set with its research and cost, and the [gallery](art/gallery/gallery.md) has a picture of each, with the small pieces (lights, decorations, storage and interior walls) gathered on sheets.

**Stock Kenshi Buildings:** Building Variety also puts the stock Kenshi buildings you could never build into the build menu: the Swamp Shack, Store, House and Dome, the swamp platforms, high walkways, walkboard, fence, Lookout Tower, Shade Cover and water tank, the Metal Wallhouse and Metal Warehouse, the Hive Commune Hut with its doorway plugs, and the Hive Queen Throne, each under a fitting research and priced like stock Kenshi houses of its size. If another mod you use already unlocks any of them, Building Variety leaves those to that mod. Stock Kenshi Storm buildings (Small Shack through Stationhouse) also gain a `"Desert "` prefix by default so they sort beside Building Variety's Desert buildings, and the two stock interior walls a `"Wood "` and `"Metal "` one; toggle this in game under **Settings -> Mods -> Building Variety** (MeitouClient) or **Options -> Mods** (original Kenshi with RE_Kenshi), or edit `%LOCALAPPDATA%\kenshi\BuildingVariety.cfg`.

Walkway pieces don't snap together: set them end to end by eye. They can overlap a little and still be placed, and set flush you can walk straight across.

## Installing

Download the zip from the [releases page](https://github.com/teppuM/BuildingVariety/releases) and unzip it into Kenshi's `mods` folder, so that you have `mods\BuildingVariety\BuildingVariety.mod`. Then switch it on in MeitouClient's mod list.

## Licence

Public domain (the Unlicense): anyone can fork it and do whatever they want with it, no credit needed.
