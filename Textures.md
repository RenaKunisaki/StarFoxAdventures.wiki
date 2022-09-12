# Textures
Texture graphics are stored in three sets of files:

* /mapname/TEX0.bin, /mapname/TEX0.tab (mostly environment textures)
* /mapname/TEX1.bin, /mapname/TEX1.tab (mostly character/object textures)
* /TEXPRE.bin, /TEXPRE.tab (a sort of "TEX2" shared by all maps)

TEX0 and TEX1 appear in the disc root as well, but aren't used.

Each `.tab` file is a table describing where to find each texture in the corresponding `.bin` file.


## TEXn.tab
The table contains one u32 for each texture ID, which is a bitfield:

`??CCCCCC OOOOOOOO OOOOOOOO OOOOOOOO`

* ? = unknown, but used - probably similar to other table files
    * For textures that are present, this value is 2 (ie the entry's highest bit is set)
    * For textures that aren't present, this value is 0 (the entire entry is 0x01000000)
    * For most tables, these two bits are somehow used to indicate whether to load from this table or the other currently loaded table, but I don't think this is ever actually used
* C = Count
* O = Offset, divided by 2

`Count` is the number of animation frames this texture has.

An entry of 0xFFFFFFFF marks the end of the list. This is followed by some padding, a checksum (which is ignored by the final version of the game), and more padding (to bring the file's size up to a multiple of 32 bytes). The checksum is simply the sum of every byte before (not including) the 0xFFFFFFFF entry.

The process by which the file is written appears to be:

1. Write out all offsets
2. Sum up all bytes written so far
3. Write 0xFFFFFFFF to mark the end of the file
4. If the file's length isn't a multiple of 32 bytes, add 0x00s until it is
5. Write the checksum
6. Repeat step 4

The old version `default.dol` validates checksums by starting at the first word after the 0xFFFFFFFF and reading until it finds a nonzero word.

* TODO: Does every frame need to use the same image format, size, min/mag, etc?
* TODO: the end-of-file entry and checksum apply to most table files, should be described elsewhere


## TEXn.bin
Stores the actual texture graphics.

* If `Count > 1`, then:
    * At `Offset * 2` in `TEXn.bin` are `Count+1` 32-bit integers.
    * Each is an offset (added to `Offset * 2`) of a ZLB archive containing one frame.
* Otherwise, at `Offset * 2` is a single ZLB archive containing the singular frame.

The ZLB archive contains a texture which has an 0x60-byte header, followed by pixel data, whose format is specified in the header.

The game checks for the ZLB signature and in some cases will accept `DIR\0` instead (uncompressed image), but this functionality is very limited and incomplete. (Specifically, the file must be TEX1.bin and the whole file must have already been loaded.)

### Header

Offs|F|Type        |Name                 |Description
----|-|------------|---------------------|-----------
0000|X|Texture*    |next                 |
0004|X|u32         |flags                |
0008|X|s16         |xOffset              |
000A| |u16         |width                |
000C| |u16         |height               |
000E| |s16         |usage                |reference count (1 in file)
0010| |s16         |frameVal10           |Low byte always 0 in file; overridden(?) on load; relates to number of frames
0012|X|s16         |-                    |always 0, never accessed
0014| |u16         |framesPerTick        |how many frames to advance each tick
0016| |u8          |format               |GXTexFmt
0017| |u8          |wrapS                |
0018| |u8          |wrapT                |
0019| |u8          |minFilter            |
001A| |u8          |magFilter            |Always 1, but doesn't necessarily have to be
001B|X|u8          |-                    |always 0, never accessed
001C| |u8          |minLod               |Minimum LOD value; bias is fixed at -2
001D| |u8          |maxLod               |Maximum LOD value; LOD is not used if maxLod <= minLod
001E| |u8          |unk1E                |Padding? Always 0 or 255, never accessed
001F|X|u8          |-                    |padding
0020|X|GXTexObj    |texObj               |All fields zero in file
0040|X|GXTexRegion*|texRegion            |
0044|X|s32         |bufSize              |raw image data size
0048|X|bool        |bNoTexRegionCallback |use gxSetTexImage0 instead of gxCallTexRegionCallback
0049|X|bool        |bDoNotFree           |maybe u8 memory region (N64 had multiple regions)
004A|X|s8          |unk4A                |never accessed
004B|X|s8          |unk4B                |set to 10 when freeing, otherwise never accessed (memory region?)
004C|X|u32         |bufSize2             |same as bufSize; seems to be "allocated size"; set but never read?
0050| |u32         |tevVal50             |0:use 1 TEV stage, not 2 (maybe bHasTwoTevStages?)
0054|X|u32[3]      |unk54                |most likely padding

Fields having an X in the 'F' column are always zero in the texture files, but could have other values for textures generated at runtime, or could be changed when used.

TODO: check some N64 games using this engine for possible explanations of unknowns.

GXTexObj is defined in the GameCube SDK:

Offs|Type        |Name                 |Description
----|------------|---------------------|-----------
0000|u32         |mode0                |written to TX_SETMODE0
0004|u32         |mode1                |written to TX_SETMODE1
0008|u32         |image0               |written to TX_SETIMAGE0
000C|u32         |image3               |written to TX_SETIMAGE1
0010|void*       |userData             |game stores the Texture* here
0014|GXTexFmt    |format               |
0018|u32         |tlutName             |
001C|u16         |loadCnt              |
001E|u8          |loadFmt              |0=CMPR 1=4bpp 2=8bpp 3=32bpp
001F|u8          |flags                |1:mipmap; 2:isRGB

GXTexFmt is also defined in the SDK:

##|Name  |Description                                     |Note
--|------|------------------------------------------------|-----------
00|I4    |4-bit intensity (monochrome)                    |
01|I8    |8-bit intensity                                 |
02|IA4   |4-bit intensity, 4-bit alpha                    |
03|IA8   |8-bit intensity, 8-bit alpha                    |
04|RGB565|16-bit RGB                                      |
05|RGB5A3|0AAARRRRGGGGBBBB or 1RRRRRGGGGGBBBBB (alpha=max)|
06|RGBA8 |32-bit RGBA                                     |aka RGBA32
08|C4    |4-bit palette index                             |aka CI4
09|C8    |8-bit palette index                             |aka CI8
0A|C14X2 |14-bit palette index, 2 bits unused             |aka CI14X2
0E|CMPR  |DXT1 compression                                |aka BC1

(Other formats are defined but aren't valid for texture assets)

Many textures are stored "upside down" for no apparent reason. They appear this way in-game as well and are flipped by the geometry.

## Texture IDs

Most texture IDs are stored as `u32` and converted to pointers at runtime. The ID is translated:

- `if(id < 0) id = -id; else id = TEXTABLE[id]`
    - file `TEXTABLE.bin` is an array of `u16` IDs
    - if the original ID was < 3000 or the new ID is 0, add 1 to the new ID
    - some entries map to 0xFFFF, indicating a deleted texture ID
- `if(id & 0x8000)` then `id & 0x7FFF` is an index into `TEX1.tab`
- else, `if(id >= 3000)` then `id` (not `id - 3000`) is an index into `TEXPRE.tab`
- else, `id` is an index into `TEX0.tab`

## TEXPRE

This pair of files is similar to the other texture files, and contains many textures that also appear in those files.

The first entry is strange; the table lists an offset of 0. At this offset in the bin file is a `DIRn` header giving a length of 128 bytes. However, unpacking this entry produces a ZLB archive containing the texture (a copy of the placeholder texture found at the beginning of other files) rather than the texture itself. This is the only instance of such doubly-packed textures.

TODO: when are these textures used?

# Shaders
models refer to shader IDs which refer to texture IDs

* previously I called them materials

Offs|Type            |Name     |Description
----|----------------|---------|-----------
0000|ShaderColor[3]  |colors   |array, size defined by field 0x41
0018|pointer         |texture18|
001c|int		     |?        |-1 -> 0, -2 -> 0, else -> 1
0020|pointer         |?        |
0024|pointer[3]      |textures |one per color
0030|pointer         |?        |
0034|pointer         |texture34|
0038|pointer         |texture38|
003c|ShaderFlags     |flags    |
0040|ShaderFlags40   |flags_40 |01, FF = crash
0041|u8              |nTextures|
0042|u8              |?        |padding?
0043|u8		         |?        |

Textures here are not IDs; they're indices into the model's list of textures (or -1 for none). They're replaced with pointers to the texture when the shader is loaded.

## ShaderColor

Offs|Type            |Name            |Description
----|----------------|----------------|-----------
0000|u8              |flags	        |40=no depth test, FF=don't use?
0001|u8              |maybeNumTextures|
0002|u8              |?               |
0003|u8              |textureId       |
0004|int             |color           |unknown weird fmt

## ShaderFlags
- these may be incorrect (taken from demo version)

Value   |Name              |Note
--------|------------------|-----
00000002|Hidden            |used for normally-invisible geometry, exploded walls, etc.
00000004|Fog               |
00000008|CullBackface      |
00000020|ReflectSkyscape   |
00000040|Caustic           |
00000080|Lava              |
00000100|Reflective        |Occurs on Krazoa Palace reflective floors
00000400|AlphaCompare      |
00004000|ShortFur          |4 layers
00008000|MediumFur         |8 layers
00010000|LongFur           |16 layers
00020000|StreamingVideo    |Used for displays in Great Fox
00040000|IndoorOutdoorBlend|Occurs near cave entrances and windows. Requires special handling for lighting.
80000000|Water             |

## ShaderFlags40
Bit flags (u8):
Val|Description
---|-----------
 01|Use Normals
 02|Use Colors


# Animation
Any texture can have up to 64 animation frames, each of which is a separate image. The images are all bundled under the same ID.

There's a "frames per tick" setting in the frame header; however, simply adding more frames to a non-animated texture and setting this value is not enough to make it animated. Probably, the object that has the texture is responsible for manually changing the animation frame.

Animation is used to change the characters' eye expressions. The frames do not need to play in order.

TODO: actual useful info about animation.
