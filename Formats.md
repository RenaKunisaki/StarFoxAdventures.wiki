# Common File Formats

## FACEFEED
Header for some compressed data. Unsure what purpose it serves, as it always precedes a ZLB header with the same information.

Offset|Type |Description
------|-----|-----------
000000|u8[4]|Signature: 0xFA, 0xCE, 0xFE, 0xED
000004|u32  |Length of uncompressed data (bytes)
000008|u32  |Offset of ZLB data (skips header)
00000C|u32  |Length of compressed data (bytes)
000010|u32  |unknown
000014|u32  |unknown
000018|u32  |unknown
00001C|u32  |unknown

A ZLB header follows, although it doesn't necessarily have to be present, since the game doesn't check for it and the information and compressed data offset is already given above.

## TAB
Table file. These don't have a specific format, but most are an array of `u32` in which the highest 4 bits are flags and/or length, and the rest are an offset.

## ZLB
ZLIB compressed data (version 1), which can be compressed and decompressed with the Python `zlib` module. Signature is `ZLB\0` (0x5A 0x4C 0x42 0x00). The game checks for, but does not support, the `DIR\0` signature.

Offset|Type |Description
------|-----|-----------
000000|u8[4]|Signature
000004|u32  |Version (or `DIR\0`)
000008|u32  |Length of uncompressed data (bytes)
00000C|u32  |Length of compressed data (bytes)
000010|-    |Compressed data

The game seems to use parameters `level=9, wbits=13` but can decompress with any parameters.
