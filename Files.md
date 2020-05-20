Most files on the disc are pairs of `.bin` (the actual data) and `.tab` (a table of offsets into the `.bin`).

# Files specific to each map
These files are found in each [map directory](MapList).

In order to improve load time, every map has its own copy of every asset it uses. Thus to load a map, the game only needs to read a few large files (which is much faster than seeking around to load several small files) and convert offsets into pointers. This comes at the expense of disc space, but since discs have a fixed capacity, this is a non-issue.

.bin          |.tab        |Description
--------------|------------|-----------
ANIM.BIN      |ANIM.TAB    |[character animations](Animation)
ANIMCURV.bin  |ANIMCURV.tab|contains many "SEQA" headers
modXX.zlb.bin |modXX.tab   |[map geometry and structure](MapLoading#modXX.zlb.bin and modXX.tab)
MODELIND.bin  |(none)      |maps model IDs to different IDs (make them negative to prevent this)
MODELS.bin    |MODELS.tab  |[Character models](Models)
(none)        |OBJSEQ2C.tab|?
OBJSEQ.bin    |OBJSEQ.tab  |lots of flags? probably scripting
TEX0.bin      |TEX0.tab    |[Textures](Textures), eg environment
TEX1.bin      |TEX1.tab    |[Textures](Textures), eg characters
VOXMAP.bin    |VOXMAP.tab  |ZLB archives; related to map? (voxel?)

Each of these names are also present in the disc root. Not sure if they're used.
Not every `modXX.zlb.bin` has a corresponding `modXX.tab` in the root.


# Data files in the disc root
Excludes the map-specific files mentioned above.

.bin             |.tab        |Bin Size|Tab Size|Description
-----------------|------------|-------:|-------:|-----------
AMAP.BIN         |AMAP.TAB    |  206240|    5056|related to [Animation](Animation)
BITTABLE.BIN     |(none)      |   15680|       -|[game bits](GameBits)?
CACHEFONTSTAB.bin|(none)      |       0|       -|empty file
CACHEFONTSTEX.bin|(none)      |       0|       -|empty file
CAMACTIO.bin     |(none)      |    2048|       -|maybe old version of CAMACTIONS.bin? not quite identical
CAMACTIONS.bin   |(none)      |    2048|       -|?
CHAPBITS.bin     |(none)      |   81920|       -|[almost all zeros](ChapBits)
(none)           |DLLS.tab    |       -|      32|? almost empty
ENVFXACT.bin     |(none)      |   98304|       -|old ENVFXACTIONS.bin? many differences
ENVFXACTIONS.bin |(none)      |   98304|       -|?
FONTS.bin        |(none)      |   22432|       -|presumably font graphics; they're named inside
GAMETEXT.bin     |GAMETEXT.tab|   69376|   20672|Old version of gametext, not used(?)
globalma.bin     |(none)      |     768|       -|related to map blocks
globalmap.bin    |(none)      |     608|       -|old version of globalma.bin?
HITS.bin         |HITS.tab    |  392544|    6400|object hitboxes?
LACTIONS.bin     |(none)      |   40960|       -|?
MAPINFO.bin      |(none)      |    3744|       -|name, type, params for each map - [Map List](MapList)
MAPS.bin         |MAPS.tab    |  111648|    3296|related to map blocks
MODANIM.BIN      |MODANIM.TAB |   11232|    2528|? related to [Animation](Animation)
MODLINES.bin     |MODLINES.tab|    7424|     192|?
OBJECTS.bin      |OBJECTS.tab |  301696|    5920|[Object definitions](Objects)
OBJECTS.bin2     |(none)      |  301952|       -|old unused version? many differences
OBJEVENT.bin     |(none)      |    9568|       -|?
OBJHITS.bin      |(none)      |   27584|       -|hitboxes? looks like a sparse table
OBJINDEX.bin     |(none)      |    4384|       -|maps object IDs to different IDs
PREANIM.BIN      |PREANIM.TAB |  946880|   10400|?
SAVEGAME.bin     |SAVEGAME.tab|    6144|      32|? mostly empty; .tab contains one entry
SCREENS.bin      |SCREENS.tab |  307232|      32|looks like u16 width, height, pixels[] (but isn't?)
SPRITES.bin      |SPRITES.tab |     176|      64|? tiny file
SPRTABLE.bin     |(none)      |     174|       -|?
TABLES.bin       |TABLES.tab  |     736|      96|?
TEXPRE.bin       |TEXPRE.tab  |  482048|     832|textures for something (sort of "TEX2")
TEXTABLE.bin     |(none)      |    6496|       -|?
(none)           |TRKBLK.tab  |       -|     160|?
VOXOBJ.bin       |VOXOBJ.tab  |       0|      32|empty file and table
WARPTAB.bin      |(none)      |    2048|       -|[Warp destinations](Warptab)
WEAPONDA.bin     |(none)      |   51264|       -|weapon data?


# Misc files in the disc root
File Name       |FileSize|Description
----------------|-------:|-----------
apploader.img   |  113508|the bootloader
boot.dol        | 3398976|the main executable
openingXX.bnr   |    6496|(XX=EU,JP,US,(blank)) banner image for somewhere
splashScreen.bin|  614400|[Unused splash screen](https://tcrf.net/File:Starfoxadv-splashscreen.png)
starfox.thp     |48931320|title screen movie

(XXX is apploader.img actually in the filesystem, or is it its own disc partition and I just copied it there?)


# Non-map directories in the disc root:
Dir Name| Description
--------|------------
audio   |all sound effect archives, midi
card    |save file icons for display in console's memory card menu
gametext|the used gametext files for each map
modules |two files that appear to be unused
musyxbin|two empty dirs
savegame|save game files used for debug chapter select
streams |audio streams (long voice clips, music?)
