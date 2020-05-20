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

.bin             |Bin Size|.tab        |Tab Size|Description
-----------------|-------:|------------|-------:|-----------
AMAP.BIN         |  206240|AMAP.TAB    |    5056|related to [Animation](Animation)
BITTABLE.BIN     |   15680|(none)      |       -|[game bits](GameBits)?
CACHEFONTSTAB.bin|       0|(none)      |       -|empty file
CACHEFONTSTEX.bin|       0|(none)      |       -|empty file
CAMACTIO.bin     |    2048|(none)      |       -|maybe old version of CAMACTIONS.bin? not quite identical
CAMACTIONS.bin   |    2048|(none)      |       -|?
CHAPBITS.bin     |   81920|(none)      |       -|[almost all zeros](ChapBits)
(none)           |       -|DLLS.tab    |      32|? almost empty
ENVFXACT.bin     |   98304|(none)      |       -|old ENVFXACTIONS.bin? many differences
ENVFXACTIONS.bin |   98304|(none)      |       -|?
FONTS.bin        |   22432|(none)      |       -|presumably font graphics; they're named inside
GAMETEXT.bin     |   69376|GAMETEXT.tab|   20672|Old version of gametext, not used(?)
globalma.bin     |     768|(none)      |       -|related to map blocks
globalmap.bin    |     608|(none)      |       -|old version of globalma.bin?
HITS.bin         |  392544|HITS.tab    |    6400|object hitboxes?
LACTIONS.bin     |   40960|(none)      |       -|?
MAPINFO.bin      |    3744|(none)      |       -|name, type, params for each map - [Map List](MapList)
MAPS.bin         |  111648|MAPS.tab    |    3296|related to map blocks
MODANIM.BIN      |   11232|MODANIM.TAB |    2528|? related to [Animation](Animation)
MODLINES.bin     |    7424|MODLINES.tab|     192|?
OBJECTS.bin      |  301696|OBJECTS.tab |    5920|[Object definitions](Objects)
OBJECTS.bin2     |  301952|(none)      |       -|old unused version? many differences
OBJEVENT.bin     |    9568|(none)      |       -|?
OBJHITS.bin      |   27584|(none)      |       -|hitboxes? looks like a sparse table
OBJINDEX.bin     |    4384|(none)      |       -|maps object IDs to different IDs
PREANIM.BIN      |  946880|PREANIM.TAB |   10400|?
SAVEGAME.bin     |    6144|SAVEGAME.tab|      32|? mostly empty; .tab contains one entry
SCREENS.bin      |  307232|SCREENS.tab |      32|looks like u16 width, height, pixels[] (but isn't?)
SPRITES.bin      |     176|SPRITES.tab |      64|? tiny file
SPRTABLE.bin     |     174|(none)      |       -|?
TABLES.bin       |     736|TABLES.tab  |      96|?
TEXPRE.bin       |  482048|TEXPRE.tab  |     832|textures for something (sort of "TEX2")
TEXTABLE.bin     |    6496|(none)      |       -|?
(none)           |       -|TRKBLK.tab  |     160|?
VOXOBJ.bin       |       0|VOXOBJ.tab  |      32|empty file and table
WARPTAB.bin      |    2048|(none)      |       -|[Warp destinations](Warptab)
WEAPONDA.bin     |   51264|(none)      |       -|weapon data?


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
