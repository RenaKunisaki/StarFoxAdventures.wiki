# Textures
Each map has TEX0.tab, TEX0.bin, TEX1.tab, TEX1.bin

For the most part, TEX0 is environment and TEX1 is character/object textures.

The table contains one u32 for each texture ID, which is a bitfield:

`??CCCCCC OOOOOOOO OOOOOOOO OOOOOOOO`

* ? = unknown, but used
* C = Count
* O = Offset

At the given offset in the corresponding `TEXn.bin` is `C` integers followed by a [ZLB archive](Formats#zlb). These integers seem to always be increasing by a set amount; eg:

* 0x0040, 0x0100, 0x01C0... (increasing by 0xC0)
* 0x0024, 0x00E4, 0x01A4... (increasing by 0xC0)
* 0x0040, 0x0320, 0x05E0... (increasing by 0x2E0)

The ZLB archive contains a texture which has an 0x60-byte header, followed by pixel data. (Pixel data format observed to be 16bpp, 0x200 bytes, but probably many formats are available.)


# Materials
models refer to material IDs which refer to texture IDs
