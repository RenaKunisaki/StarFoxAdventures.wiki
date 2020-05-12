# Textures
Each map has TEX0.tab, TEX0.bin, TEX1.tab, TEX1.bin

The table contains one u32 for each texture ID, which is a bitfield:

`??CCCCCC OOOOOOOO OOOOOOOO OOOOOOOO`

* C = Count
* O = Offset

At the given offset in the corresponding `TEXn.bin` is `C` integers followed by a [ZLB archive](Formats#zlb). These integers seem to always be increasing by a set amount; eg: 0x40, 0x100, 0x1C0... or 0x40, 0x320, 0x5E0...

The ZLB archive contains a texture which has an 0x60-byte header, followed by pixel data. (Pixel data format observed to be 16bpp, 0x200 bytes, but probably many formats are available.)


# Materials
models refer to material IDs which refer to texture IDs
