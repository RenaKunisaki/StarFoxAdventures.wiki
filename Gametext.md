In-game text is stored in `gametext/<MapName>/<Language>.bin`. These files contain two types of data:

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
