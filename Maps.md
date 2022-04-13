Maps are one of the most important and most complex subsystems in the game. They define the world that the player navigates.

Internally, the game sometimes refers to maps as "tracks", since this engine was originally developed for Diddy Kong Racing.

# See Also
* [List of maps](MapList)
* [Romlist files](Romlist) - defines placement of objects in a map
* [WARPTAB.bin](Warptab) - defines warp points


# Layers
There are five layers of map grids, which maps are placed on to create a game world. The only way to move between layers is via warps or scripted events.

- Layer -2: Deep underground; contains only the DarkIce Mines boss arena.
- Layer -1: Underground; contains a few caves.
- Layer 0: Surface; contains most maps.
- Layer 1: Surface; contains Drakor boss arena and ThornTail shop.
- Layer 2: Space; contains Arwing levels.

Since the grids do not contain any height information, the choice of layer for a map is arbitrary. Layers -1 and 1 are used to allow one map to be placed over/under another; layers -2 and 2 are most likely used to prevent the other layers from being too large.


# Map IDs and Directories
Each map can be referred to by its Map ID or its Directory ID. The game uses these IDs in various places, which can be confusing. A table which gives the corresponding Map ID for each Directory ID is embedded in the executable.

The Directory ID is an index into a list of directory names. Several unused indices point to the name `animtest` or to names of directories that are missing or empty. This directory contains the map's assets.

In many cases, such as save files, instead of specifying a map ID, the game specifies a set of global coordinates and a map layer.


# Coordinate Systems
Several coordinate systems are used by various parts of the game:

* Global Coordinates: Used by objects in RAM, the player's saved location, etc. These specify an exact location within a map layer, and are usually paired with a layer number.
* Global Grid Coordinates: Equal to Global Coordinates, but with X and Z each divided by 640 and truncated to integer. Y is often omitted.
* Map Coordinates: Used by [romlist](Romlist) entries.
* Map Grid Coordinates: Equal to Map Coordinates, but with X and Z each divided by 640 and truncated to integer.


# Assets
Each map's directory contains the following files: (Note the inconsistent use of case)

* `ANIM.BIN`, `ANIM.TAB`: [Animation data](Animation)
* `ANIMCURV.bin`, `ANIMCURV.tab`: Animation curves
* `MODELIND.bin`: A table mapping model IDs to indices into `MODELS.tab`
* `MODELS.bin`, `MODELS.tab`: Character and object models
* `OBJSEQ.bin`, `OBJSEQ.tab`: Object animation sequence data
* `OBJSEQ2C.tab`: Assigns animation curves to object sequences
* `TEX0.bin`, `TEX0.tab`: [Texture](Textures) graphics (primarily for the map geometry)
* `TEX1.bin`, `TEX1.tab`: Texture graphics (primarily for character models)
* `VOXMAP.bin`, `VOXMAP.tab`: Voxel data, relates to camera, possibly unused

Each map contains a copy of every model, texture, and animation it uses. This improves loading times by reducing the amount of disc seeking needed.

Each map directory also contains at least one `modXX.zlb.bin` file and corresponding `modXX.tab`, where `XX` is a number. These contain the [map block models](Maps#block-model-data).

Several map directories also have unused `tab` files. There are also several `modXX.zlb.bin` and `modXX.tab` files in the disc root, which seem to be unused. In the Kiosk Demo version, there are also `modXX.bin` and `modXX.lzo` files.


# MAPS.bin
This file (and `MAPS.tab`) contain information about each map's layout.

`MAPS.tab` contains one entry for each map:

Offset|Type  |Name      |Description
------|------|----------|-----------
000000|s32   |infoOffset|Offset of map info
000004|s32   |blockTable|Offset of map [block list](Maps#block-list)
000008|s32   |rects1    |rects that somehow define visible regions
00000C|s32   |rects2    |more rects
000010|s32   |rects3    |more rects
000014|s32   |rects4    |more rects
000018|s32   |listSize  |a [FACEFEED](Formats#facefeed) header which gives the size to allocate for the [romlist](Romlist)

Each field is an offset into `MAPS.bin`.

- In the kiosk demo version, the romlist is in `MAPS.bin` following the FACEFEED header. In the final version, it's moved to an external file, with only the FACEFEED header left in `MAPS.bin`. The header's uncompressed size tells the game how much memory to allocate before it loads the file.
- The final version will still load a romlist from `MAPS.bin` if the external file is missing, but this is never the case. (TODO: check if any old romlists are left here.)


## infoOffset
Location of a structure defining the basic map geometry:

Offset|Type  |Name     |Description
------|------|---------|-----------
000000|u16   |width    |Number of columns
000002|u16   |height   |Number of rows
000004|u16   |originX  |Which column is the origin
000006|u16   |originY  |Which row is the origin
000008|?     |?        |Some (all?) maps have additional data here

The origin is used when placing this map on the [global grid](Maps#grids). For example if a map is at global coordinates (100,100), and its origin is (2,3), then its first block will be placed at global coordinates (98,97). There does not necessarily need to be a block at the origin, and the origin does not need to be within the specified rectangle.


## Block List
Each map is made up of one or more blocks, each of which has its own model. Each block is 640x640 units on the X and Z axes, and variable in height.

The file `MAPS.bin` contains a list of blocks for each map, which begins with a header:

Of|Type  |Name   |Description
--|------|-------|-----------
00|s16   |sizeX  |Number of blocks on X axis
02|s16   |sizeZ  |Number of blocks on Z axis
04|s16   |originX|X coord of origin block
06|s16   |originZ|Z coord of origin block
08|u32   |unk08  |
0C|u32[4]|unk0C  |rect related? 4 of these, 4 of those...
1C|s16   |nBlocks|Possibly tells amount of memory needed
1E|u16   |unk1E  |possibly flags

Following this header is `sizeX * sizeZ` `u32` values, each specifying one block:

```
unk1 =  val >> 31; //probably unused
mod  = (val >> 23) & 0x00FF;
sub  = (val >> 17) & 0x003F;
unk2 =  val        & 0x01FF;
```

If `mod` is 0xFF, there is no block here. Otherwise, if `mod` is >= 5, add 1 to `mod`. `mod` is then used to identify the file the block is in: `/%s/mod%d.bin` and `/%s/mod%d.tab`, where `%s` is the map's directory and `%d` is the `mod` number. Each `modXX` file contains the block models, where `sub` specifies which model to use.

The file `TRKBLK.tab` specifies an offset for each map. This file is an array of `u16` indexed by the map's directory ID. The offset found here plus the block's `sub` value gives the index into the `tab` file to use for this block.

Internally, the game refers to the files `BLOCKS.bin` and `BLOCKS.tab`. These files do not exist; the code that would read them instead reads the `modXX` files.


# Block Model Data
The `tab` file works like other `tab` files: it contains an array of `u32` values in which the highest 8 bits are flags (meaning currently unknown) and the rest are an offset into the corresponding `bin` file.

At the resulting offset in the `bin` file is a ZLB archive containing the block model, which has a similar format to character models:

Of|Type           |Name                   |Description
--|---------------|-----------------------|------------
00|u32            |unused00               |set from 80060b90 - XXX confirm unused
04|u16            |flags_0x4              |40=need init hits? 1=toggled on render
06|?              |                       |
08|s32            |length                 |file size
0C|Mtx43          |mtx                    |unsure; seems unused in file
3C|?              |                       |
4C|pointer        |GCpolygons             |invisible, used for hit detection; can be null
50|pointer        |polygonGroups          |related to hit detection; can be null
54|u32*           |textures               |[texture IDs](Textures)
58|vec3s*         |vertexPositions        |vertex coordinates
5C|u16*           |vertexColors           |vertex colors (RGBA4444)
60|vec2s*         |vertexTexCoords        |vertex texture coords
64|Shader*        |shaders                |defines how to render polygons
68|DisplayListPtr*|displayLists           |native display lists, referenced by render streams
6C|LineHit*       |linehits               |
70|HitsBinEntry*  |hits                   |data from HITS.bin, size from HITS.tab; 0 in file
74|?32            |?                      |set to 0 in initHits
78|BitStream*     |renderInstrsMain       |normal geometry
7C|BitStream*     |renderInstrsTransp     |transparent geometry, glow effects
80|BitStream*     |renderInstrsWater      |reflective geometry, water
84|u16            |nRenderInstrsMain      |stream size in bytes
86|u16            |nRenderInstrsTransp    |
88|u16            |nRenderInstrsWater     |
8A|s16            |yMin                   |related to bounds
8C|s16            |yMax                   |
8E|s16            |yOffset                |must be added to vertex Y positions
90|u16            |nVtxs                  |number of vertex positions
92|u16            |nUnk                   |guessed
94|u16            |nColors                |number of vertex colors
96|u16            |nTexCoords             |number of texture coords
98|u16            |nPolygons              |number of GCpolygons
9A|u16            |nPolyGroups            |number of polygon groups
9C|u16            |nHits                  |number of HITS.bin entries (0 in file)
9E|?16            |hitField_9e            |set to 0 in initHits
A0|u8             |nTextures              |number of textures
A1|u8             |nDlists                |number of display lists
A2|u8             |nShaders               |number of shaders
A3|u8             |                       |probably nSomething or padding
A4|char[11]       |name                   |size guessed from OBJECTS.bin; not used; eg "mod6.12"
AF|?              |                       |total struct size = 0xB8

(some names inferred from debug messages)

The three BitStream fields point to bit-packed render instructions that render the block's model:


## Render Streams
Each stream is a series of bit-packed opcodes and parameters (high bits first). Decoding is as follows: Read 4-bit opcode, execute, repeat.

Opcodes:

* 0: Unused, but does the same as 4
* 1: Select a texture and shader
    * Read index (6 bits)
    * Set the current shader to `block->shaders[index]`
* 2: Call a display list
    * Read index (8 bits)
    * If the current shader doesn't have the "hidden" flag set (or there is no current shader), call `block->displayLists[index]`
* 3: Change the vertex format for VAT 5
    * 1 bit: POS format (0:INDEX8, 1:INDEX16)
    * Character models have 1 bit for NRM format here; blocks do not.
    * if `(curShader.attrFlags & 2) != 0`:
        * 1 bit: COL0 size (0:INDEX8, 1:INDEX16)
        * else, this field is not present (0 bits)
    * 1 bit: TEX size (0:INDEX8, 1:INDEX16); applies to all enabled texture slots
        * If no shader, only TEX0 is used; otherwise, number of slots = `curShader.nLayers`
        * disabled slots are set to format 0 (NONE)
* 4: Read matrix data
    * 4 bits: number of matrices
    * 8 bits per matrix: index into matrix data
    * Unsure where the matrix data is, or where this data is written to (presumably somewhere in XF memory)
    * This opcode doesn't appear to be used for blocks, but is valid
* 5: End of stream
* Else: unused, probably behaves the same as others above

Each block is a separate model, but textures are all read from the map's directory and `TEXPRE.bin`.

Although a block's size is fixed at 640 units on the X and Z axes, there is nothing preventing a block from having geometry outside of this range; however, since only a small number of blocks are rendered at one time, geometry far beyond this range might spontaneously appear and disappear as the player moves around.


# Grids

## Individual Maps
The blocks listed in `MAPS.bin` are arranged into a rectangular grid, with dimensions specified by the list header. This defines how each block is placed relative to the map's origin.

The list header specifies which grid cell is the origin. Specifically, the coordinates 0,0,0 relative to this cell are the origin point. Many maps have the origin in a cell that does not contain a block, and a few have it outside the rectangle entirely.

The origin point is used as a reference for placing objects, as well as placing the map's blocks on the global map grid.

Many maps' rectangles are much larger than necessary, with the excess regions filled with empty blocks. Many also contain block IDs that aren't found anywhere on the game disc.

## Global Map Grid
The file `globalma.bin` places each map on one of five "layer" grids, assigning it an absolute position in the game world. These grids define how maps are placed relative to each other, and are used to translate global coordinates to map coordinates.

This file is an array of structs, which ends when `map < 0`.

Offset|Type  |Name |Note
------|------|-----|----
000000|s16   |x    |Global grid X coordinate
000002|s16   |z    |Global grid Z coordinate
000004|s16   |layer|Range -2 to 2, cast to s8
000006|s16   |map  |Map ID found here; if < 0, marks end of list.
000008|s16[2]|link |Linked map IDs

The specified map is placed on the specified layer grid such that its origin falls at the specified coordinates. Cells with no block are ignored, allowing maps to overlap.

The two linked map IDs are used to improve load times. If an entry is not 0xFFFF, that map's romlist will be loaded when the player is in this map. eg the objects in `swapholbot` are loaded when the player is in `swaphol` and vice versa. (Curiously, `dragrock` has itself listed here.)

`globalmap.bin` is an older, unused version of this file.


# Misc Files

## HITS.bin
Contains information about certain invisible interactive areas in maps. If deleted, the game will still work, but you won't be able to climb ledges.


## MAPINFO.bin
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
    * 1: Normal sub-map (unsure what's different about this)
    * 2: Special map (unused, deletes all objects when loaded)
    * 3: Special sub-map (unused, deletes all objects when loaded)
    * 4: Special map (Arwing levels, title screen, world map)
    * Only types 0, 1, and 4 are used, with the exception of one unused map which uses type 3.
* **objType**: Not used. In previous versions, was an ObjDef ID to use as the player object instead of Sabre/Krystal.


## VOXMAP
Each map directory contains `VOXMAP.bin` and `VOXMAP.tab`. Their purpose is unknown. Replacing the ones in `swaphol` with those of `warlock`, or removing them entirely, doesn't have any noticeable effect.
