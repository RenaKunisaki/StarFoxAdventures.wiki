See also the [list of maps](MapList).

# Map Grid
All maps in the game are laid out on a giant grid. Typically, to load a map, the game doesn't refer to it by ID, but gives the destination coordinates and looks up the corresponding map ID in a table.

The grid is divided into cells, and each cell can be assigned a map ID. One cell is 640 units wide on the X and Z axes.

Rather than a true 3D grid, there are effectively five "layers". Each layer is a 2D grid covering the X and Z axes. The destination Y position is ignored when looking up the map ID. Instead, the destination coordinates include a layer ID, which ranges from -2 to 2 inclusive. There is presumably no way to move between layers other than by warps.


# Map Loading Procedure
The following files are involved in map loading:

* /globalma.bin
* /MAPINFO.bin
* /MAPS.[bin,tab]
* /OBJINDEX.bin
* /[map name].romlist.zlb - [list of objects](Romlist) to place on each map.
* /[map name]/ANIM.[BIN,TAB] - the [animations](Animation) for characters on this map
* /[map name]/ANIMCURV.[BIN,TAB] - related to animations
* /[map name]/modXX.[zlb.bin,tab] - map geometry and structure
* /[map name]/MODELIND.bin - maps model IDs to different IDs
* /[map name]/MODELS.[bin,tab] - the [3D models](Models) for objects on this map
* /[map name]/OBJSEQ2C.tab - unknown
* /[map name]/OBJSEQ.[bin,tab] - probably related to scripting?
* /[map name]/TEX[0,1].[bin,tab] - the [textures](Textures) for objects on this map
* /[map name]/VOXMAP.[bin,tab] - unknown, probably related to map "cells"

## globalma.bin
This file contains some sort of 2D region information for each map.

Offset|Type |Name |Note
------|-----|-----|----
000000|s16  |x    |
000002|s16  |z    |
000004|s16  |layer|range -2 to 2, cast to s8
000006|s16  |idx  |if < 0, marks end of list.
000008|s16  |x2   |
00000A|s16  |z2   |

`globalmap.bin` appears to be an older version of this file, possibly in a different format as its length doesn't divide nicely by 12.


## MAPINFO.bin
This file contains the name and four unknown parameters for each map.

Offset|Type    |Name |Note
------|--------|-----|----
000000|char[28]|name |null-padded but not terminated
00001C|u8      |?    |
00001D|u8      |?    |
00001E|u8      |?    |
00001F|u8      |?    |

Refer to the [list of maps](MapList) for values.


## MAPS.bin and MAPS.tab
MAPS.bin contains unknown data assumed to be pairs of s16. MAPS.tab gives the offset of the beginning of each entry. There are 820 entries.

- 820 divides into: 1, 2, 4, 5, 10, 20, 41, 82, 164, 205, 410, 820
- 821 is a prime number, so it's unlikely that the terminating 0xFFFFFFFF counts as an entry.
- The game seems to treat maps.tab as groups of 7 entries.

Some of the entries are [compressed](Formats#FACEFEED), indicated by the first 4 bytes being `FA CE FE ED`. It's not clear how the game knows that this isn't the actual data; the high bits of entires in `MAPS.tab` aren't used as flags.


## OBJINDEX.bin
An array of one s16 per object ID. This maps the IDs given in `romlist` files to indices into `OBJECTS.bin`. The purpose of this mapping is unknown. Many entries map to `-1`.

A `romlist` can use negative object IDs to bypass this mapping. (This is not a bug; the game explicitly checks for this case.)


## MODELIND.bin
Just like `OBJINDEX.bin`, this maps model IDs to different model IDs, but this time each map has its own file. Again, a model ID can be negative to prevent remapping.


## modXX.zlb.bin and modXX.tab
Map geometry and structure.

The XX is derived from the map's index into the directory list:

```
const char *name = mapDirName[mapIdx];
int id = mapIdx;
if(id >= 5) id += 1;
sprintf(modBinPath, "%s/mod%d.zlb.bin", name, id);
sprintf(modTabPath, "%s/mod%d.tab", name, id);
```

(the actual code is structured differently but functionally identical.)

In addition to the files in each map's directory, there are also several `modXX.zlb.bin` files in the disc root. A few of them have corresponding `.tab` files. These appear to be unused.

The list of map resource files includes `BLOCKS.bin` and `BLOCKS.tab`, but the function responsible for loading them ignores those names and loads these files instead.

The .bin file begins with a header:

Offset|Type           |Name         |Description
------|---------------|-------------|-----------
000000|undefined4	  |unused       |set from MapBlock:return0_80060b90(); XXX confirm unused
000004|ushort	      |flags_0x4    |40=need init hits?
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
000074|undefined4	  |hitField_74  |set to 0 in initHits
000078|undefined*[3]  |renderInstrs |[render instructions](Models#render-instructions) - 3rd is for water
000084|u16[3]		  |nRenderInstrs|# bytes
000090|u16            |nVtxs        |
000092|?              |             |
000094|u16            |nColors      |
000096|u16            |nTexCoords   |
00009c|ushort	      |nHits        |count for field 0x70
00009e|undefined2	  |hitField_9e  |set to 0 in initHits
0000a0|byte	          |nTextures    |count for field 0x54
0000a1|byte	          |nDlists      |count for field 0x68
0000a2|byte	          |nShaders     |count for field 0x64
0000a3|byte		      |?            |probably count or padding
0000a4|char[?]        |name         |eg "mod16.0"; size guessed from OBJECTS.bin

- Fields marked as "optional" can be zero, meaning unused.
- Pointer fields are stored as an offset into the file and are converted to pointers when loaded.
- changing fields 0x4C, 0x50 can cause you to fall through the ground.
- changing the data referenced at 0x78 can cause graphical glitches in the tunnel with the Queen EarthWalker, or crash Dolphin
