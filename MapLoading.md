See also the [list of maps](MapList).

# Map Grid
All maps in the game are laid out on a giant grid. Typically, to load a map, the game doesn't refer to it by ID, but gives the destination coordinates and looks up the corresponding map ID in a table.

The grid is divided into cells, and each cell can be assigned a map ID. One cell is 640 units wide on the X and Z axes.

Rather than a true 3D grid, there are effectively five "layers". Each layer is a 2D grid covering the X and Z axes. The destination Y position is ignored when looking up the map ID. Instead, the destination coordinates include a layer ID, which ranges from -2 to 2 inclusive. You can move between layers by warps or by loading zones (eg crawling through the tunnel to the ThornTail Well).


## globalma.bin
This file tells where each map is located on the global map grid.

Offset|Type  |Name |Note
------|------|-----|----
000000|s16   |x    |Global X coordinate
000002|s16   |z    |Global Z coordinate
000004|s16   |layer|Range -2 to 2, cast to s8
000006|s16   |map  |Map ID found here; if < 0, marks end of list.
000008|s16[2]|link |Linked map IDs

The coordinates given here are for the map's origin, which is defined in its `MAPS.bin` entry.

The two linked map IDs are used to improve load times. If an entry is not 0xFFFF, that map's romlist will be loaded when the player is in this map. eg the objects in `swapholbot` are loaded when the player is in `swaphol` and vice versa. (Curiously, `dragrock` has itself listed here.)

At startup, the game reads this table and the `MAPS.bin` entries to build the full grid, which is then used to determine which map, and which block within that map, appears in each cell. If the player enters a cell with no block assigned, they will be stuck in place and forced to reset the game.

`globalmap.bin` appears to be an older version of this file, possibly in a different format as its length doesn't divide nicely by 12.


## MAPS.bin and MAPS.tab
These files define the block grids for each individual map.

MAPS.tab contains one entry for each map:

Offset|Type  |Name      |Description
------|------|----------|-----------
000000|s32   |infoOffset|Offset of map info
000004|s32   |blockTable|Offset of map block list
000008|s32   |rects1    |rects that somehow define visible regions
00000C|s32   |rects2    |more rects
000010|s32   |rects3    |more rects
000014|s32   |rects4    |more rects
000018|s32   |listSize  |a FACEFEED header which gives the size to allocate for the romlist

Each field is an offset into MAPS.bin.

- In the kiosk demo version, the romlist is in MAPS.bin following the FACEFEED header. In the final version, it's moved to an external file, with only the FACEFEED header left in MAPS.bin. The header's uncompressed size tells the game how much memory to allocate before it loads the file.

### infoOffset
Location of a structure defining the basic map geometry:

Offset|Type  |Name     |Description
------|------|---------|-----------
000000|u16   |width    |Number of columns
000002|u16   |height   |Number of rows
000004|u16   |originX  |Which column is the origin
000006|u16   |originY  |Which row is the origin
000008|?     |?        |Some (all?) maps have additional data here

The origin is used when placing this map on the global grid. For example if a map is at global coordinates 100, 100, and its origin is 2, 3, then its upper left block will be placed at global coordinates 98, 97. There does not necessarily need to be a block at the origin.

### blockTable
Location of the list of blocks that make up this map.

Each entry is 32 bits:
```
unk1  = block >> 31;
mod   = (block >> 23) & 0xFF; //mod index
sub   = (block >> 17) & 0x3F; //submod index
unk2  = block & 0x1FF;
```

If `mod` is 0xFF, the cell is empty. Otherwise, it's used as the index into the directory table to locate the [modXX](MapLoading#modxxzlbbin-and-modxxtab) file for this block.

`sub` is somehow used to select a sub-block from within the `modXX` file. eg if mod=1, sub=2, the block name is `mod1.2`.


## modXX.zlb.bin and modXX.tab
These files contain the actual polygons that make up each map block.

The XX is derived from the map's index into the directory list:

```
const char *name = mapDirName[mapIdx];
int id = mapIdx;
if(id >= 5) id += 1;
sprintf(modBinPath, "%s/mod%d.zlb.bin", name, id);
sprintf(modTabPath, "%s/mod%d.tab", name, id);
```

(the actual code is structured differently but functionally identical. `mapDirName` is listed in the [Map List](MapList#directory-list).)

In addition to the files in each map's directory, there are also several `modXX.zlb.bin` files in the disc root. A few of them have corresponding `.tab` files. These appear to be unused.

The list of map resource files includes `BLOCKS.bin` and `BLOCKS.tab`, but the function responsible for loading them ignores those names and loads these files instead.

The `.tab` file is an array of offsets. If an offset's high byte is 0x10, it's used, and the lower 3 bytes are the offset into the `.bin` file of that block. Otherwise, this entry is empty.
(XXX the high byte is flags to force loading from one map or the other like with other assets. Still not sure how that works...)

The file `TRKBLK.tab` contains one s16 per map directory. The value here is added to the map's block numbers. For example, ThornTail Hollow is directory `0x0C`, and the 12th value in this table is `0xFD`, so that value is added to the block indices. Indeed, in `swaphol/mod13.tab`, the first 253 entries are empty. This is probably a holdover from an older map system. (TRK here stands for track, according to some debug messages, so perhaps this dates back to Diddy Kong Racing?)

At each of the given offsets in the `.bin` file is a ZLB-compressed structure defining the map geometry. It begins with a header:.

Offset|Type           |Name         |Description
------|---------------|-------------|-----------
000000|undefined4	  |unused       |set from MapBlock:return0_80060b90(); XXX confirm unused
000004|ushort	      |flags_0x4    |40=need init hits? (cleared by `initHits`)
000006|?              |             |
000008|int	          |length       |file size
00000c|?			  |             |
00004c|undefined*	  |ptr_0x4c     |optional; relates to hit detection
000050|undefined*	  |ptr_0x50     |optional; relates to hit detection
000054|Texture*       |textures     |optional; texture IDs, changed to pointers on load
000058|undefined*	  |vtxs         |vertices used in the map geometry
00005c|undefined*	  |colors	    |
000060|vec2s*   	  |texcoords    |
000064|Shader*   	  |shaders      |
000068|DisplayListPtr*|dlists       |[display lists](Models#displaylistptr) used to render the map
00006c|?		      |             |
000070|HitsBinEntry*  |hits         |data from HITS.bin, size from HITS.tab; 0 in file
000074|undefined4	  |hitField_74  |set to 0 in `initHits`
000078|undefined*[3]  |renderInstrs |[render instructions](Models#render-instructions) - 3rd is for water
000084|u16[3]		  |nRenderInstrs|# bytes
000090|u16            |nVtxs        |
000092|?              |             |
000094|u16            |nColors      |
000096|u16            |nTexCoords   |
00009c|ushort	      |nHits        |count for field 0x70
00009e|undefined2	  |hitField_9e  |set to 0 in `initHits`
0000a0|byte	          |nTextures    |count for field 0x54
0000a1|byte	          |nDlists      |count for field 0x68
0000a2|byte	          |nShaders     |count for field 0x64
0000a3|byte		      |?            |probably count or padding
0000a4|char[?]        |name         |eg "mod16.0"; size guessed from OBJECTS.bin

- Fields marked as "optional" can be zero, meaning unused.
- Pointer fields are stored as an offset into the file and are converted to pointers when loaded.
- changing fields 0x4C, 0x50 can cause you to fall through the ground.
- removing `HITS.bin` doesn't prevent the game from running, but makes you unable to climb ledges.


## VOXMAP
Each map directory contains `VOXMAP.bin` and `VOXMAP.tab`. Their purpose is unknown. Replacing the ones in `swaphol` with those of `warlock`, or removing them entirely, doesn't have any noticeable effect.


# Objects
In addition to the geometry, each map contains objects (sometimes called actors).

## romlist
Each map has a [romlist file](Romlist) used to define the objects found on the map.


## OBJINDEX.bin
An array of one s16 per object ID. This maps the IDs given in `romlist` files to indices into `OBJECTS.bin`. Unused entries map to `-1`.

A `romlist` can use negative object IDs to bypass this mapping. (This is not a bug; the game explicitly checks for this case. This applies to most such index mapping, not only objects.)

It's not clear why this mapping is done. It makes sense for other assets such as models, where each map has its own copy (the mapping tells which asset ID is at which entry in the map's file); perhaps at one time, each map had a copy of `OBJECTS.bin` as well?


## MODELIND.bin
Just like `OBJINDEX.bin`, this maps model IDs to different model IDs, but this time each map has its own file. Again, a model ID can be negative to prevent remapping.


# MAPINFO.bin
This file contains the name, type, and some unknown parameters for each map. This info is mostly unused by the game.

Offset|Type    |Name   |Note
------|--------|-------|----
000000|char[28]|name   |Null-padded but not terminated
00001C|u8      |type   |Map type
00001D|u8      |?      |Always 6
00001E|u16     |objType|Unused

* **name**: Would be displayed in a debug menu; unused in final version.
* **type**: Type of map:
    * 0: Normal map
    * 1: Normal submap (unsure what's different about this)
    * 2: Special map (unused, deletes all objects when loaded)
    * 3: Special submap (unused, deletes all objects when loaded)
    * 4: Special map (Arwing levels, title screen, world map)
* **objType**: Not used. In previous versions, was an ObjDef ID to use as the player object instead of Sabre/Krystal.

Refer to the [list of maps](MapList) for values.
