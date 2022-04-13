# Textures
Each map has TEX0.tab, TEX0.bin, TEX1.tab, TEX1.bin

For the most part, TEX0 is environment and TEX1 is character/object textures.

The table contains one u32 for each texture ID, which is a bitfield:

`??CCCCCC OOOOOOOO OOOOOOOO OOOOOOOO`

* ? = unknown, but used
* C = Count
* O = Offset

(XXX the unknown bits are probably table override like in other tabs)

At `Offset * 2` in the corresponding `TEXn.bin` is `C+1` integers followed by a [ZLB archive](Formats#zlb). These integers seem to always be increasing by a set amount; eg:

* 0x0040, 0x0100, 0x01C0... (increasing by 0xC0)
* 0x0024, 0x00E4, 0x01A4... (increasing by 0xC0)
* 0x0040, 0x0320, 0x05E0... (increasing by 0x2E0)

The ZLB archive contains a texture which has an 0x60-byte header, followed by pixel data. (Pixel data format observed to be 16bpp, 0x200 bytes, but probably many formats are available.)

## IDs

Most texture IDs are stored as `u32` and converted to pointers at runtime. The ID is translated:

- `if(id < 0) id = -id; else id = TEXTABLE[id]`
    - file `TEXTABLE.bin` is an array of `u16` IDs
    - if the original ID was < 3000 or the new ID is 0, add 1 to the new ID
- `if(id & 0x8000)` then `id & 0x7FFF` is an index into `TEX1.tab`
- else, `if(id >= 3000)` then `id` (not `id - 3000`) is an index into `TEXPRE.tab`
- else, `id` is an index into `TEX0.tab`

`TEX0` and `TEX1` are found in maps' asset directories, whereas `TEXPRE` is in the disc root, shared by all maps. (The `TEX0` and `TEX1` in the disc root seem to be unused.)


# Shaders
models refer to shader IDs which refer to texture IDs

* previously I called them materials

Offset|Type            |Name     |Description
------|----------------|---------|-----------
000000|ShaderColor[3]  |colors   |array, size defined by field 0x41
000018|pointer         |texture18|
00001c|int		       |?        |-1 -> 0, -2 -> 0, else -> 1
000020|pointer         |?        |
000024|pointer[3]      |textures |one per color
000030|pointer         |?        |
000034|pointer         |texture34|
000038|pointer         |texture38|
00003c|ShaderFlags     |flags    |
000040|ShaderFlags40   |flags_40 |01, FF = crash
000041|u8              |nTextures|
000042|u8              |?        |padding?
000043|u8		       |?        |

## ShaderColor

Offset|Type            |Name            |Description
------|----------------|----------------|-----------
000000|u8              |flags	        |40=no depth test, FF=don't use?
000001|u8              |maybeNumTextures|
000002|u8              |?               |
000003|u8              |textureId       |
000004|int             |color           |unknown weird fmt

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
