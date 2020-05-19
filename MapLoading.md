See also the [list of maps](MapList).

# Map Loading Procedure
To load a map, the game typically doesn't reference it by ID, but by its
global coordinates. Trying to swap one map for another results in the game
crashing, loading the original map with missing assets, or loading the new
map then immediately unloading it and loading the original.

Most likely one of the files `MAPS.bin` and/or `globalmap.bin` contain the
mapping of coordinates to map ID.

The following files are involved in map loading:

* /globalma.bin
* /MAPINFO.bin
* /MAPS.[bin,tab]
* /OBJINDEX.bin
* /[map name].romlist.zlb - [list of objects](Romlist) to place on each map.
* /[map name]/ANIM.[BIN,TAB] - the [animations](Animation) for characters on this map
* /[map name]/ANIMCURV.[BIN,TAB] - related to animations
* /[map name]/modXX.[zlb.bin,tab] - unknown
* /[map name]/MODELIND.bin - maps model IDs to different IDs
* /[map name]/MODELS.[bin,tab] - the [3D models](Models) for objects on this map
* /[map name]/OBJSEQ2C.tab - unknown
* /[map name]/OBJSEQ.[bin,tab] - probably related to scripting?
* /[map name]/TEX[0,1].[bin,tab] - the [textures](Textures) for objects on this map
* /[map name]/VOXMAP.[bin,tab] - unknown, probably related to map "cells"

XXX where is the actual map geometry?

## globalma.bin
This file contains some sort of 2D region information for each map.

Offset|Type |Name |Note
------|-----|-----|----
000000|s16  |x    |
000002|s16  |y    |
000004|s16  |val  |range -2 to 2, cast to s8
000006|s16  |idx  |if < 0, marks end of list.
000008|s16  |x2   |
00000A|s16  |y2   |

`globalmap.bin` appears to be an older version of this file, possibly in a different format as its length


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
Unknown. The XX is derived from the map's index into the directory list:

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
