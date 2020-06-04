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

* 0xEE aa bb cc dd: ???
* 0xEF 0xA3 0xB4 aa bb: Set style - used for area names, "no controller" message
* 0xEF 0xA3 0xB7 aa bb: Switch font texture - used to display buttons and faces
    * 2: buttons, 4: default, 5: faces (XXX where are these numbers?)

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
