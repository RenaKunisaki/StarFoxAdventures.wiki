# Common File Formats

## FACEFEED
Header for some compressed data. Unsure what purpose it serves, as it always precedes a ZLB header with the same information.

Offset|Type |Description
------|-----|-----------
000000|u8[4]|Signature: 0xFA, 0xCE, 0xFE, 0xED
000004|u32  |Length of uncompressed data (bytes)
000008|u32  |Offset of ZLB data (skips header)
00000C|u32  |Length of compressed data (bytes)
000010|?    |zero or more words, whose count is in field 8, including ZLB header.

A ZLB header follows, although it doesn't necessarily have to be present, since the game doesn't check for it and the information and compressed data offset is already given above.

- XXX there doesn't *have* to be a ZLB header? Also some assets (models?) can have `0xE0E0E0E0` signature?
- I think the purpose is to have some additional data, such as offsets of texture mipmaps, but the meaning of this data depends on context.

## TAB
Table file. These don't have a specific format, but most are one of three types:
- An array of `u32` offsets. In some cases the actual offset is this value times 2 or 4. (XXX verify)
- An array of `u32` offsets in which the high bits have special meaning.
 - Usually, 0x10 means load from this map, 0x20 means load from the other map (???), 0x00 means don't load this, and the other bits are ignored.
 - In the case of textures, 0x80 and 0x40 tell which map to load for/from, and the remaining 6 bits are a count telling how many mipmaps and/or animation frames the texture has.
- An array of `u16` offsets or indices.

## ZLB
ZLIB compressed data (version 1), which can be compressed and decompressed with the Python `zlib` module. Signature is `ZLB\0` (0x5A 0x4C 0x42 0x00).

Offset|Type |Description
------|-----|-----------
000000|u8[4]|Signature
000004|u32  |Version
000008|u32  |Length of uncompressed data (bytes)
00000C|u32  |Length of compressed data (bytes)
000010|-    |Compressed data

The game seems to use parameters `level=9, wbits=13` but can decompress with any parameters.

### DIR
"Direct", ie uncompressed data. Used in place of ZLB when the compression is unhelpful (eg for already-compressed texture formats). Signature is `DIR\0` or `DIRn`. Only supported for certain types of assets. (maybe only textures?)
The header is the same format as ZLB; the two length fields should be the same, though the game only appears to check the latter field.
