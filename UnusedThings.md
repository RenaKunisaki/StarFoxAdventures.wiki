# Unused Files
TODO confirm these are all unused

- /CACHEFONTSTAB.bin, /CACHEFONTSTEX.bin: both 0 bytes
- /DLLS.tab: presumably for an old DLL system
- /VOXOBJ.bin, /VOXOBJ.tab: both 0 bytes, presumably related to [map]/VOXMAP.[bin,tab]
- /splashScreen.bin: unused splash screen image
- /dfalls: unused map
- /frontend: unused map
- /swapcircle: unused map
- /modules: two unused files
    - Assumed to be part of Dolphin OS' module system that the game doesn't actually use
- /musyxbin: empty directories

## Older versions of files
A handful of files have an older, unused version left on the disc.

Unused              | Used                          | Note
--------------------|-------------------------------|------
/CAMACTIO.bin       |/CAMACTIONS.bin                |
/GAMETEXT.[bin,tab] |/gametext/...                  |
/globalmap.bin      |/globalma.bin                  |Shorter name is used version, unlike most
/OBJECTS.bin2       |/OBJECTS.bin                   |
/modXX.[zlb.bin,tab]|/[map name]/modXX.[zlb.bin,tab]|


# misc unsorted notes

- the map `dbay` has `animtest` as its parent
- the lighting debug object loads sometimes in DarkIce Mines. still doesn't appear to function.
    - The object is "LGTDirectio", ID 0079, def 061C
    - its ObjectFileStruct.fileId = 0x2AA which is the lighting debug
    - I think this is actually the light itself and just has leftover nonfunctional debug code attached
- game text ID 0x02AC is used for the map screen but it has some unused entries:
    - Level [unused]
    - Choose
    - Select
    - Map [unused]
    - Rotate
    - Zoom
    - OK
    - Exit
    - TM &  2002 NINTENDO  GAME BY RARE [unused]
- the FrontEnd gametext.bin contains unused strings:
    - Xmas Mode
    - Play full game
    - GAME SELECT
    - PREVIOUSLY ON

- warping to map 0x5D gives us AnimTest which is an empty void where Krystal does an animation and then the map reloads
    - after reloading a few times it crashes
    - the objects are: objPtr = 816B22A0 nObjs = 7

- code: 042AB410 38000958
    replaces the fireball spell with an unused(?) rapid-fire laser whose model is missing

Obj|Address |Name       |ID  |Def |ModelPtr|XPos     |YPos     |ZPos     |Ch
---|--------|-----------|----|----|--------|---------|---------|---------|--
  0|812FB760|KP_Transpor|0025|059A|812FB86C|+19373.80|   +23.00|+30080.00| 0
  1|812FB880|KP_Transpor|0025|059A|812FB98C|+13440.99|  +973.00|+30397.73| 0
  2|81337280|AnimCamera |0010|001E|8133738C|+13440.99|  +973.00|+30397.73| 0
  3|8133B8C0|Override   |0010|0006|8133B9CC|+13440.99|  +973.00|+30397.73| 0
  4|81336D00|Override   |0010|0006|81336E0C|+13440.99|  +973.00|+30397.73| 0
  5|806EDD00|Krystal    |0001|001F|806EDE0C|+13440.99|  +973.00|+30397.73| 2
  6|8133A420|fox_shield |0030|0773|8133A52C|+13440.99|  +973.00|+30397.73| 0

    map ID is 5 "ZNot Used - Krazoa Palace"
    Coords: +13440.99  +973.00 +30397.73  Cell   14   40 @ 8960 25600
    Anim 035A

neither ID or Def is the index in OBJECTS.bin

# Display debug objects
Hugo Peters discovered this AR/Gecko code for the kiosk demo to make invisible debug/trigger objects visible:

    0402f438 5480003c
    0402f43c 901e0044
    0402f440 60000000
    0402f444 60000000

Gilgamesh ported it to other versions:

US version 1.00

    0402D820 5480003C
    0402D824 901E0044
    0402D828 60000000
    0402D82C 60000000

US version 1.01

    0402D918 5480003C
    0402D91C 901E0044
    0402D920 60000000
    0402D924 60000000

Japan version 1.00

    0402D840 5480003C
    0402D844 901E0044
    0402D848 60000000
    0402D84C 60000000

Japan version 1.01

    0402D918 5480003C
    0402D91C 901E0044
    0402D920 60000000
    0402D924 60000000

Europe versions 1.00 & 1.01

    0402D9B4 5480003C
    0402D9B8 901E0044
    0402D9BC 60000000
    0402D9C0 60000000
