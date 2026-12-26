# GTA VI research notes (story mode, build 1.0.2.1)

Findings from making the Two-Car Garages, Street Names and More Photos mods. All on the Xbox Series build 1.0.2.1
(game build 1794606036) as it runs on PC under larp and its forks (VODKA, larp-more-better). Addresses are virtual
addresses in `game_scarlett_master.exe` (image base 0x140000000; under larp the image is mapped elsewhere, so use
the offsets from the base). Each finding says how it's known: **tested in game**, **seen in the code or files**, or a
*guess*. Corrections and additions are welcome (issues or pull requests).

The mods these came from: [Two-Car Garages](https://github.com/DarthPotato/two-car-garages) (released), and the
ViceHook plugins [Fair Profile](https://github.com/DarthPotato/fair-profile),
[Street Names](https://github.com/DarthPotato/street-names) and [More Photos](https://github.com/DarthPotato/more-photos)
(test builds).

Tools: [vicerpf](https://github.com/0x000NULL/vicerpf) 0.5.0 (archives, PSIN to XML, text tables, script
listings, full-text search), [ViceHook](https://github.com/0x000NULL/vicehook) (plugins), MSVC `dumpbin /disasm`.

## Street names

**Tested in game.** How to get the name of the street at any spot:

1. `PATHFIND::GET_STREET_NAME_AT_COORD(Vector3 pos, Any* street, Any* crossing)` (0x4B3E1B3FD14BEF8D) writes two
   32-bit codes into the two buffers: the street, and at a junction the crossing street. Off the road both are 0;
   at a junction the game may give only the crossing.
2. A code is the joaat of a road's key in `common.rpf/data/levels/americas/locationnamelookups.meta`, under
   `<RoadNames>`: for example `<Item key="CustomEntity19_2030"><Name>STREET_SHOREDRIVE_NAME</Name></Item>`, so
   joaat("CustomEntity19_2030") is Shore Drive's code. 409 roads; every one of them has a text.
3. The road's `<Name>` is a text key: joaat(`STREET_SHOREDRIVE_NAME`) is its label in the text tables
   (`global.zldbmt`, in each language's `data.rpf/data/lang/<language>_final.rpf`).

The codes are **not** text labels themselves, and none of them is in the usual name lists, so a map marker named with
the raw code shows nothing. Named with the road's text key, a marker shows the street name on the pause map (ViceHook
`mapMarkerName(id, joaat(text key))`). The same file has `<LocationNames>`, `<InteriorNames>` and `<RiverNames>`.

The native also gives codes that no list names, on land too: `CustomEntity19_2217` near -1300, -500 and `CustomEntity19_2245` near
-1500, -300. A mod that prints unknown codes shows them as hex, so treat them as "no street". (Seen in game, 2026-12-24.)

**Rivers, lakes, bays and the ocean** (2026-12-24, tested in game). The street native never gives them: on open water both codes are 0,
near a road you get the road. Their outlines are in a layer of the game's own map:
`levels.rpf/levels/americas/gameshapes/americascommon.rpf/americascommon/map_regions_97_water/all.zmt` (`vicerpf convert` makes XML of it).

- 66 shapes in the array `_0x2FEEA5D2`. Each has its outline in `_0xAB0B13D9` / `_0x6120CADE` (x, y in metres; `_0x34C0A703` is the same area cut into
  convex parts) and, in `_0x183B01C0`, `_0x9FEAE987`: the joaat of the water's key in `<RiverNames>`, whose value is the text key.
- 64 lead to a key that way. 0x0D808394 (`CustomEntity19_3220`) is Catalan Bay: the game's own label says so there. One with code 0, beside Peregrine Pass, is
  probably Peregrine Bay (`REGION_PEREGRINEBAY_NAME` has no other shape); the game only shows "Shoeless Keys" there.
- Checked by swimming in 49 of the 66: the right name each time. In the five we have pictures of, the game's own label (blue, bottom left) said the same.
- The shapes are rough and reach onto land, so check that the player is in the water (`IS_ENTITY_IN_WATER`, or of their boat) before you use one.
- The layers `map_regions_10_states`, `20_counties`, `30_districts`, `40_city_town_rural`, `50_neighborhoods` and `90_subneighborhoods` beside it are built the
  same way. Their codes lead to `<LocationNames>` for the state, all 5 counties and 46 of 52 towns, but only for 26 of 182 neighbourhoods and
  2 of 837 sub-neighbourhoods; where the other names are isn't known yet.
- `VEHICLE::IS_THIS_MODEL_A_BOAT` (0xA48BC4EA86630383) with the whole 64-bit key of `ENTITY::GET_ENTITY_MODEL`: yes for `dinghy`, `seashark`, `squalo` and `marquis`,
  no for an e-bike. Don't cut the key to 32 bits.
- `VEHICLE::GET_CLOSEST_VEHICLE` (0xC9BAE7E4AD0BA2FC) with flags 71 doesn't find boats, with 12294 it does. VISE's `spawnVehicle` (0.9.8, 0.9.9) seems to look with 71:
  for a boat it returns FALSE, but the boat is there.

There is no native that turns a text label into text, so a plugin that draws the name itself needs a table; ours is
built from the player's own game files (`streetnames/tools/make_table.py`: the `.meta` above plus
`vicerpf lang export`).

## Non-lethal ammo

**Seen in the files** (2026-12-25), not tested in game by us. The ammo that "Bird in the Hand" hands out is probably these three ordinary ammo items, each with its own
name and its own limit in the item catalog (`catalog_sp`):

| Item | Code | Game's name | Most you can carry | Guns that list it |
|---|---|---|---|---|
| `ammo_pistol_rubber` | 0xC2A7045A | Rubber Pistol Ammo | 100 | Klose K17, Girardi ES9, Scorpio Nipper .38 |
| `ammo_rifle_rubber` | 0x30240037 | Rubber Assault Rifle Ammo | 300 | Duke 556 |
| `ammo_sniper_non_lethal` | 0x8328416B | Sniper Rifle Non-Lethal Ammo | 80 | Laird 350 |

- The guns are the ones whose `weaponinfo.zmt` (`packs.rpf/packs/base/data/weapons/weapon_metadata.rpf/<weapon>/`) has a second ammo block with that code. No other
  gun in that archive lists any of the three. These five need no change to the weapon data.
- There is a fourth, `ammo_shotgun_bag` (0x3DF292D0, bean bags by its name): the second ammo block of the pump-action shotgun (Fortune & Son Moreland 850), and in the catalog, but the
  game's text has no name for it.
- Ammo box models exist for pistol, assault rifle and shotgun (`prop_am_pu_ammo_box_*_nonleth_01a`), and `data.rpf/data/ai/entityinteractiondata.zmt` has pickup
  entries for those three. The sniper ammo has neither.
- `ammunation_menu_scenes.zmt` (`parseddata_final.rpf`) has an entry for the rubber pistol ammo right after the normal pistol ammo. *Guess:* it was once meant to
  be sold at Ammu-Nation. The rifle and sniper items have none.
- The text tables hold "Load Non-Lethal Ammo" (0x43E45B70) and "Load Lethal Ammo" (0x8F2BF1FE).
- None of the three codes is in the scripts `coastguardraid` or `coastguardstealhelis`, so the ammo gets to the player some other way. *Guess:* through a separate
  mission inventory, which would also explain why it's gone afterwards.
- The mission's own dialogue says that enough hits can still kill.

Mods by others: "Rubber Ammo" (fakenatty, for Kerosene) brings these rounds to freeroam; "Rubber Bullets - Travmat" (Ivan Larin, for VISE) adds two rubber-bullet guns of its own.

## Car stickers

**Tested in game** (2026-12-22, VODKA 0.9.0-rc.1, on three spawned cars: banshee, buffalo, sultan). The mod shop's
stickers are ordinary vehicle parts: a car has named slots and each holds one part. Natives, names from VISE's table:

| Native | Hash | Arguments |
|---|---|---|
| `_ADD_MOD_ITEM_TO_VEHICLE` | 0xF8D9720AB9633C40 | vehicle, part |
| `_REMOVE_MOD_ITEM_FROM_VEHICLE` | 0xBAF45734DD937C4E | vehicle, part (not called in our test) |
| `_GET_CURRENT_MOD_ITEM_IN_SLOT_ON_VEHICLE` | 0x5F92584040AFFA8B | vehicle, slot; returns the part, or 0 |

ViceHook's `getVehicleParts`, `addVehiclePart` and `removeVehiclePart` cover the same. A new part replaces the one in
its slot, and shows on the car.

The slots and parts are in `packs.rpf/packs/base/data/vehicles/vehicle_metadata.rpf/_common/`, in
`modshop_styling_sticker_recipes.zmt` and `sticker_packs_recipes.zmt` (`<slot>`, and the part in `_0x8E6612BF`).
356 slot and part pairs in 13 slots. We tried up to 12 a slot, 95 in all; 87 went on, the same ones on all three cars:

| Slot | Parts in the files | Tried | Went on |
|---|---|---|---|
| 0x574AC2CD | 124 | 12 | 4 |
| 0xAE6293FD | 106 | 12 | 12 |
| 0x0E13A5CB | 35 | 12 | 12 |
| 0x1E262ED5 | 25 | 12 | 12 |
| 0x87367F06 | 24 | 12 | 12 |
| 0xD1588A4A (sticker packs) | 19 | 12 | 12 |
| 0x6C5A65DF | 11 | 11 | 11 |
| 0x6AE72F96 | 7 | 7 | 7 |
| 0x33E73700, 0x1EEFFD13, 0x35C9AA66, 0x47B41CB8, 0x5DEC4268 | 1 each | 5 | 5 |

- The 8 refused ones are all for 0x574AC2CD: `addVehiclePart` returned TRUE, but the slot kept its old part. Read the
  slot back rather than trusting the result.
- The single designs in `stickers.zmt` (8,322) are not parts: 40 of 40 were refused, and 20 of its 102 groups too. They
  are placed through a part that draws from a group: see the next section.
- Slot hashes are joaat of plain names: 0xE9E16D84 `stickers_bumper_rear`, 0x574AC2CD `stickers_windscreen_rear`,
  0xAE6293FD `stickers_windscreen_front`, 0xD1588A4A `stickerpack_override`.
- Stickers put on this way also came off cleanly with ViceHook's `removeVehiclePart` (banshee and sultan).
- **Not known yet:** whether the stickers stay after a save and a reload.
- Under VISE 0.9.7's ViceHook bridge, `worldGetAll` returned -1, and `VEHICLE::GET_CLOSEST_VEHICLE` called with
  (position, radius, 0, flags) crashed the game. For a list that works there, see "Listing the cars nearby" below. `spawnVehicle` works.

### Rear bumper stickers, one design at a time

**Tested in game** (2026-12-22, VODKA 0.9.0, banshee) unless marked otherwise.

- 84 cars have `stickers_bumper_rear` parts, usually two each, in the car's own `vehicleinfo.zmt` (banshee: 0xE4B96D98 and
  0x70C385AE). They are accepted like the parts above. Each shows a few small stickers, the same ones every time.
- **From the files:** the part names a placement (type `_0x86CDF3DF`), which names a layout preset (`sticker_layout_presets.zmt`:
  the spots on the bumper) and a group in `stickers.zmt` (almost always 0xC55DC900, 70 designs, or 0xF35124E6, 61).
- **Choosing the design:** a group is a plain array of design hashes in memory. Overwrite it, put the part on, and the stickers
  come from your list. The car keeps them after the array is put back (seen for about 30 seconds).
- **Shape has to match.** A spot's `_0x041EBD1D` / `_0x9F8B8007` must equal a design's `_0x8DE4F2EC` / `_0x718A6BBB`, or the spot
  stays empty. On the banshee's first part, (0,0) goes to the upper right, (1,1) to the lower right and (2,1) to the left side.
- **Any design in any spot:** the classes can be changed in memory too. Give each spot its own valid pair of classes, give the
  design you want there the same pair, and that spot shows that design. Seen on sultan, buffalo and banshee (all eight spots
  of one part, eight different designs).
- **The picture is stretched to the spot**, so set the spot's size to suit the design. Size and position are the spot's fourth and
  fifth u32, two half floats each. Size: low = repeats across, high = repeats up, so a bigger number is a smaller sticker (about
  30 x 120 for a long strip, 55 x 55 for a small square). Position: low = across (more negative is further right), high = up (bigger is higher).
  Moving and resizing both work on sultan and banshee. The outer spots can be round the corner: sultan's first spot is on the
  car's left side, by the rear wheel. The middle of the bumper is not the same number on every car.
- **Changing the stickers on a car that has the part already:** take the part off, wait (0.25 s works; less is not
  tested) and put it on again. With the part still on, adding it again changed nothing. A car can have about 150 parts, so give
  `getVehicleParts` a big enough array.
- **Hold the changes for 2 to 3 seconds.** The game reads these tables a moment after the part goes on. Putting the memory back
  after 0.4 s often gave the game's own stickers; after about 2.2 s the chosen ones stayed.
- **Sticker packs change the group.** With a pack part also on (slot `stickerpack_override`), the bumper draws from the pack's own
  group, and the same trick works there. Designs of other groups written into the bumper's or a pack's list did not show.
- Memory layout, u32 each. Placement (48 bytes): name, 0, preset, layout, design, category, group, then a half float (0x3400 = the
  file's `_0xA9EFF306`, 0.25). Spot (40 bytes): name, `_0x3C85972D`, then bytes `3, width class, height class, _0x80C88A97`.
  Design (88 bytes): name, 0, the texture's 64-bit name, ...; its two shape classes are the bytes at offsets 59 and 60.
  Eight of the 165 placements we looked at have another chance than 0.25.
- `_0xA9EFF306` is the chance that a spot stays **empty**. With 1.0 in memory all six parts tried (banshee, sultan, buffalo, two
  each) showed no stickers. With 0 every spot was filled on five of them; buffalo's second part stayed blank (reason not known).
- **The tables move while the game runs** (seen in game, 2026-12-24, VODKA 0.9.2: found once, somewhere else a little later in the same
  session, all 422 found again by a second search). An address found at the start of a session can't be kept: before each write, check that
  the game's own values are still there, and search again if they aren't.
- Shape classes seem to index a table: 250 for the spots with 100 for the designs, in memory, crashed the game when the part
  went on. The files use 0 to 4 for width and 0 to 3 for height.

## Owned cars: the ID behind each one

How to tell that a car in the world is *that* car of the player's, whatever was done to it since.

- **In the save (from 10 saves):** entry `_0x7E56D644` leads to `_0x7A47CB05` / `_0x7E56D644` / `_0x74B31BE3`, an array with one record per
  owned car. `_0x1B60404D` is a 32-bit ID: unique in every save, and the same car had the same ID in every save it was in (34
  cars). `_0x08CCB621` holds the car itself as bytes: u32 at 38 = the number of parts, then the part hashes from 42 on.
- **In the running game (tested in game, 2026-12-22, VODKA 0.9.0):** the scripts keep a record for an owned car that is in the
  world, in their own memory. Relative to the car's 16-byte entity handle in that record: the ID is at **-76** and the model hash
  at **+72**. Of 160 cars nearby only the owned one had its handle there, and the ID was the one from the save. It was the same
  standing next to the car and sitting in it.
- **Where that memory is:** 16 MB, base address in the pointer at game+0xABCE1E8 (read by the `sub rax, [rip+..]` at
  game+0x4BEAAB5). It is a garbage-collected heap, so look the record up again, don't keep its address. Some pages of it aren't
  committed. The handle is in there 10 to 20 times; the ID, the model and the handle together picked out one place.
- **The handle doesn't last.** After going 1.5 km away and back, the same car had a new handle, and the record had the same
  ID with the new handle in it. While the player was away, none of the 72 cars nearby had an ID.
- Parts alone work as a fallback only: two random cars of a model shared 60 to 75 % of their parts, two owned ones 19 and 43 %.
- **Not known:** when the record appears after a load, and whether cars that aren't registered ever get one.

### Listing the cars nearby without `worldGetAll`

Works under VISE's ViceHook bridge, where `worldGetAll` returned -1 up to 0.9.x. Tested in game: 160 to 176 vehicles within 300 m, 0.6 ms.

**VISE 1.0.0 has `worldGetAll`, but don't call it often** (tested in game 2026-12-25, VODKA 0.9.2, people list): one call took 21 ms right after
loading, and 100 to 120 ms on average with about 140 people around. Four calls a second took the game from about 20 to 12 frames a second. Under
ViceHook 0.34.0 one call took 1.6 ms. The itemset way took under 0.05 ms in VISE 1.0.0, with 18 people within 150 m. A plugin that tests for -1 and
otherwise uses `worldGetAll` gets slow with this update.

1. `CREATE_ITEMSET(TRUE)`
2. `_GET_ENTITIES_NEAR_POINT` (0xF9ACE1E1A64A83B4): position, radius, itemset, type. 2 = vehicles. 1 = peds (tested
   too: then `_GET_PED_FROM_INDEXED_ITEM`, 0xBF98232BC004EAAC). From the code, 3 should be objects (not tried). It returns the count.
3. `GET_INDEXED_ITEM_IN_ITEMSET(index, itemset)`, then `_GET_VEHICLE_FROM_INDEXED_ITEM` (0xE8C8E64C1A873751) gives the handle.
4. `DESTROY_ITEMSET`

From its code, `GET_PED_NEARBY_VEHICLES` fills an array the scripts' garbage collector owns, so a plugin's own buffer won't do.

### How big a car is

**Tested in game** (2026-12-22). `GET_MODEL_DIMENSIONS` (0x2FAB58182347222A) wants the full 64-bit model key, which `GET_ENTITY_MODEL`
(0x6DEF2C9A2589560C) returns when you read all 64 bits, and two 16-byte aligned vectors (it writes them with `vmovaps`). With the
32-bit hash it wrote nothing. Example: the Reclaimer pickup gives x -1.10 to 1.10, y -3.29 to 2.24, z -0.93 to 0.93.

### Asking for a real autosave

**Tested in game** (2026-12-22). `0xC558FB942845F764` (no arguments) writes the story autosave (SARC0015) to disk.
`_QUEUE_SAVEGAME_OPERATION(0)` returned 1 but no autosave file was written.

## Photo limit (32 per character)

**Seen in the code:** the checks below. **Tested in game:** with checks 1-3 raised to 64 the game saves photos past 32
(one character went to 41), but the gallery and camera still show only 32: see check 4.

- The photo list is 128 rows of `{u32 id, u32 tag}` (`0x1478CCE70`, count at `0x1478CDB80`), shared by both
  characters. **Each photo is two rows**: tag `0x8NN` (the 536x536 picture) and `0x4NN` (960x536), NN = `11`/`12` per
  character, so 128 rows are 64 photos, 32 per character. It's saved **in each story save slot** (JSAV entry
  `0x996EC08E`, rows `{"$0xf4e53011": id, "$0x475340b7": tag}`, the `0x8NN` row first, packed). The list it is cleared with a 0x400-byte memset (0x1428BE6D0) and loaded from a
  128-entry block (0x142885C30). On disk each photo is a file in the layer's `storage` folder (`GA411_<id>` /
  `GA412_<id>`, 318,580 bytes, plus `GA811_` / `GA812_` copies of 213,724 bytes).
- `_GET_CURRENT_NUMBER_OF_LOCAL_PHOTOS` (0x84E2FFF3873A9475), handler 0x143C092F0, counts the current character's
  entries (0x1428C0B10 -> 0x1428BDE10).
- **Check 1**, 0x1428C0AE6, in the function that hands out a new photo (0x1428C0AB0): `cmp eax,1Fh / ja` after the
  count: more than 31, no new photo. Pattern `31 c9 31 f6 e8 ?? ?? ?? ?? 89 c1 e8 ?? ?? ?? ?? 83 f8 1f 77 ??`.
- **Check 2**, 0x1428BD983, in the free-slot search (0x1428BD910): after `cmp eax,80h / je` (list full), counts the
  character's entries and refuses at exactly `cmp r9d,20h`. Pattern
  `3d 80 00 00 00 74 ?? 31 d2 4c 8d 05 ?? ?? ?? ?? 45 31 c9 45 31 d2 41 39 4c d0 04 41 0f 94 c2 48 ff c2 45 01 d1 48 39 d0 75 ?? 41 83 f9 20 75 ??`.
- **Check 3**, the maximum the scripts use: native 0x199A58B6202B1C44 (unnamed), handler 0x143C0B9E0, returns a fixed
  32: `mov qword ptr [rax],20h` at 0x143C0BA05. The `gamemodes` script (and `shared`, `saharadelivery`, `visitcow`,
  `gamemodes.story000`) compares the count with it and shows "Maximum photo storage capacity reached. The next photo
  taken will overwrite your last photo" (label 0xD71871FC). Pattern
  `48 8b 46 08 48 89 f9 48 c7 00 20 00 00 00 48 83 c4 28 5f 5e e9` (the `20` at +10).
- **Check 4**, the gallery's list: `0x1428C0D30` (native `0xFBD63755D7BFF6D3`) makes the current character's photo
  list with room for exactly 32 (`mov edx,20h` at 0x1428C0D66). Raised to 64, the gallery's storage bar counts to 64,
  but it still shows 32: the list only takes photos that are *loaded* (`0x1428BDF90`), and the game keeps loaded
  photos in a fixed table of **32 slots** (`0x1478CE560`, 12 bytes each; searched at `0x1428BF600`), used in over 160
  places, much of it written out once per slot. **So raising the checks alone
  doesn't show more than 32 photos per character**; past that, photos are saved on disk but can't be seen. **Tested in game.**
- **More than 32 works with a bigger table of your own** (2026-12-23, tested in game; this corrects the earlier "can't"):
  - The table is only *searched and cleared* in unrolled code in four functions: find a slot (`0x142898DD0`), clear the keys
    (`0x1428BE910`), release all (`0x1428BF280`) and reset (`0x1458207F0`). Replace those four with loops over a bigger table of your
    own, and point the code that computes `slot + 12*i` at it (`0x142898DB0`, `0x142899410`, `0x1428BE1C0`, `0x1428BE2B0`, `0x1428BF5D0`,
    `0x1428BF624`, `0x1428BF671`; the slot count byte is at `0x1428BF659`).
  - One load request takes at most 32 rows (`0x1428BEF20`): send a longer list in batches of 32.
  - The camera's limit, the gallery's list size, the storage bar and the 128-row list need the same treatment. The save block stays
    128 rows, so the ordinary save keeps 32 per character and the full list of IDs has to be kept beside it (the plugin uses VISE's
    data per save slot).
  - Seen in game: 63 of 63 photos of one character loaded in the gallery, and 126 photos back from one save after a restart. 63 is the
    plugin's own limit (126 pairs, 2 files each, below the 255 files where the game starts deleting unlisted ones).
  - Source: https://github.com/DarthPotato/more-photos (`src/morephotos.cpp`, `src/expanded.inl`).
- Raising checks 1-3 to 64 keeps both characters inside the 128-entry list; the list-full check stays.
- **Albums instead:** with the game closed, swapping a character's rows in every save slot's list (rebuilt with the
  GTA VI save editor's core) and moving the matching file pairs in and out of `storage` (keeping the rest outside it:
  near 255 files the game may delete unlisted ones) works: the album showed in the gallery in game.
- **In game, at save load:** the list's persistence object has a vtable at `0x1462FBD30`: entry +1 the export adapter
  `0x142885C00` (`add rcx,8; jmp 0x142885C90`), entry +2 the import adapter `0x142885C10` (`add rcx,8; jmp
  0x142885C30`); the block at rcx+8 is the 128 rows plus a u32 at +0x400. A plugin that swaps entry +2 (a pointer
  write) can rewrite the rows as a save loads; tested on a copy of real saves: the import came through it at save load
  (before plugin scripts start: install it when the plugin loads), and the next autosave saved the swapped list.
- The gallery's storage bar reads `UiGallery._storageCurrentValue`, `_storageTotal` and `_storageFull`
  (`data.rpf/data/ui/ui_content.rpf/phone/app_gallery/controls/gallery_app_storage_bar.zmt`).

Tip that found check 3: in vicerpf's script listings a native call reads `native native_<handler RVA>`, and text
labels are pushed as `push.i32 <signed decimal>`, so grepping the listings for a label's decimal value finds the
script that shows it, and the natives it calls just before.

## Criminal Profile (temperament)

**Seen in the code and files** (traced with the help of OpenAI's Codex; the key parts checked again against the
game); the parts marked so were **seen in game**. Builds on Kerosene's
[temperament notes](https://github.com/ACDevkit/Kerosene/blob/main/research/temperament/NOTES.md): the score is a
float at `+0x144` of each character's temperament object, clamped to [-100, +10], with tiers at -71 / -41 / -11
(Psycho, Violent, Hardened, Professional), and natives to read and set it.

- The game's own name is **temperament** (joaat `0xB3D8D3F0`; text keys `BLIP_EMOJI_TEMPERAMENT_01` psycho to `_04`
  professional, and `_IRREDEEMABLE`).
- **The scores** are in the *story* tuning file
  `pack/story000/story000.rpf/levels/americas/script_data.rpf/temperamenttuning.zmt` (60,960 bytes, 563 events),
  not the 7,040-byte `data.rpf/data/tune/temperamenttuning.zmt`. Each event record starts `{u32 event id, f32 weight,
  i32, i32, u32 ticker label, flags}`, in a 64-bucket map after a `DEFAULT` entry. Examples: `0xCE04A112` +1.0 with
  the "Non-Lethal" ticker (`0x69E37F77`, at +0x168C); knockout penalties `0x7F73652E` -0.5 (+0x24D4) and
  `0x295CE3AE` -2.0 (+0x1F9C); rider penalties `0x6B619C0B` -2.0 (+0x7850), `0x974E9ADD` -1.0 (+0x72A8),
  `0x18947A2C` -2.0 (+0x70F4).
- **Scripts submit the events**: native `0x708516B9C4A33070 (int character, int event, Entity victim)` (unnamed in
  ViceHook's list; 146 calls in `gamemodes.story000`). Handler 0x1444FC1C0 -> 0x14451CE00
  (`56 57 48 83 ec 28 4c 89 c6 89 d7 89 54 24 24`; ECX character, EDX event, R8 the victim) -> 0x1428493D0, which looks
  the event up (falling back to `DEFAULT`), adjusts the weight and adds it to the character's score at `+0x144`
  (0x142848A55).
- **Riders**: in `gamemodes.story000` at 0x2DA4F9..0x2DA5BC the script gets the victim's vehicle model and compares it
  with `eboost` (name64 0x8EA8FC103C513F9A) and `mobilityscooter` (0x3CBD42C50F146E14) before submitting its own
  penalty: hitting e-bike and mobility-scooter riders has dedicated events. Bicycles, motorcycles and e-scooters:
  being traced.
- **Knockouts**: the script tests `WAS_PED_KNOCKED_OUT` and submits `0x7F73652E` or `0x295CE3AE` (and other events
  in melee handling) depending on the victim's class (civilian, gang, law, criminal; fleeing, cowering). *Which*
  branch a knocked-out witness who is calling the police takes is not worked out yet.
- Two ways to exempt events: a data change (set those events' weights to 0 in the story tuning file, which applies to
  every case of that event), or a ViceHook detour at 0x14451CE00 that drops chosen events only for chosen victims (a
  witness who is reporting, a rider). The second one is built and works in game:
  [fair-profile](https://github.com/DarthPotato/fair-profile).
- **The partner gets a copy, seen in game** (2026-12-23, from a log of normal play): when Jason and Lucia are together, an event for one
  is followed 0.04 to 0.16 s later by the same event for the other, through a second native: `0x4049F64BD9922282 (int character,
  int event, float amount)` -> 0x14451CE40, which adds the given amount instead of the table's weight. Of 14 copies, 12 had the
  first event's own weight, penalties (killing a cop, -2.0 for both) and rewards alike; two rewards were copied with 0. A mod that only watches the first native
  misses these. Story scripts use the second native too. *Not known:* what decides that the two are together.
- The amount added isn't always the weight: +0.25 also came out as +0.38, +1.0 as +1.5, and a copied -2.0 as -0.5. *Not known* why.

- **Cops, tested in game** (2026-12-22, VODKA 0.9.0): a spawned patrol cop (`s_m_x_bv_policeambient_00`) is in the relationship group
  `COP` (0xA49E591C). Killing one submitted 0xB3D93F4F (-2.0, knocked out first) or 0x28F93EFB (-2.0). Killing a civilian gives
  0xB3D93F4F too, so the event alone doesn't tell a cop from anyone else: look at the victim's group.

## Radio: song repeats, hidden stations, locked songs

From a plugin idea we dropped (2026-12-23). **Seen in the code and files** unless marked otherwise; none of it was tried in the running game.

### Why songs seem to repeat

The shuffle works; the song lists are short. To choose the next song (0x141140970), the game takes a random one from the station's open
lists and rejects it if it is:

- queued already,
- among the last `min(history, songs - 2)` songs played there, or
- by an artist heard in the last N songs (station record +0x38; 6 on most stations, 5 on Circoloco).

If nothing passes, it falls back on an old song from the history (0x14245F000). The history length is set per station and per kind of
list (0x14133AF30 reads it from the station's record; 16 if it isn't given). Songs open from the start, and how many the station remembers:

| Station | Songs | Remembers | | Station | Songs | Remembers |
|---|---|---|---|---|---|---|
| Flash FM | 73 | 64 | | Cocoteo FM | 28 | 23 |
| Vice City FM | 69 | 60 | | Circoloco Records | 27 | 11 |
| V-Rock | 54 | 43 | | Leonida Jazz Radio | 25 | 19 |
| VCRR | 46 | 30 | | Radio La Ola | 25 | 22 |
| Dirty South Classics | 39 | 25 | | Back Country Radio | 24 | 18 |
| Honey FM | 36 | 30 | | Gloriana Blues Radio | 23 | 19 |
| Emotion 98.3 | 34 | 25 | | The Chamber 106.6 | 21 | 18 |
| Stockyard FM | 34 | 25 | | Thrillbilly Mud Club | 20 | 15 |
| AfroBank FM | 31 | 28 | | Kaleidoscope FM | 18 | 14 |
| | | | | Symphony FM | 14 | 10 |

So a longer history would only help much on Circoloco, VCRR and Dirty South Classics.

**Checked in 26 save files from one player:** the history is saved (entry 0x9EB34864: per station, one list for each kind; songs are
0x2BE42A81). No station had a song twice in it, and the order looks close to random from save to save. Some lists that aren't songs do
loop: one VCRR list (0x20E2BCB0) had the same 5 clips three times round in 16 plays. *Guess:* clips like these are what people hear
repeating. We don't know what they are.

### Hidden and locked stations

- Radio manager: `*(base + 0xAB5CDF8)`. +0x40 station pointers, +0x840 how many, +0x964 how many are on the wheel, +0x978 set to 1 to have
  the wheel rebuilt.
- Station +0x360 is its record: a byte 0x10, then a u32 of flags at +1 with two bits a field (0 no, 1 yes, 2 not set), joaat of the name at +8.
  Field 1 (bits 2-3) is locked, field 2 (bits 4-5) is hidden. The wheel shows the stations that are neither.
- The game's own setters take (record, bool): locked 0x142460AB0, hidden 0x142460AF0. The zones that show a local station call them too.
- Of the 24 named stations only Thrillbilly Mud Club is hidden (shown near the club) and only The Vault is locked. The Vault has a native,
  `_UNLOCK_RADIO_STATION` 0xEE3CB3E2D33ED8E3. [Scorpion Radio Stations](https://vicemods6.com/mods/opensource/scorpion-radio-stations)
  already puts both on the wheel.

### Locked songs

Each station has several track lists, and 94 lists (songs, talk, news) start locked. Natives, both with (station, list):
`UNLOCK_RADIO_STATION_TRACK_LIST` 0x244BE52884A66C63 and `LOCK_RADIO_STATION_TRACK_LIST` 0x22D9B7EEC3D13712;
`_IS_RADIO_STATION_TRACK_LIST_UNLOCKED` 0xF1FD815062F68265 reads it. Nearly all the locked song lists are named in the story's flow file
(`story000.rpf/levels/americas/script_data.rpf/flow_core.zmt`), so they belong to story progress and unlocking them all early can spoil
things. Seven V-Rock lists aren't in it: the script `gamemodes.story000` unlocks those, on checks we couldn't name.

## What a native call costs a plugin

**Measured in game** (2026-12-23, game 1.0.2.1, VODKA 0.9.0 and larp-more-better, one PC, 50 to 200 calls in a row).

- **The price is set anew at each start of the game.** With ViceHook 0.31.0, every native took about the same, the trivial ones too:

  | Start | One native |
  |---|---|
  | VODKA, six starts | 0.8 to 1.2, 2.0 to 2.5, 2.5 to 3.7, 3.3 to 4.3, 10.9 to 13.8, 20.7 to 28.4 us |
  | larp-more-better | 2.3 to 3.4 us |
  | VODKA with VISE 0.9.7's ViceHook bridge | 0.5 to 1.0 us |

- **Why (from ViceHook's code, and measured in two of the starts):** before each native, `nativeLockHeld` looks up the thread's TLS block and
  asks `VirtualQuery` whether it can be read. `VirtualQuery` sizes the whole region around the address, so the bigger that heap block, the
  slower. 60 to 68 KB: 0.6 to 1.0 us of 0.8 to 1.2. 288 KB: 1.9 to 2.3 us of 1.9 to 2.5. That the slow starts had a much bigger block is likely, not measured.
- **What it means for a plugin:** a loop over everyone nearby in one frame is fine in one session and a stutter in the next. Ours asked about
  every loaded ped (about 290, three to four natives each) four times a second: 3 to 5 ms each time in fast sessions, 14 to 30 ms in slow ones.
  Spread such work over frames and stop by **time** (0.1 ms a frame), not by a number of peds.
- `getPluginTime` (ViceMenu's Mods page) shows it per plugin. Look at the highest frame as well as the average, and restart the game a few times.
- `GetFileAttributesEx` and opening a file each frame or second also show up there. Ask rarely, and keep a log file open (shared for reading).

## When a plugin is reloaded or unloaded (VISE 0.9.9)

**VISE 1.0.0 changed this:** its notes say the unload handlers run on the script thread now, with natives allowed. The points below are for older
versions, and a plugin that also has to work there still needs them. Three plugins with hooks and open menus came through a reload on 1.0.0.

From VISE's source, and seen in game (2026-12-24, VODKA 0.9.2) where it says so.

- **VISE's ViceHook bridge reloads plugins on a thread of its own while the game goes on.** It refuses natives in the unload handler and frees
  the DLL right after. ViceHook itself runs the handlers on the script thread. A plugin with a hook in the game's code must make sure
  that no thread is inside the hook, or about to be, before the handler returns.
- **Writing a hook's bytes back in one go isn't safe while other threads run the code** (an offline test crashed on it). What held: write a jump to itself
  (`EB FE`) at the door, wait a moment, write the rest, then the door.
- **A worker thread that keeps the DLL loaded blocks the reload** (seen in game). While it holds a module reference, `LoadLibrary` gives the old
  copy back, `DllMain` doesn't run again and the new copy never starts. Stop the thread and wait for it in the unload handler, not in `DllMain`.
- **Kerosene looks once a second whether an addon's DLL is still there** and calls its tick until then (seen in game: an access violation, which
  Kerosene caught). Take it back in the unload handler: `register_tick(ctx, nullptr, nullptr)`.

## Jason's House (Chapter 1 safehouse)

**Seen in the files.** Key Lento, interiors `KY35_HSE_1_GFA_BESPOKE` and `KY35_LOK_1_BESPOKE` (about -2351.6, -5522.8,
8.4). The attack (mission script `billionairehouseattack`) leaves separate map pieces: `ky_35_ky_35_playerhouse_aftermath`,
`billionaire_house_fire`, `policetape`, repair stages for the roof, slats and steps (`ky_metadata.rpf` under
`levels.rpf/levels/americas/map/environment/island_01/tr_tropics/tr_kyl/`), burnt interior and minimap versions
(`ky35_hse_1_gfa_bespoke_burnt_a/b`), and audio map swaps (`ky35_playerhouse_aftermath_occ_region_*`). Which of
them the story turns on is not known yet.

## License

These notes: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (share and adapt, with credit). Game names,
hashes and addresses are facts about the game; GTA VI belongs to Rockstar Games, and this project isn't affiliated
with Rockstar Games or Take-Two.
