In-game text is stored in `gametext/[MapName]/[Language].bin`. These files contain two types of data. The overall file structure is:

```C
u32 num_char_structs;
characterStruct[num_char_structs];

u16 numTexts;
u16 unknown;
gametextStruct[numTexts] texts;

u32 numStrings;
u32 strOffset[numStrings];
char[] strings[numStrings];
```

# Character Data
Defines some on-screen messages by specifying a location and size for each character.

The file `gametext/Boot/English.c.new` contains the struct defintion:

```C
typedef struct {
        UCS4            character;      // unicode number
        unsigned short  xpos;           // coordinate of leftmost texel in font bi
tmap
        unsigned short  ypos;           // coordinate of topmost texel in font bit
map
        signed char     left;           // spacing
        signed char     right;          // spacing
        signed char     top;            // spacing
        signed char     bottom;         // spacing
        unsigned char   width;          // size
        unsigned char   height;         // size
        unsigned char   font;           // Index into GameTextFonts[] in GameTextD
ata.h
        unsigned char   texture;        // Index into Textures[] in the binary file
} characterStruct;
```

# Messages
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

Within the messages, some control codes are supported:

* 0xEE 0x80 0x80 nn nn: unknown, but nnnn = the sequence ID used to show this text
    * Changing it doesn't seem to have any effect
* 0xEE 0x80 0x98 aaaa bbbb cccc: set timing for text displayed in a sequence
    * seems to be used only by sequence texts. probably related to timing.
    * aaaa: unknown, usually 0, sometimes 1
        * setting it to 1 prevents the text from appearing
    * bbbb: when to display - number of seconds(?) from beginning of sequence
    * cccc: how fast to appear?
    * general pattern is bbbb increases with each phrase unless aaaa=1
    * some texts have all params 0 at the beginning, so not likely a length unless 0 has special meaning
    * the text stays until replaced by another; the game removes texts by replacing them with a single space
        * sequences also begin with a single-space text with all params set to 0
* 0xEE aa bb cc dd: unknown
    * are there any others besides the ones above?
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

The following might only be supported for debug messages:
* 0x83: Leave fixed-width mode
* 0x84: Enter fixed-width mode
* 0xB1 rr gg bb aa: Set color
* 0xB2 yyyy xxxx: Set position
* 0xB3: ??? clears flag set by 0xB4
* 0xB4: ??? sets a flag
* 0xB5 rr gg bb aa: Set background color?
* 0xB6 aa bb: ?
* 0xB7 aa bb: ?
* only 0xB1 is used.

There's also `GAMETEXT.bin` and `GAMETEXT.tab` in the disc root which seem to be unused and are in an older format, containing some unused dialogue.

# Sequences
Under `gametext/Sequences/` is GameText files used by [sequences](Scripting). These are in the same format as the others, except that some additional information is present before the actual strings. (The offsets still point directly to the strings, so parsing works the same as the other files.) This information contains, among other things, the string's length in bytes.

Each file's name is an ID number (in decimal) and a language, eg `4_English.bin`. At 0x802c8860 (US v1.0) is a lookup table that translates a sequence ID to a text ID and file ID.
* If the file ID is 0x29, the text ID is the number in the filename.
* Otherwise, ???
