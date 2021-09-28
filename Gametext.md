In-game text is stored in `gametext/[MapName]/[Language].bin`. These files contain the text itself, the font graphics, and instructions on how to assemble the font texture from those graphics.

# File Format

```C
u32 numCharStructs;
characterStruct[numCharStructs];

u16 numTexts;
u16 strDataLen;
gametextStruct[numTexts] texts;

u32 numStrings;
u32 strOffset[numStrings]; //offsets into `strings`
char[] strings[strDataLen];

u32 unknownLen;
u8 unknownData[unknownLen]; //all bytes are 0xEE in every file
//this might be referenced later by the font code?

struct {
    u16 texFmt; //destination texture format
    u16 pixFmt; //bits per pixel of font image
    u16 width;
    u16 height;
    byte pixels[];
} fontTextures[]; //ends when width == 0 && height == 0
```

## characterStruct: Character Data
Assigns positions within the font texture to character codes.

The file `gametext/Boot/English.c.new` contains the struct defintion:

```C
typedef struct {
        UCS4            character;      // unicode number
        unsigned short  xpos;           // coordinate of leftmost texel in font bitmap
        unsigned short  ypos;           // coordinate of topmost texel in font bitmap
        signed char     left;           // spacing
        signed char     right;          // spacing
        signed char     top;            // spacing
        signed char     bottom;         // spacing
        unsigned char   width;          // size
        unsigned char   height;         // size
        unsigned char   font;           // Index into GameTextFonts[] in GameTextData.h
        unsigned char   texture;        // Index into Textures[] in the binary file
} characterStruct;
```

## gametextStruct: Messages
Defines the dialogue messages.

`English.c.new` also contains this struct definition:

```C
typedef struct {
        unsigned short  identifier;     // which game text is this
        unsigned short  numPhrases;     // how many phrases this text has
        unsigned char   window;         // preferred window
        unsigned char   alignH;         // horizontal alignment
        unsigned char   alignV;         // vertical alignment
        unsigned char   language;       // LANGUAGE_xxx from GameTextData.h
        UTF8            **phrases;      // pointer to <numPhrases> pointers to localised strings
} gametextStruct;

```

## Strings
After the `gametextStruct` array is a u32 giving the number of strings, followed by one u32 offset per string, followed by the UTF-8 strings themselves.
The total size of the string data (excluding the offset table) is given by the `strDataLen` value before the `gametextStruct` array.

Each offset is relative to the beginning of `strings`. Each string is null-terminated, but may contain control codes that include null bytes, so it's necessary to parse those to read the entire string.

The strings are grouped by their Decimal IDs:

* 0 - 9999: Generic text.
  * 244+: Hint texts tied to [GameBits](GameBits).
* 10000 - 19999: Descriptions shown in pause menu or PDA.
* 20000 - 29999: Sequence text. In many cases, sequence N uses text (N + 20000).

The highest valid ID is 21352. These groupings don't seem to serve any purpose in the game and were probably just used during development to organize them.

## Unknown
This block begins with its length as a u32, and is just filled with `0xEE`. The game skips this section when parsing the file, but appears to copy it elsewhere as well. The game seems to run just fine if this section is truncated to a length of zero.

## Font Textures
This section contains multiple texture graphics, which are referenced by the character data.

The distance from the beginning of one texture to the beginning of the next is given by:

`length = (((width * height * pixFmt) >> 4) * 2) + 4`

The texture format is mapped: 2 => 0, 1 => 5; the result is a standard GameCube texture format ID:

Fmt|Name
---|-----
00 |I4
01 |I8
02 |IA4
03 |IA8
04 |RGB565
05 |RGB5A3
06 |RGBA32
08 |C4
09 |C8
0A |C14X2
0E |BC1 / CMPR

### Font IDs
Within the files, font textures are assigned a font ID:

* Font 0: Japanese and some Latin characters, rendered in monochrome. Used for Japanese text.
* Font 1: Does not exist.
* Font 2: Button icons.
* Font 3: Flags.
* Font 4: Latin characters, rendered in monochrome. Used for non-Japanese text.
* Font 5: Character faces.

Font 4 appears to be "EurostileBQ-Regular.otf" and Font 0 appears to be "FOT-RodinNTLG Pro B.otf", both at 20pt. The others are custom made.

Note that Japanese text includes some Latin characters, but uses the Fullwidth versions, eg 'Ａ' (U+FF21) rather than 'A' (U+0041). (These may appear identical in your browser.)

### Font Slots
Four fonts can be loaded at a time. Each slot is used for a particular purpose:

* Slot 0: The currently loaded font for dialogue (various directories).
* Slot 1: The currently loaded font for a cutscene (directory `Sequences`).
* Slot 2: The error message font (directory `Boot`).
* Slot 3: The HUD font (directory `Link`).

### Font Loading
Each font slot has two textures: one monochrome (for character graphics - fonts 0, 4) and one colored (for icons - fonts 2, 3, 5).

To load a GameText file, each of these is assigned a blank texture. The graphics from the file are copied into the textures as directed by the `characterStruct` array. Each entry specifies a font ID, and which of the two textures contain the character.

This makes it impossible to use the Japanese flag, since both it and the joystick icon are assigned the letter J. (TODO: investigate how the European versions fix this.)

# Control Codes
Within the messages, some control codes are supported. Each code is a UTF-8 Private Use character, followed by some number of 16-bit parameters. Note that the parameters can contain null bytes, so it's necessary to decode these to find the actual end of the string.

Code|UTF-8 Encoding|Description   |Param1|Param2|Param3|Param4
----|--------------|--------------|------|------|------|------
E000| EE 80 80     |Seq Id        |ID    |-     |-     |-
E018| EE 80 98     |Seq Time      |?     |Time  |?     |-
E020| EE 80 A0     |Hint ID       |ID    |-     |-     |-
F8F2| EF A3 B2     |? unused      |?     |?     |-     |-
F8F3| EF A3 B3     |? unused      |-     |-     |-     |-
F8F4| EF A3 B4     |Set Scale     |Scale |-     |-     |-
F8F5| EF A3 B5     |? unused      |?     |-     |-     |-
F8F6| EF A3 B6     |? unused      |?     |-     |-     |-
F8F7| EF A3 B7     |Set Font      |Font  |-     |-     |-
F8F8| EF A3 B8     |Justify Left  |-     |-     |-     |-
F8F9| EF A3 B9     |Justify Right |-     |-     |-     |-
F8FA| EF A3 BA     |Justify Center|-     |-     |-     |-
F8FB| EF A3 BB     |Justify Full  |-     |-     |-     |-
F8FC| EF A3 BC     |? unused      |-     |-     |-     |-
F8FD| EF A3 BD     |? unused      |-     |-     |-     |-
F8FE| EF A3 BE     |? unused      |-     |-     |-     |-
F8FF| EF A3 BF     |Set Color     |Red   |Green |Blue  |Alpha

* Seq Id: Unknown purpose. Parameter is the ID of the sequence that displays this text. Changing it doesn't seem to have any effect. (Possibly leftover debug info)
* Seq Time: Sets timing parameters for displaying this text in a sequence.
    * Param 0: Unknown. Usually 0, sometimes 1. Changing to 1 prevents text from appearing.
    * Param 1: When to display (number of seconds since start of sequence). (XXX verify units)
    * Param 2: Unknown, maybe controls fade-in speed?
    * general pattern is bbbb increases with each phrase unless aaaa=1
    * the text stays until replaced by another; the game removes texts by replacing them with a single space
        * sequences also begin with a single-space text with all params set to 0
* Hint ID: Found at the start of the hint texts shown on the Continue screen and Slippy's Advice. The game doesn't seem to actually use this code for anything.
    * With each of these texts, the first phrase is the description shown on the Continue screen after you've completed it (eg "Discovered Krystal's Staff") and the rest are the hint shown in the Slippy's Advice section of the PDA before you've completed it (eg "...Look out for something sticking out of the ground.").
    * Each of these is referenced by a [GameBit](GameBits).
* Set Scale: Set the font size. Parameter is an integer, where 256 = 100%.
* Set Font: Select a font to use from here on. Parameter is a font ID,
* Justify: Set the text justification mode.
* Set Color: Set the font and shadow colors. Params are r, g, b, a, with the high byte of each being unused.
    * There is another routine that interprets the params as two sets of rrgg, bbbaa, rrgg, bbaa, where the first two are text color and the next are shadow color. This might not actually be used?

## Icons
Icons are used by selecting the font and printing the corresponding character:

Font|Char|Icon
----|----|----
   2|   A|A Button
   2|   B|B Button
   2|   C|C Stick
   2|   J|Joystick
   2|   L|L Trigger
   2|   R|R Trigger
   2|   S|Start Button
   2|   X|X Button
   2|   Y|Y Button
   2|   Z|Z Button
   3|   D|German flag
   3|   F|French flag (mirrored)
   3|   I|Italian flag
   3|   J|Japanese flag
   3|   S|Spanish flag
   5|   T|Tricky face
   5|   c|Slippy face
   5|   n|King EarthWalker face
   5|   y|ThornTail face

Not all icons are available in all maps/languages. The English version, lacking the language select feature, doesn't include any flag for the English language. (European versions use a British flag, and correct the French flag.)

# Sequences
Under `gametext/Sequences/` is GameText files used by [sequences](Scripting). These are in the same format as the others, except that some additional information is present before the actual strings. (The offsets still point directly to the strings, so parsing works the same as the other files.) This information contains, among other things, the string's length in bytes.

Each file's name is an ID number (in decimal) and a language, eg `4_English.bin`. At 0x802c8860 (US v1.0) is a lookup table that translates a sequence ID to a text ID and file ID.
* If the file ID is 0x29, the text ID is the number in the filename.
* Otherwise, ???

# Debug Text
The debug text systems don't use the Gametext files at all. There's the more complex `debugPrintf` system, used for most debug text, which supports the following control codes:

* 0x81 rr gg bb aa: Set color
* 0x82 yyyy xxxx: Set position
* 0x83: Leave fixed-width mode
* 0x84: Enter fixed-width mode
* 0x85 rr gg bb aa: Set background color?
* 0x86 aa bb: ?
* 0x87 aa bb: ?
* only 0x81 is used.

These are literal bytes, so write eg "\x81\xFF\x00\x00\xFFpotatoes" rather than UTF-8 encoding.

This uses texture IDs 1 (uppercase), 2 (lowercase), and 0x25D (digits and punctuation).

The second system, `debugPrintfxy`, is used for the crash handler and is much more basic, supporting no control codes and using a built-in font.

# GAMETEXT.bin
The files `GAMETEXT.bin` and `GAMETEXT.tab` in the disc root are old, unused versions. Their format isn't known, and they contain old dialogue not present in the final game.
