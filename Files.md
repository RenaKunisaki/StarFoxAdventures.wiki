Most files on the disc are pairs of `.bin` (the actual data) and `.tab` (a table of offsets into the `.bin`).

# Files specific to each map
These files are found in each [map directory](Maps).

In order to improve load time, every map has its own copy of every asset it uses. Thus to load a map, the game only needs to read a few large files (which is much faster than seeking around to load several small files) and convert offsets into pointers. This comes at the expense of disc space, but since discs have a fixed capacity, this is a non-issue.

.bin          |.tab        |Description
--------------|------------|-----------
ANIM.BIN      |ANIM.TAB    |character animations
ANIMCURV.bin  |ANIMCURV.tab|contains many "SEQA" headers
modXX.zlb.bin |modXX.tab   |? XX is different numbers for each map
MODELIND.bin  |(none)      |maps model IDs to different IDs (make them negative to prevent this)
MODELS.bin    |MODELS.tab  |Character models
(none)        |OBJSEQ2C.tab|?
OBJSEQ.bin    |OBJSEQ.tab  |lots of flags?
TEX0.bin      |TEX0.tab    |Textures, eg environment
TEX1.bin      |TEX1.tab    |Textures, eg characters
VOXMAP.bin    |VOXMAP.tab  |ZLB archives; related to map? (voxel?)

Each of these names are also present in the disc root. Not sure if they're used.
Not every `modXX.zlb.bin` has a corresponding `modXX.tab` in the root.


# Data files in the disc root
Excludes the map-specific files mentioned above.

.bin             |.tab        |Description
-----------------|------------|-----------
AMAP.BIN         |AMAP.TAB    |related to [Animation](Animation)
BITTABLE.BIN     |(none)      |game bits?
CACHEFONTSTAB.bin|(none)      |empty file
CACHEFONTSTEX.bin|(none)      |empty file
CAMACTIO.bin     |(none)      |maybe old version of CAMACTIONS.bin? not quite identical
CAMACTIONS.bin   |(none)      |?
CHAPBITS.bin     |(none)      |almost all zeros
(none)           |DLLS.tab    |? almost empty
ENVFXACT.bin     |(none)      |old ENVFXACTIONS.bin? many differences
ENVFXACTIONS.bin |(none)      |?
FONTS.bin        |(none)      |presumably font graphics; they're named inside
GAMETEXT.bin     |GAMETEXT.tab|Old version of gametext, not used(?)
globalma.bin     |(none)      |old globalmap.bin? longer
globalmap.bin    |(none)      |?
HITS.bin         |HITS.tab    |object hitboxes?
LACTIONS.bin     |(none)      |?
MAPINFO.bin      |(none)      |name, type, params for each map - [MAPINFO.bin](Mapinfo)
MAPS.bin         |MAPS.tab    |? possibly minimap graphics?
MODANIM.BIN      |MODANIM.TAB |? related to [Animation](Animation)
MODLINES.bin     |MODLINES.tab|?
OBJECTS.bin      |OBJECTS.tab |[Object definitions](Objects)
OBJECTS.bin2     |(none)      |old unused version? many differences
OBJEVENT.bin     |(none)      |?
OBJHITS.bin      |(none)      |hitboxes? looks like a sparse table
OBJINDEX.bin     |(none)      |maps object IDs to different IDs
PREANIM.BIN      |PREANIM.TAB |?
SAVEGAME.bin     |SAVEGAME.tab|? mostly empty; .tab contains one entry
SCREENS.bin      |SCREENS.tab |looks like u16 width, height, pixels[] (but isn't?)
SPRITES.bin      |SPRITES.tab |? tiny file
SPRTABLE.bin     |(none)      |?
TABLES.bin       |TABLES.tab  |?
TEXPRE.bin       |TEXPRE.tab  |textures for something (sort of "TEX2")
TEXTABLE.bin     |(none)      |?
(none)           |TRKBLK.tab  |?
VOXOBJ.bin       |VOXOBJ.tab  |empty file and table
WARPTAB.bin      |(none)      |[Warp destinations](Warptab)
WEAPONDA.bin     |(none)      |weapon data?


# Misc files in the disc root
File Name       |Description
----------------|-----------
apploader.img   |the bootloader
boot.dol        |the main executable
openingXX.bnr   |(XX=EU,JP,US,(blank)) banner image for somewhere
splashScreen.bin|[Unused splash screen](https://tcrf.net/File:Starfoxadv-splashscreen.png)
starfox.thp     |title screen movie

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
