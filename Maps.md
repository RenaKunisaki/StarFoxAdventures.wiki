Each map has:
- an ID
- a `<mapname>.romlist.zlb` file (described [here](Romlist))
- a directory containing the map's [assets](Files)
- an entry in `MAPINFO.bin` which contains:
    - the map's name (not always displayed, sometimes truncated)
    - four unknown parameters (P1, P2, P3, P4)
        - P1 is 4 in Arwing maps
        - P2 is always 6

Some of the directory names here are guessed. There are two directories,
`desert` and `lightfoot`, that don't seem to fit in the table.

ID|Romlist        |Directory Name|Name from MAPINFO.bin       |P1|P2|P3|P4|Note
--|---------------|--------------|----------------------------|--|--|--|--|----
00|frontend       |shipbattle    |Ship Battle                 |00|06|00|00|Start of game, Krystal vs ship
01|frontend2      |frontend      |ZNot Used - Front End2      |03|06|00|00|only map where P1 = 3
02|dragrock       |dragrock      |Dragon Rock - Top           |00|06|00|00|
03|krazoapalace   |              |ZNot Used - Krazoa Palace   |00|06|00|00|Unused maps are prefixed with Z
04|temple         |volcano       |Volcano Force Point         |00|06|00|00|
05|hightop        |              |Rolling Demo - Just In Case |00|06|00|00|
06|discovery      |dfalls        |ZNot Used - Discovery Falls |00|06|00|00|
07|hollow         |swaphol       |ThornTail Hollow            |00|06|00|00|Originally called SwapStone Hollow
08|hollow2        |swapholbot    |ThornTail Hollow - Undergro |00|06|00|00|
09|mazecave       |mazecave      |MazeTest                    |00|06|00|00|
0a|wastes         |nwastes       |SnowHorn Wastes             |00|06|00|00|
0b|warlock        |warlock       |Krazoa Palace               |00|06|00|00|Originally called Warlock Mountain
0c|fortress       |crfort        |CloudRunner Fortress        |00|06|00|00|
0d|wallcity       |wallcity      |Walled City                 |00|06|00|00|
0e|swapcircle     |swapcircle    |LightFoot Village           |00|06|00|00|
0f|cloudtreasure  |cloudtreasure |ZNot Used - CloudRunner - T |00|06|00|00|
10|clouddungeon   |clouddungeon  |CloudRunner - Dungeon       |00|06|00|00|
11|cloudtrap      |              |ZNot Used - CloudRunner - T |00|06|00|00|
12|moonpass       |mmpass        |Moon Mountain Pass          |00|06|00|00|
13|snowmines      |darkicemines  |DarkIce Mines - Top         |00|06|00|00|
14|krashrin2      |              |ZNot Used - Krazoa Shrine   |00|06|00|00|
15|kraztest       |              |Ocean Force Point - Bottom  |00|06|00|00|
16|krazchamber    |              |krazchamber                 |00|06|00|00|
17|newicemount    |icemountain   |Ice Mountain                |00|06|00|00|
18|newicemount2   |              |ZNot Used - Ice Mountain 2  |00|06|00|00|
19|newicemount3   |              |ZNot Used - Ice Mountain 3  |00|06|00|00|
1a|animtest       |animtest      |Animtest                    |00|06|00|00|unused? the game reads its files at various points. contains only one object, `setuppoint`
1b|snowmines2     |darkicemines2 |DarkIce Mines - Bottom      |00|06|00|00|
1c|snowmines3     |bossgaldon    |BOSS DarkIce                |00|06|00|00|
1d|capeclaw       |capeclaw      |Cape Claw                   |00|06|00|00|
1e|insidegal      |insidegal     |ZNot Used - Inside Galleon  |00|06|00|00|
1f|dfshrine       |dfshrine      |Test Of Combat              |00|06|00|00|
20|mmshrine       |mmshrine      |Test Of Fear                |00|06|00|00|
21|ecshrine       |ecshrine      |Test Of Skill               |00|06|00|00|
22|gpshrine       |gpshrine      |Test Of Knowledge           |00|06|00|00|
23|diamondbay     |dbay          |ZNot Used - Diamond Bay     |00|06|00|00|
24|earthwalker    |              |ZNot Used - EarthWalker Tem |00|06|00|00|
25|willow         |              |ZNot Used - Willow Grove    |00|06|00|00|
26|arwing         |arwing        |ArWing Level - Andross      |04|06|00|00|
27|dbshrine       |dbshrine      |Test Of Strength            |00|06|00|00|
28|nwshrine       |nwshrine      |BOSS Scales                 |00|06|00|00|
29|ccshrine       |worldmap      |World Map                   |04|06|00|00|choosing where to fly to
2a|wgshrine       |              |ZNot Used - WGShrine        |00|06|00|00|
2b|cloudrace      |cloudrace     |CloudRunner - Race          |00|06|00|00|
2c|finalboss      |bossdrakor    |BOSS Drakor                 |00|06|00|00|
2d|wminsert       |              |ZNot Used - WMinsert        |00|06|00|00|
2e|snowmines4     |              |ZNot Used - DarkIce Mines - |00|06|00|00|
2f|snowmines5     |              |ZNot Used - DarkIce Mines - |00|06|00|00|
30|trexboss       |bosstrex      |BOSS TRex                   |00|06|00|00|
31|mikelava       |              |ZNot Used - MikesLava       |00|06|00|00|
32|dfptop         |dfptop        |Ocean Force Point - Top     |00|06|00|00|
33|swapstore      |shop          |Shop                        |00|06|00|00|ThornTail store
34|dragbot        |dragrockbot   |Dragon Rock - Bottom        |00|06|00|00|
35|kamdrag        |              |ZNot Used - BOSS Kamerian D |00|06|00|00|
36|magicave       |magiccave     |Magic Cave - Small\Big      |00|06|00|00|caves where staff upgrades are found - has backslash
37|duster         |              |ZNot Used - Duster Cave     |00|06|00|00|
38|linkb          |linkb         |LinkB - Ice2Wastes          |00|06|00|00|
39|cloudjoin      |              |ZNot Used - CloudRunner2Rac |00|06|00|00|
3a|arwingtoplanet |arwingtoplanet|Arwing to Planet            |04|06|00|00|flying to Dino Planet
3b|arwingdarkice  |arwingdarkice |Arwing Darkice              |04|06|00|00|
3c|arwingcloud    |arwingcloud   |Arwing Cloud                |04|06|00|00|
3d|arwingcity     |arwingcity    |Arwing City                 |04|06|00|00|
3e|arwingdragon   |arwingdragon  |Arwing Dragon               |04|06|00|00|
3f|gamefront      |gamefront     |Game Front                  |04|06|00|00|title screen
40|linklevel      |linklevel     |LinkK - Nik Test            |00|06|00|00|
41|greatfox       |greatfox      |Great Fox                   |00|06|00|00|probably first scene where Fox receives mission
42|linka          |linka         |LinkA - Warpstone to Others |00|06|00|00|
43|linkc          |linkc         |LinkC - Wastes to Hollow    |00|06|00|00|
44|linkd          |linkd         |LinkD - Darkmines top 2 bot |00|06|00|00|
45|linke          |linke         |LinkE - hollow to moon pass |00|06|00|00|
46|linkf          |linkf         |LinkF - moonpass to volcano |00|06|00|00|
47|linkg          |linkg         |LinkG - hollow to lightfoot |00|06|00|00|
48|linkh          |linkh         |LinkH - lightfoot to capecl |00|06|00|00|
49|linkj          |linkj         |LinkJ - capeclaw 2 ocean fo |00|06|00|00|
4a|linki          |linki         |LinkI - CloudRunner2Race    |00|06|00|00|
4b|dfpodium       |              |dfpodium                    |01|06|00|00|first param = 1 from here on (=param 3, 4 are valid? or no directory?)
4c|dfcradle       |              |dfcradle                    |01|06|00|00|names suggest later development
4d|dfcavehatch1   |              |dfcavehatch1                |01|06|00|00|
4e|dfcavehatch2   |              |dfcavehatch2                |01|06|00|00|
4f|scstatue       |              |scstatue                    |01|06|00|00|
50|galleonship    |              |galleonship                 |01|06|00|8E|
51|cfgalleon      |              |cfgalleon                   |01|06|00|CE|
52|cfgangplank    |              |cfgangplank                 |01|06|00|00|
53|nwtreebridge   |              |nwtreebridge                |01|06|00|00|
54|cfdungeonblock |              |cfdungeonblock              |01|06|00|B3|
55|cloudrunnermap |              |cloudrunnermap              |01|06|00|8C|
56|ccbridge       |              |ccBridge                    |01|06|00|99|
57|cfcolumn       |              |cfcolumn                    |01|06|07|82|
58|nwboulder      |              |nwboulder                   |01|06|00|00|
59|cfprisondoor   |              |cfprisondoor                |01|06|00|C1|
5a|cfprisoncage   |              |cfprisoncage                |01|06|01|27|
5b|nwtreebridge2  |              |nwtreebridge2               |01|06|01|DB|
5c|dim2iceblock1  |              |dim2 ice block1             |01|06|07|C7|
5d|dimpushblock   |              |dimpushblock                |01|06|01|CB|
5e|dim2iceblock2  |              |dim2 ice block2             |01|06|07|C9|
5f|dimhornplinth  |              |dimhornplinth               |01|06|00|00|
60|nwshcolpush    |              |nwshcolpush                 |01|06|00|00|
61|dim2lift       |              |dim2lift                    |01|06|00|00|
62|dim2icefloe    |              |dim2icefloe                 |01|06|01|11|
63|dim2icefloe1   |              |dim2icefloe1                |01|06|01|09|
64|dim2icefloe2   |              |dim2icefloe2                |01|06|01|0D|
65|cfliftplat     |              |cfliftplat                  |01|06|00|00|
66|imspacecraft   |              |imspacecraft                |01|06|01|68|
67|dimbossgut     |              |dimbossgut                  |01|06|01|55|
68|wmcolrise      |              |wmcolrise                   |01|06|01|5D|
69|vfpslide1      |              |vfpslide1                   |01|06|03|BA|
6a|vfpslide2      |              |vfpslide2                   |01|06|03|C0|
6b|drpushcart     |              |drpushcart                  |01|06|04|18|
6c|drliftplat     |              |drliftplat                  |01|06|03|B1|
6d|dim2stonepillar|              |dim2stonepillar             |01|06|00|F2|
6e|bossdrakorflatr|              |bossdrakorrock              |01|06|07|DF|
6f|wcbouncycrate  |              |wcbouncycrate               |01|06|04|FE|
70|wcpushblock    |              |wcpushblock                 |01|06|05|15|
71|wctemplelift   |              |wctemplelift                |01|06|05|28|
72|KamColumn      |              |kameriancolumn              |01|06|00|00|
73|dbstepstone    |              |dbstepstone                 |01|06|00|00|
74|vfppushblock   |              |vfppushblock                |01|06|08|57|
