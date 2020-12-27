Most files on the disc are pairs of `.bin` (the actual data) and `.tab` (a table of offsets into the `.bin`).

# Files specific to each map
These files are found in each [map directory](MapList).

In order to improve load time, every map has its own copy of every asset it uses. Thus to load a map, the game only needs to read a few large files (which is much faster than seeking around to load several small files) and convert offsets into pointers. This comes at the expense of disc space, but since discs have a fixed capacity, this is a non-issue.

.bin          |.tab        |Description
--------------|------------|-----------
ANIM.BIN      |ANIM.TAB    |[character animations](Animation)
ANIMCURV.bin  |ANIMCURV.tab|[Animation Curves](Scripting#ANIMCURV)
modXX.zlb.bin |modXX.tab   |[map geometry and structure](MapLoading)
MODELIND.bin  |(none)      |maps model IDs to different IDs (make them negative to prevent this)
MODELS.bin    |MODELS.tab  |[Character models](Models)
(none)        |OBJSEQ2C.tab|Maps object sequences to animation curves
OBJSEQ.bin    |OBJSEQ.tab  |[object sequences](Scripting#OBJSEQ)
TEX0.bin      |TEX0.tab    |[Textures](Textures), eg environment
TEX1.bin      |TEX1.tab    |[Textures](Textures), eg characters
VOXMAP.bin    |VOXMAP.tab  |ZLB archives; related to map? (voxel?)

Each of these names are also present in the disc root. Not sure if they're used.
Not every `modXX.zlb.bin` has a corresponding `modXX.tab` in the root.


# Data files in the disc root
Excludes the map-specific files mentioned above.

.bin             |Bin Size|.tab        |Tab Size|Description
-----------------|-------:|------------|-------:|-----------
AMAP.BIN         |  206240|AMAP.TAB    |    5056|related to [Animation](Animation)
BITTABLE.BIN     |   15680|(none)      |       -|Table of [GameBit](GameBits) offsets and table indexes
CAMACTIO.bin     |    2048|(none)      |       -|Defines camera movements
(none)           |       -|DLLS.tab    |      32|? almost empty
ENVFXACT.bin     |   98304|(none)      |       -|Defines fog, etc
globalma.bin     |     768|(none)      |       -|Defines the global coordinates of each map
HITS.bin         |  392544|HITS.tab    |    6400|related to map hit detection
MAPINFO.bin      |    3744|(none)      |       -|name, type, params for each map - [Map List](MapList)
MAPS.bin         |  111648|MAPS.tab    |    3296|Defines the blocks that make up each map
MODANIM.BIN      |   11232|MODANIM.TAB |    2528|? related to [Animation](Animation)
MODLINES.bin     |    7424|MODLINES.tab|     192|?
OBJECTS.bin      |  301696|OBJECTS.tab |    5920|[Object definitions](Objects)
OBJEVENT.bin     |    9568|(none)      |       -|?
OBJHITS.bin      |   27584|(none)      |       -|hitboxes? looks like a sparse table
OBJINDEX.bin     |    4384|(none)      |       -|maps object IDs to different IDs
PREANIM.BIN      |  946880|PREANIM.TAB |   10400|something relating to animation
TABLES.bin       |     736|TABLES.tab  |      96|relates to texture animation - deleting it stops waterfall animations
TEXPRE.bin       |  482048|TEXPRE.tab  |     832|textures for something (sort of "TEX2")
TEXTABLE.bin     |    6496|(none)      |       -|?
(none)           |       -|TRKBLK.tab  |     160|relates to map blocks
WARPTAB.bin      |    2048|(none)      |       -|[Warp destinations](Warptab)
WEAPONDA.bin     |   51264|(none)      |       -|relates to staff animations


# Misc files in the disc root
File Name       |FileSize|Description
----------------|-------:|-----------
openingXX.bnr   |    6496|(XX=EU,JP,US,(blank)) banner image for somewhere
starfox.thp     |48931320|title screen movie

## Unused files

Only quick testing, so some of these might be used somewhere.

### Never accessed

Mostly these are old versions of other files.

File Name        |FileSize|Description
-----------------|-------:|-----------
CACHEFONTSTAB.bin|       0|
CACHEFONTSTEX.bin|       0|
CAMACTIONS.bin   |    2048|a few differences
CHAPBITS.bin     |   81920|[almost all zeros](ChapBits), never accessed
DLLS.tab         |      32|4 entries: 0x58, 0xAB, 0, 0xC3
ENVFXACTIONS.bin |   98304|many differences
globalmap.bin    |     608|different format?
LACTIONS.bin     |   40960|A table of 0x28-byte items, possibly light-related?
OBJECTS.bin2     |  301952|many differences - incompatible with existing table
splashScreen.bin |  614400|[Unused splash screen](https://tcrf.net/File:Starfoxadv-splashscreen.png)
SPRITES.bin      |     176|
SPRITES.tab      |      64|
SPRTABLE.bin     |     174|
VOXOBJ.bin       |       0|
VOXOBJ.tab       |      32|empty table

### Read, but not used

The game reads these at startup, but seems to do nothing with them.

File Name        |FileSize|Description
-----------------|-------:|-----------
FONTS.bin        |   22432|presumably font graphics; they're named inside
GAMETEXT.bin     |   69376|Old version of gametext, has unused dialogue
GAMETEXT.tab     |   20672|
SAVEGAME.bin     |    6144|vaguely similar to an actual savegame file
SAVEGAME.tab     |      32|
SCREENS.bin      |  307232|contains two unused images, never accessed
SCREENS.tab      |      32|offsets into SCREENS.bin


# Non-map directories in the disc root
Dir Name| Description
--------|------------
[audio](Audio)|all sound effect archives, midi
card    |save file icons for display in console's memory card menu
gametext|the used gametext files for each map
modules |two files that appear to be unused
musyxbin|two empty dirs
savegame|save game files used for debug chapter select
[streams](AudioStreams)|audio streams (long voice clips, music?)

# Files that need investigation

## Animation related
* /[mapname]/ANIMCURV.bin,tab
* /CAMACTIO.bin - format?
* /MODANIM.BIN,TAB - presumably model animations
* /PREANIM.BIN,TAB - presumably animation
* /WEAPONDA.bin - format? what exactly is in here?

## Graphics
* /TEXPRE.bin,tab - related to PREANIM? textures?
* /TEXTABLE.bin - textures?

## Map related
* /[mapname]/VOXMAP.bin,tab - Voxel map?
* /HITS.bin,tab
    * must be related to map hit boxes
    * modXX files refer to these
* /TRKBLK.tab
* /modXX.zlb.bin, /modXX.tab
    * Each map has one of these, but there are also copies in the disc root. Are the copies used? Are they different? Why do only a few of them have a `.tab` file?

## Objects
* /MODLINES.bin,tab - objects refer to these somehow
* /OBJEVENT.bin
* /OBJHITS.bin - object hitboxes? related to HITS.bin?

## Scripting related
* /[mapname]/OBJSEQ2C.tab
* /[mapname]/OBJSEQ.bin,tab

## Text
* /GAMETEXT.bin,tab - used? format?
    * pretty sure this is unused, but it contains old versions of dialogue, so interesting to look into.

## Unknown
* [/CHAPBITS.bin](ChapBits) - almost all zeros
    * is it used? what is it?
    * related to debug chapter select?
    * Seems like 5 entries per GameBit
* /DLLS.tab - almost empty
    * is it used? what is it?
* /LACTIONS.bin
    * The game reads 0x28-byte entries from it, but does nothing with them.
* /SAVEGAME.bin,tab - used?
    * maybe related to debug chapter select? or old demo code?
* /TABLES.bin,tab - used?
* /[mapname]/BLOCKS.bin,tab
    * these files don't actually exist, but they're listed along with the other map asset files. The routine that loads assets ignores this entry and loads `modXX.zlb.bin` instead. These files might exist in the demo version?

## Empty files
* /CACHEFONTSTAB.bin
* /CACHEFONTSTEX.bin
* /VOXOBJ.bin,tab
* /musyxbin/global, /musyxbin/starfox - empty directories

Should see if these are still referenced in the code, compare to demo version, etc
