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
u8 unknownData[unknownLen]; //just full of 0xEE? skipped over by game?
//this might be referenced later by the font code

struct {
    u16 texFmt; //destination texture format
    u16 pixFmt; //pixel format of this image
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
After the `gametextStruct` array is a u32 giving the number of strings, followed by one u32 offset per string, followed by the strings themselves.
The total size of the string data (excluding the offset table) is given by the `strDataLen` value before the `gametextStruct` array.

Each offset is relative to the beginning of `strings`. Each string is null-terminated, but may contain control codes that include null bytes, so it's necessary to parse those to read the entire string.

## Unknown
This block begins with its length as a u32, and seems to be just filled with `0xEE`. The game skips this section when parsing the file, but appears to copy it elsewhere as well.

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
0E |BC1     

# Control Codes
Within the messages, some control codes are supported:

* 0xEE 0x80 0x80 nn nn: unknown, but nnnn = the sequence ID used to show this text
    * Changing it doesn't seem to have any effect
* 0xEE 0x80 0x98 aaaa bbbb cccc: set timing for text displayed in a sequence
    * aaaa: unknown, usually 0, sometimes 1
        * setting it to 1 prevents the text from appearing
    * bbbb: when to display - number of seconds(?) from beginning of sequence
    * cccc: how fast to appear?
    * general pattern is bbbb increases with each phrase unless aaaa=1
    * the text stays until replaced by another; the game removes texts by replacing them with a single space
        * sequences also begin with a single-space text with all params set to 0
* 0xEE aa bb cc dd: unknown
    * XXX are there any others besides the ones above?
* 0xEF 0xA3 0xB4 aa bb: Set scale to aabb (0x0100 = normal, 0x0200 = double)
* 0xEF 0xA3 0xB7 aa bb: Switch font texture - used to display buttons and faces
    * aabb=which texture: 2: buttons, 4: default, 5: faces
    * the icon/face textures are arranged such that the corresponding character matches. eg 'C' in the icon font is the C stick icon, 'J' is the joystick icon; 'T' in the faces font is Tricky...
* 0xEF 0xA3 0xB8: set justification to left
* 0xEF 0xA3 0xB9: set justification to right
* 0xEF 0xA3 0xBA: set justification to center
* 0xEF 0xA3 0xBB: set justification to full
* 0xEF 0xA3 0xBF rr gg bb aa RR GG BB AA: set text color to rrggbbaa, shadow color to RRGGBBAA

These resemble UTF-8 private use characters, but the strings don't have to be valid UTF-8; eg the parameter bytes can be zero.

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

This uses texture IDs 1 (uppercase), 2 (lowercase), and 0x25D (digits and punctuation).

The second system, `debugPrintfxy`, is used for the crash handler and is much more basic, supporting no control codes and using a built-in font.

# GAMETEXT.bin
The files `GAMETEXT.bin` and `GAMETEXT.tab` in the disc root are old, unused versions. Their format isn't known, and they contain old dialogue not present in the final game.
