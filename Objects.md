Some objects have a prefix explaining where they're meant to be used or what they are:

Prefix |Meaning
-------|--------
Anim   |cutscene
AND    |Andross
ARW    |Arwing (flying shmup sections)
BGS    |only one instance, "BGSweapon"
CC     |Cape Claw
CF     |CloudRunner Fortress
CFGC   |
comm   |pause menu ("communicator")
CNT    |control objects
CR     |CloudRunner Race?
DB     |Diamond Bay
DBSH   |Diamond Bay Shrine
DF     |Dfalls
DFSH   |Dfalls Shrine
DFP    |Dragon Force Point?
Die    |death cutscene
DIM    |DarkIce Mines
DIM2   |DarkIce Mines 2
DR     |DragonRock
ECSH   |? Shrine
FE     |
Front  |title screen
GC     |
GF     |Great Fox (title screen, cutscenes)
GFRONT |title screen (unused?)
GM     |Game Maze (cheat tokens)
GPSH   |GP shrine
IM     |Ice Mountain
KP     |Krazoa Palace? (but see WM)
KT     |T-Rex Boss
LGT    |lighting
LINK*  |corridors between maps
LF     |Lightfoot Village
MC     |Magic Cave (where staff upgrades are found)
MMSH   |Moon Mountain Shrine
MMP    |Moon Mountain Pass
MS     |
NW     |SnowHorn Wastes
NWSH   |SnowHorn Wastes Shrine
OFP    |Ocean Force Point
SB     |Ship Battle (Krystal shooting down ship at start of game)
SC     |SwapCircle (Lightfoot Village)
SH     |ThornTail Hollow (internally called SwapHol)
SKY    |sky decals (sun, moon...)
SP     |Shop
Trig   |trigger for events?
VFP    |Volcano Force Point
WC     |Walled City
WM     |Krazoa Palace (internally "Warlock", was once called Warlock Mountain)
WORLD  |world map (in orbit)

After the prefix, some names follow helpful patterns:

Name     |Meaning
---------|-------
Badge    |icon above someone's head
CAMERA   |camera control/viewpoint
Cont     |control (sets parameters for area)
Dummy    |unused placeholder
Duster   |Bafomdad (1up)
InfoText |sign explaining the area
LevelCo  |truncation of "Level Control", see Cont
levco    |see Cont
LGT      |light
pickobj  |
Pilot    |characters on title screen
Sabre    |Fox (was called Sabre in early development)
Seq      |used in an animation sequence
textblock|unused?

* Obj#: The object ID (index into OBJECTS.tab/bin)
* Def#: The "real" object ID (index in OBJINDEX.bin)
* Obj Name: The name in the object data
* Models: The first 4 model IDs
* DLL: Which DLL this object loads
* NP: Number of "player objects" this object creates
* Description: Some explanation

Obj#|Def#|Obj Name   |Models              |DLL |NP|Description
----|----|-----------|--------------------|----|--|-----------
0000|0080|DummyObject|0000                |FFFF| 0|
0001|0648|AnimDummy  |0000                |00C6| 0|
0002|0000|Sabre      |04E8 0001 04E9      |FFFF| 2|Fox player character
0003|001F|Krystal    |04E8 0001 04E9      |FFFF| 2|Krystal player character
0004|0024|Tricky     |0003                |00C4| 2|
0005|0244|TrickyBadge|0007                |FFFF| 0|
0006|0254|TrickyBadge|0008                |FFFF| 0|
0007|01C1|AnimTrickyB|0007                |00C6| 0|
0008|0025|ModelsWithT|0004 0005 0006 00B5 |FFFF| 0|
0009|0164|AnimTricky |0003                |00C6| 0|
000A|025A|AnimKyte   |0009                |00C6| 0|
000B|0175|TrickyExcla|0004                |FFFF| 0|"!" over Tricky's head
000C|017C|TrickyQuest|0005                |FFFF| 0|"?" over Tricky's head
000D|017B|TrickyFood |0006                |FFFF| 0|mushroom over Tricky's head
000E|0023|sword      |0467                |00E2| 0|crashes :(
000F|0069|staff      |007E                |00E2| 0|
0010|0773|fox_shield |0084                |00E5| 0|shield effect when using staff
0011|066A|BackPack   |0087                |FFFF| 0|Fox's backpack
0012|063C|groundquake|0014 0013           |FFFF| 0|effect for ground quake attack
0013|06A7|staffAnim  |007E                |00C6| 0|
0014|0836|omni_shield|0085                |00E5| 0|
0015|064E|staffEnd   |0081 007F 0080 0082…|FFFF| 0|
0016|06E7|AnimStandar|0081                |00C6| 0|
0017|0033|SCweaponT1 |0077                |FFFF| 0|
0018|0311|animSCweapo|0077                |00C6| 0|
0019|05F9|SCweaponT2 |0078                |FFFF| 0|
001A|05FA|SCweaponT3 |0079                |FFFF| 0|
001B|05FE|SCweaponT4 |007A                |FFFF| 0|
001C|06F1|LFweaponT1 |007B                |FFFF| 0|
001D|06F2|LFweaponT2 |007C                |FFFF| 0|
001E|07A5|BGSweapon  |007D                |FFFF| 0|
001F|014B|projball   |048A 0489           |00E3| 0|fireball shot from staff
0020|083E|AnimProjBal|048A 0489           |00E3| 0|
0021|0655|rapidFireLa|0487                |029B| 0|
0022|01B5|FlameThrowe|045F                |00E4| 0|
0023|01B7|FlameBall  |00AA                |00E4| 0|
0024|04AD|SkeetlaWall|0461                |00D4| 0|
0025|02CA|ChukChuk   |0034                |00CC| 0|
0026|0337|Kaldachom  |002F                |00D5| 0|
0027|0824|KaldachomMe|0030                |00D6| 0|
0028|02B9|Grimble    |002B                |00D0| 0|
0029|028D|TumbleWeedB|0039                |00D1| 0|
002A|03FD|TumbleWeedB|003A                |00D1| 0|
002B|04B9|TumbleWeedB|0039                |00D1| 0|
002C|04BE|TumbleWeedB|0039                |00D1| 0|
002D|00D8|GuardClaw  |001D                |00C9| 0|
002E|0613|GCRobotPatr|001E                |00C9| 6|
002F|03FE|Vambat     |003D                |00C9| 0|
0030|07C6|Firebat    |003D                |00C9| 0|
0031|07C8|HagabonMK2 |002E                |00C9| 0|jellyfish/Metroids in Krazoa Palace
0032|0642|Mikaladon  |0031                |00C9| 0|
0033|0457|SpittingEba|0035                |00C9| 0|
0034|0458|MutatedEba |0038                |00C9| 0|
0035|0842|snowworm   |0021                |00C9| 0|
0036|084B|snowworm_ba|0021                |00C9| 0|
0037|0851|Whirlpool  |04BB                |00C9| 0|
0038|025D|Rachnop    |0023                |00C9| 0|
0039|0251|PinPon     |002C                |00C9| 0|
003A|04D7|WB         |0032                |00C9| 0|annoying birds flying around TTH well
003B|084A|WBAnim     |0032                |00C6| 0|
003C|0369|Weevil     |0033                |00C9| 0|
003D|0427|BattleDroid|0041                |00C9| 0|
003E|058B|Kooshy     |002A                |00C9| 0|
003F|0666|KooshyHill |0046                |FFFF| 0|
0040|04AC|HoodedZyck |0029                |00C9| 0|
0041|06A2|FireCrawler|003F                |00C9| 0|
0042|06A3|RedEye     |003E                |00C9| 0|
0043|06A4|ShadowHunte|0040                |00C9| 0|
0044|06A5|SwampStride|0042                |00C9| 0|
0045|059D|Hagabon    |002D                |00DF| 0|
0046|05A3|SwarmBaddie|045F                |00E0| 0|
0047|05A6|WispBaddie |045F                |00E1| 0|
0048|055E|KaldachomSh|004E                |FFFF| 0|
0049|0742|LaserTurret|004E                |012E| 0|
004A|051B|KaldachomSp|0048                |00D7| 0|
004B|0869|FireCrawler|03B7                |00D7| 0|
004C|0669|PinPonSpike|0049                |00D8| 0|
004D|06B5|MikaBomb   |0048                |00DB| 0|
004E|000C|MikaBombSha|0048                |00DC| 0|
004F|0064|IceBall    |0044                |00CD| 0|
0050|030A|IceBallSmal|0044                |00CD| 0|
0051|02CB|ChukaChuck |0058                |00CD| 0|
0052|047B|Pollen     |0036                |00D9| 0|
0053|0482|PollenFragm|0037                |00DA| 0|
0054|039D|Tumbleweed1|004A 004B           |00D2| 0|
0055|03FB|Tumbleweed2|004C                |00D2| 0|
0056|04BA|Tumbleweed3|004A 004B           |00D2| 0|
0057|04C1|Tumbleweed4|004B                |00D2| 0|
0058|040A|Tumbleweed1|003B                |00D2| 0|
0059|040B|Tumbleweed2|003C                |00D2| 0|
005A|04BB|Tumbleweed3|003B                |00D2| 0|
005B|0639|GCRobotLigh|001F                |0150| 0|
005C|0652|GCRobotBlas|0476                |0240| 0|
005D|0614|GCRobotPatr|03A5                |017C| 0|
005E|0371|GCbaddieShi|004D                |00DD| 0|
005F|013A|sharpclawSn|0016                |00C9|10|
0060|0011|sharpclawGr|0017                |00C9|10|
0061|05E1|sharpclawSo|0018                |00C9|10|
0062|05B7|sharpclawCo|001A                |00C9|10|
0063|05B8|sharpclawAs|0019                |00C9|10|
0064|05B9|sharpclawSh|0017                |00C9|10|
0065|02FC|CannonClaw |0016                |00CF| 0|
0066|02FD|CannonClawO|0017                |00CF| 0|
0067|07A6|BossGeneral|004F                |00C9|10|
0068|0787|baddieInter|045F                |00DE| 0|
0069|0165|AnimSnowCla|0016                |00C6| 0|
006A|00BF|AnimSharpcl|0017                |00C6| 0|
006B|0698|AnimSharpcl|0018                |00C6| 0|
006C|0699|AnimSharpcl|001A                |00C6| 0|
006D|069A|AnimSharpcl|0019                |00C6| 0|
006E|0200|DIM_Boss   |0054                |01E0| 0|
006F|0155|DIM_BossGut|0055                |01E1| 0|
0070|024D|DIM_BossTon|0056                |01E2| 0|
0071|024C|DIM_BossGut|0057                |01E3| 0|
0072|034A|DIMBossIceS|0059 005A 005B 005C…|013E| 0|
0073|0290|DIM_BossSpi|0058                |01E5| 0|
0074|03CE|DIMSpellsto|02F2                |00C6| 0|
0075|0867|DIMSpellsto|02F2                |012E| 0|
0076|03F6|DIMbosscrac|045F                |01E6| 0|
0077|0661|DIMbossfire|045F                |01E7| 0|
0078|053B|AnimDrakor |0066                |00C6| 0|
0079|02AB|BossDrakor |0066                |024D| 0|
007A|070F|DrakorMissi|04D7 04D6           |0262| 0|
007B|0714|DrakorHover|0365                |0271| 0|
007C|07BD|DrakorEnerg|0498                |0241| 0|
007D|07BE|DrakorCrate|02B6                |0105| 0|
007E|07BF|DrakorSpell|02F4                |025E| 0|
007F|07A1|DRDebrisGir|035C                |011A| 0|
0080|0816|InfoTablet |010D                |012E| 0|
0081|07A2|DRDebrisPip|035D                |011A| 0|
0082|07A3|DRDebrisPip|035E                |011A| 0|
0083|0709|BossDrakorD|006C                |024E| 0|
0084|0750|Timer      |0336                |02B5| 0|
0085|070B|BossDarkorF|0000                |00E4| 0|
0086|070A|BossDrakorF|03A1                |0273| 0|
0087|04E1|BossDrakor_|0466                |0112| 0|
0088|0503|BossDrakor_|045F                |024C| 0|
0089|03D8|KT_RexLevel|0467                |024F| 0|
008A|03D9|KT_Rex     |006D 006E           |0250| 0|
008B|03DA|KT_RexSeque|0466                |0112| 0|
008C|03DB|KT_RexDoorP|0070                |0110| 0|
008D|03DC|KT_RexDoorT|0070                |0110| 0|
008E|03DD|KT_RexFloor|006F                |0251| 2|
008F|03E0|KT_Lazerwal|0000                |0252| 0|
0090|03E3|KT_Lazerlig|045F                |0253| 0|
0091|03E5|KT_Torch   |0071                |0128| 0|
0092|03E8|KT_Fallingr|045F                |0254| 0|
0093|03F4|KT_AnimSpel|02F2                |00C6| 0|
0094|0012|generalscal|0050                |01F5| 0|
0095|0827|CF_generals|0053                |01F5| 0|
0096|00BC|KytesMum   |0009                |0266| 0|Queen CloudRunner
0097|05E4|AnimKytesMu|0009                |00C6| 0|
0098|0664|AnimGuardCl|001D                |00C6| 0|
0099|0013|steggy     |0000                |00C6| 0|
009A|0016|Nutter     |0093                |00C6| 0|
009B|0068|Trex1      |003E                |0128| 0|
009C|008D|Krazoa     |0282                |00C6| 0|
009D|057C|AnimGuardCl|001D                |00C6| 0|
009E|063D|CFrunnersta|034B                |012E| 0|
009F|0645|CFrunnersta|034C                |012E| 0|
00A0|0653|CFLightPill|0177                |012E| 0|
00A1|00C0|CFLightWall|0178                |012E| 0|
00A2|0834|CFPressureS|0179                |01FE| 2|
00A3|0654|CFDungeonLi|017B                |012E| 0|
00A4|063E|CFGCrubble1|034D                |012E| 0|
00A5|063F|CFGCrubble2|034E                |012E| 0|
00A6|0640|CFGCrubble3|034F                |012E| 0|
00A7|0641|CFGCrubble4|0350                |012E| 0|
00A8|0643|CFGCpillbre|0351                |012E| 0|
00A9|0644|CFGCsmallbl|0352                |012E| 0|
00AA|061F|SkyDome    |0450                |012E| 0|
00AB|02B0|CFLevelCont|0467                |0164| 0|sets music
00AC|063B|CFCloudCalP|0324                |00ED| 0|
00AD|0633|CFAnimCloud|0324                |00C6| 0|
00AE|062D|CFCloudCall|0324                |FFFF| 0|
00AF|00B8|CloudPrison|0467                |0145| 0|
00B0|00D2|CloudShipCo|0467                |0146| 0|
00B1|00A0|CF_ObjCreat|0469                |0152| 0|
00B2|00B9|CFPrisonGua|0017                |014E| 2|
00B3|05E8|CFPickKryst|0086                |00ED| 0|
00B4|03ED|CFPowerLock|033A 033B           |0111| 0|
00B5|00C1|CFPrisonDoo|030A                |0110| 0|
00B6|05E9|CFWinPrison|0346                |0110| 0|
00B7|00C2|CFPrisonUnc|000E                |014F| 2|
00B8|011F|CFPerch    |031F                |0153| 4|
00B9|0127|CFPrisonCag|0320                |0154| 0|
00BA|0647|CFPrisonCag|0321                |00C6| 0|
00BB|00C3|CFGuardian |0093                |0148| 0|
00BC|0792|CFbrokenGra|0347 0348 0349 034A |015A| 0|
00BD|0791|CFbrokenGra|0347 0348 0349 034A |0166| 0|
00BE|079C|AnimCFGuard|0093                |00C6| 0|
00BF|05FB|CFbrokenWal|017C 017D 017E 017F…|015A| 0|
00C0|05FC|CFbrokenWal|017C 017D 017E 017F…|0166| 0|
00C1|0361|AnimSpell  |02EC                |00C6| 0|
00C2|00C5|CFWindLift |0319 031A           |0149| 0|
00C3|00BA|CFTreasWind|0047 0047           |0149| 0|
00C4|0089|CFGoldenPer|0327                |0112| 0|
00C5|0128|CFCageSwitc|0325                |0154| 0|
00C6|0574|CFDoubleSwi|0325                |0111| 0|
00C7|02A1|CFAttractor|0466                |015F| 0|
00C8|02B2|CFAnimSnowB|02FC                |00C6| 0|
00C9|02B4|CFRemovalSh|0017                |0165| 0|
00CA|02A4|CFMagicWall|0306                |0162| 0|
00CB|00C8|CFPowerDoor|0315                |00F4| 0|
00CC|00C9|CFPowerDoor|0316                |00C6| 0|
00CD|00CA|CFPowerDoor|0317                |00C6| 0|
00CE|00CB|CFPowerDoor|0318                |00C6| 0|
00CF|00D5|CFSlideDoor|0326                |015D| 0|
00D0|00B7|CFMainSlide|0326                |015D| 0|
00D1|00CD|CFCrate    |02E8                |012A| 0|
00D2|0830|CFSunTemple|0197                |0293| 0|
00D3|00CE|CFScalesGal|0096                |0151| 0|
00D4|0575|CF_DoorLigh|0345                |0131| 0|
00D5|0332|CF_MovDeckD|00B1                |0110| 0|
00D6|00CF|AnimSpaceCr|0072                |00C6| 0|
00D7|00D9|CFPowerCrys|031B                |00ED| 0|
00D8|00DF|CFPowerCrys|031C                |00ED| 0|
00D9|00E0|CFPowerCrys|031D                |00ED| 0|
00DA|00DA|CFPowerBase|0312 0313 0314      |014A| 0|
00DB|00DB|CFPowerCrys|031B                |00C6| 0|
00DC|00E1|CFPowerCrys|031C                |00C6| 0|
00DD|00E2|CFPowerCrys|031D                |00C6| 0|
00DE|075A|CFSmallPowe|031B                |00C6| 0|
00DF|075B|CFSmallPowe|031C                |00C6| 0|
00E0|075C|CFSmallPowe|031D                |00C6| 0|
00E1|00DC|CFMainCryst|0310 0311           |014B| 0|
00E2|00E4|CFCloudBaby|000A                |014C| 0|
00E3|0788|CFAmbientCl|000F                |014C| 0|
00E4|079D|CFAnimCloud|000E                |00C6| 0|
00E5|00B5|CFAnimBaby |000A                |00C6| 0|
00E6|00E6|CFTreasureD|032B                |0110| 0|
00E7|00E8|CFPuzzleSwi|02F5                |FFFF| 0|
00E8|00E9|LaserBeam  |0000                |014D| 0|
00E9|0077|CFBlastedRo|0328                |0159| 0|
00EA|0578|CFBlastedWa|0342 0343 0344      |0159| 0|
00EB|0577|CFExplodeWa|0342 0343 0344      |015A| 0|
00EC|0579|CFWallPieac|0342 0343 0344      |0166| 0|
00ED|007C|CFExplodeFl|032C 032D 032E 032F…|015A| 0|
00EE|058E|CF_RockPiec|032C                |00C6| 0|
00EF|036C|CFExplodePi|032C 032D 032E 032F…|0166| 0|
00F0|02A6|CFBlastedTu|0466                |0159| 0|
00F1|07AB|LINKIseqobj|0466                |0112| 0|
00F2|00BD|CFseqobject|0466                |0112| 0|
00F3|0822|CFRaceSeqob|0466                |0112| 0|
00F4|07AD|CAMERAseqob|0466                |0112| 0|
00F5|03C5|CAMERAnewse|0466                |0113| 0|
00F6|0619|AnimCFTreas|0335                |00C6| 2|
00F7|02A2|CFTreasRobo|0335                |0161| 2|
00F8|011E|CFPowerRoom|031E                |00ED| 0|
00F9|0363|CFAnimPower|031E                |00C6| 0|
00FA|059F|CFExplosive|03E5                |00ED| 0|
00FB|05A0|CFExplosive|0305                |0110| 0|
00FC|0123|CFPowerRoom|031E                |00C6| 0|
00FD|060E|AnimRobotPa|001E                |00C6| 0|
00FE|0083|CFForceFiel|0467                |015B| 0|
00FF|0088|CFForceFiel|0467                |015C| 0|
0100|009B|CFMainDoorA|0322                |0110| 0|
0101|009C|CFMainDoorB|0323                |00C6| 0|
0102|079A|CFBrokenPil|0337                |0110| 0|
0103|079B|CFBrokenPil|0338                |00C6| 0|
0104|07A0|CFBrokenPil|0339                |00C6| 0|
0105|0637|CFWindLiftL|016D                |0277| 0|
0106|036A|CF_WallTorc|024B                |02A9| 0|
0107|03E4|CF_Lamp    |00AF                |01F4| 0|
0108|038B|CRCloudRace|0467                |025D| 0|
0109|057F|CRFuelTank |0000                |025F| 0|
010A|0389|CRSnowClaw |0017                |025C| 0|
010B|038A|CRSnowClaw2|0017                |025C| 0|
010C|04D3|CRSnowClaw3|0017                |025C| 0|
010D|038C|CRSnowBike |02FC                |0255| 0|
010E|05FF|CRDropBomb |0308 0309           |0260| 0|
010F|0600|CRrockfall |0307                |016A| 0|
0110|038D|CRSnowClawB|02FC                |0255| 0|
0111|038E|CRSnowClawB|02FC                |0255| 0|
0112|04D4|CRSnowClawB|02FC                |0255| 0|
0113|0392|AnimSpellst|02F2                |00C6| 0|
0114|0856|AnimSpellst|02F3                |00C6| 0|
0115|0390|CRSpellston|02F3                |025E| 0|
0116|05F7|CF_ChestSpe|02F3                |00ED| 0|
0117|0500|WCKingEarth|0435                |028A| 0|
0118|07DC|WCEarthWalk|000C                |028A| 0|
0119|04FF|AnimKingEar|0435                |00C6| 0|
011A|04FC|WCTrex     |003E                |FFFF| 0|
011B|04FE|WCBouncyCra|03B4                |028C| 0|
011C|04FD|WCTeethBowl|03B4                |0111| 0|
011D|0505|WCSeqObject|0466                |0112| 0|
011E|079E|WCTempleBlo|0407 0408           |0112| 0|
011F|079F|WCTempleDoo|0409                |0110| 0|
0120|07A4|WCTempleDoo|040A                |0110| 0|
0121|0506|WCTempleDoo|040B                |0110| 0|
0122|0509|WCLevelCont|0467                |028D| 0|
0123|050A|WCSunTemple|040C                |0110| 0|
0124|050B|WCMoonTempl|040D                |0110| 0|
0125|051F|WCSunDoor  |040E                |012E| 0|
0126|0520|WCMoonDoor |040F                |012E| 0|
0127|050C|WCSlabDoor |0410                |0110| 0|
0128|050E|WCPressureS|0414 0415           |028F| 0|
0129|0036|WCTemplePre|0433                |00FB| 0|
012A|050F|WCBeacon   |0412 0413           |028E| 0|
012B|0510|WCTrexStatu|0416 0417           |0292| 0|
012C|052A|WCAnimSilve|041F                |00C6| 0|
012D|052B|WCAnimGoldT|041E                |00C6| 0|
012E|052C|WCAnimSunSt|0423                |00C6| 0|
012F|052D|WCAnimMoonS|0424                |00C6| 0|
0130|0034|WCSunStone |0423                |00ED| 0|
0131|0035|WCMoonStone|0424                |00ED| 0|
0132|0526|WCInvUseObj|0467                |0293| 0|
0133|0522|WCGoldTrexT|041E                |00ED| 0|
0134|0846|WCSilverTre|041F                |00ED| 0|
0135|0511|WCBossDoor |0411                |0110| 0|
0136|0527|WCGeneralDo|0422                |0110| 0|
0137|087A|WCAnimGener|0422                |00C6| 0|
0138|0528|WCMoonTempl|0421                |0294| 0|
0139|0529|WCSunTemple|0420                |0294| 0|
013A|0515|WCPushBlock|0418 0419           |0290| 0|
013B|07DF|WCPushBlock|041A 041B           |00EF| 0|
013C|051D|WCTile     |041D 041C           |0291| 0|
013D|0043|WCApertures|0425                |0128| 0|
013E|07A9|WCAperturem|0426                |0128| 0|
013F|003D|WCApertureS|041C 041D           |0295| 0|
0140|009F|WCSunTemple|0427                |0293| 0|
0141|00A1|WCSunTemple|0428 0429           |0293| 0|
0142|00A2|WCTempleDia|042A 042B 042C      |0296| 0|
0143|00A4|WCTempleBri|042D 042E           |0297| 0|
0144|00A5|WCSunInside|0430                |0110| 0|
0145|0052|WCMoonInsid|0431                |0110| 0|
0146|0051|WCFloorTile|0432                |0298| 0|
0147|077C|WCTempleTop|0434                |0110| 0|
0148|07FB|WCSunRing  |0496                |02A0| 0|
0149|07FC|WCMoonRing |0498                |02A0| 0|
014A|03D0|DIMafterbos|03AB                |00C6| 0|
014B|0391|DIMMagicLig|0302                |016B| 0|
014C|018D|DIMLavaBall|03B7                |01BE| 0|
014D|01FA|DIMLavaDebr|03B7                |01BE| 0|
014E|018E|DIMLavaBall|045F                |01BF| 0|
014F|0228|DIMLever   |0325                |0111| 0|
0150|0213|DIMBridgeCo|03C1                |00C6| 0|
0151|0246|DIMBridgeCo|03C1                |00ED| 0|
0152|021F|DIMBridgeCo|03BC                |0128| 0|
0153|0224|DIMBridgeCo|03BD                |0128| 0|
0154|0225|DIMBridgeCo|03BE                |0128| 0|
0155|0226|DIMBridgeCo|03BF                |0128| 0|
0156|0227|DIMBridgeCo|03C0                |0128| 0|
0157|0220|DIMBridgeCo|03C2 03C3           |01C8| 0|
0158|0223|DIMBridge  |03C4 03C5           |0112| 0|
0159|0196|DIMSnowBall|0045                |01C1| 0|
015A|0197|DIMSnowBall|045F                |01C2| 0|
015B|018F|DIMSnowHorn|03AA                |0256| 2|
015C|0190|DIMSnowHorn|03AC                |0111| 0|
015D|0253|DIMExplosio|0012 0013 0015 0014 |01CA| 0|
015E|01A7|DIMShackleK|03DB                |00ED| 0|
015F|06F8|DIMplacehol|045F                |FFFF| 0|
0160|0191|DIMLogFire |02DA                |01C0| 0|
0161|01CF|DIMLogFireR|02DB                |01C0| 0|
0162|0192|DIMSeqObjec|0466                |0112| 0|
0163|01A9|DIMGate    |03AD 03AE 03AF      |01C3| 0|
0164|030F|DIM_Portcul|00E0 00DF           |0110| 0|
0165|0334|DIMHutDoor |03B1                |0128| 0|
0166|081E|DIMDoorBrid|03D0                |0128| 0|
0167|024B|DIMWoodDoor|03E6                |0110| 0|
0168|0338|DIMWoodDoor|03B0                |01CB| 0|
0169|01D4|DIMBarrier |03B2                |01C5| 0|
016A|01AA|DIMDismount|045F                |01C9| 0|
016B|01AB|DIMAlpineRo|00C2                |00ED| 0|
016C|0319|DIMAlpineRo|00C2                |00ED| 0|
016D|0250|DIMAlpineRo|00C2                |00C6| 0|
016E|01C8|DIMFlag    |03B3                |01F6| 0|
016F|01C9|DIMIceWall |045F                |01C4| 0|
0170|01CB|DIMPushBloc|00BB                |00EF| 0|
0171|0763|DIMicefloor|03CB                |00C6| 0|
0172|0764|DIMicefloor|03CC                |00C6| 0|
0173|0765|DIMicefloor|03CD                |00C6| 0|
0174|0766|DIMicefloor|03CE                |00C6| 0|
0175|0767|DIMicefloor|03CF                |00C6| 0|
0176|01D5|DIMCannon  |03B5                |01C6| 0|
0177|01D6|DIMCannonBa|03B6                |01C6| 0|
0178|01EE|DIMLavaSmas|03B9 03BA 03BB      |01C7| 0|
0179|022B|DIMUseObjec|045F                |0111| 0|
017A|0860|DIMUseObjec|045F                |0111| 0|
017B|0257|DIMMagicBri|03C8                |01CC| 0|
017C|0718|DIMTruthHor|03CA                |01D1| 0|
017D|0156|DIMTruthHor|03C9                |00ED| 0|
017E|031A|DIMTruthHor|03C9                |00C6| 0|
017F|0312|DIM_LevelCo|0467                |01CD| 0|
0180|0711|DIM_tricky |0467                |01D0| 0|
0181|0832|DIM2_WallEx|03DE 03DF 03E0 03E1…|015A| 0|
0182|0833|DIM2_WallEx|03DE 03DF 03E0 03E1…|0166| 0|
0183|072A|DIM2_barrel|0160                |017D| 0|
0184|02AC|DIM2Torch  |03B8                |012E| 0|
0185|017F|DIM2SeqObje|0466                |0112| 0|
0186|0118|DIM2UseObje|045F                |0111| 0|
0187|0180|DIM2Conveyo|045F                |01D5| 0|
0188|0182|DIM2Mammoth|03D3                |0112| 0|
0189|0183|DIM2Mammoth|03AA                |0128| 0|
018A|0184|DIM2CellKey|03DB                |00ED| 0|
018B|0109|DIM2IceFloe|03E9                |01DC| 0|
018C|010D|DIM2IceFloe|03EC                |01DC| 0|
018D|0111|DIM2IceFloe|03ED                |01DC| 0|
018E|07C7|DIM2IcePlat|0405                |0110| 0|
018F|07C9|DIM2IcePlat|0406                |0110| 0|
0190|0110|DIM2TrapDoo|03F8                |0110| 0|
0191|00E3|DIM2TrapDoo|03F8                |0128| 0|
0192|07C0|DIM2TrapDoo|03F7                |0110| 0|
0193|07C1|DIM2TrapDoo|03F7                |0128| 0|
0194|07C4|DIM2CannonT|03D1 03D2           |01C5| 0|
0195|0185|DIM2SnowBal|03E4                |01D7| 0|
0196|0186|DIM2PathGen|045F                |01D8| 0|
0197|018A|DIM2PrisonM|03AA                |01D9| 0|
0198|0167|DIM2CellDoo|03D4 03D5           |0110| 0|
0199|015E|DIM2CellDoo|03D6 03D7           |0128| 0|
019A|014C|DIM2CellDoo|03D4 03D5           |0110| 0|
019B|014E|DIM2CellDoo|03D6 03D7           |0128| 0|
019C|074C|DIM2BossDoo|03D8 03D9 03DA      |01C3| 0|
019D|0137|DIM2SilverK|03DB                |00ED| 0|
019E|0135|DIM2GoldKey|0098                |00ED| 0|
019F|0136|DIM2CellKey|045F                |0111| 0|
01A0|013C|DIM2CellLoc|03DC 03DD           |0112| 0|
01A1|012B|DIM2PuzzleD|03E6                |0110| 0|
01A2|0132|DIM2Explode|03F9 03FA 03FB 03FC…|013E| 0|
01A3|07B1|DIM2RoofRub|03F9                |00C7| 0|
01A4|07B2|DIM2RoofRub|03FA                |00C7| 0|
01A5|07B3|DIM2RoofRub|03FB                |00C7| 0|
01A6|07B4|DIM2RoofRub|03FC                |00C7| 0|
01A7|07B5|DIM2RoofRub|03FD                |00C7| 0|
01A8|07B6|DIM2RoofRub|03FE                |00C7| 0|
01A9|07B7|DIM2RoofRub|03FF                |00C7| 0|
01AA|07B8|DIM2RoofRub|0400                |00C7| 0|
01AB|07B9|DIM2RoofRub|0401                |00C7| 0|
01AC|07BA|DIM2RoofRub|0402                |00C7| 0|
01AD|07BB|DIM2RoofRub|0403                |00C7| 0|
01AE|07BC|DIM2RoofRub|0404                |00C7| 0|
01AF|0108|DIM2IceBloc|00BB                |00EF| 0|
01B0|00FA|DIM2Icicle |03E7                |01DD| 0|
01B1|00F3|DIM2IceGrat|03E8                |0110| 0|
01B2|00F2|DIM2StonePi|03EE                |0112| 0|
01B3|00D6|DIM2LavaCon|0467                |01DE| 0|
01B4|073B|DIMAnimShar|0016                |0184| 0|
01B5|029B|MAGICMaker |045F                |01E4| 0|
01B6|086D|Blacksquare|0065                |00C6| 0|
01B7|003A|SpaceShip  |0072                |00C6| 0|
01B8|00EF|IMIceMounta|0467                |0169| 0|
01B9|00EE|IMSeqObject|0466                |0112| 0|
01BA|02F2|IMMultiSeq |0466                |0114| 0|
01BB|0067|IMIcicle   |02FB                |016A| 0|
01BC|02C1|IMIcePillar|02FB                |016D| 0|
01BD|0072|IMSnowBike |02FC                |0255| 0|
01BE|016C|IMSnowClawB|02FC                |0255| 0|
01BF|016F|IMSnowClawB|02FC                |0255| 0|
01C0|016D|IMSnowClaw |0016                |025C| 0|
01C1|0170|IMSnowClaw2|0016                |025C| 0|
01C2|0166|IMPrisonGat|02FD 02FE           |0110| 0|
01C3|016B|IMMagicLigh|0301                |016B| 0|
01C4|0172|IMMagicLigh|0303                |016B| 0|
01C5|0168|IMAnimSpace|0072                |016E| 0|
01C6|02FB|IMSpaceThru|0073 0074           |016F| 0|
01C7|0301|IMSpaceRing|0076                |0170| 0|
01C8|0304|IMSpaceTrac|0075                |00C6| 0|
01C9|0302|IMSpaceRing|0076                |0171| 0|
01CA|00F1|IMFence    |02FF 0300           |0110| 0|
01CB|0812|LINK_levcon|0467                |0173| 0|
01CC|0845|LINKF_InfoT|0010                |0121| 0|
01CD|0839|LinkG_InfoT|0010                |0121| 0|
01CE|0817|LINKE_Explo|03F0 03F1 03F2 03F3…|015A| 0|
01CF|0818|LINKE_Explo|03F0 03F1 03F2 03F3…|0166| 0|
01D0|0815|LINKE_stone|03EF                |0112| 0|
01D1|0193|LINK_BlueMu|04DA                |01A7| 0|
01D2|019F|LINK_SnowPr|04DB                |00FB| 2|
01D3|0274|LINK_UnderW|0240                |00FB| 2|
01D4|01C2|LINK_Portcu|04DC 04DD           |0110| 0|
01D5|0209|LINKStaffLe|04DE                |011C| 0|
01D6|020A|LINKSnowTre|04DF                |011A| 0|
01D7|020B|LINKPoleFla|04E0                |0206| 0|
01D8|0211|LINKSnowLog|04E1                |011A| 0|
01D9|0212|LINKSnowTre|04E2                |011A| 0|
01DA|0214|LINKSnowGra|04E3                |02AD| 0|
01DB|01FC|LINKJseqobj|0466                |0113| 0|
01DC|02FA|VFP_Platfor|0200                |021F| 0|
01DD|018C|LINKB_levco|0467                |0172| 0|falling snow
01DE|0199|LINKB_seqob|0466                |0113| 0|
01DF|0098|linkB_Stone|04E5                |0112| 0|
01E0|019A|LINKC_seqob|0466                |0113| 0|
01E1|07DD|LinkF_liftg|04D8                |012A| 0|
01E2|07DE|LinkF_cog  |04D9                |012A| 0|
01E3|0154|CCTestInfot|0010                |0122| 0|
01E4|0105|CClevcontro|0467                |018B| 0|changes sky      
01E5|0790|CC_HighTop |0094                |0272| 0|
01E6|0102|CCeyeVines |00D9                |00E7| 0|
01E7|0100|CCwaterShut|01EB                |0110| 0|
01E8|00FF|CCExploding|01EA 01E4 01E5 01E6…|015A| 0|
01E9|00FE|CCExploding|01E4 01E5 01E6 01E7…|0166| 0|
01EA|0103|CCOceanDoor|01E1                |00C6| 0|
01EB|00FD|CCOceanDoor|01E1                |0110| 0|
01EC|00FC|CCfireCryst|01DC                |00C7| 0|
01ED|00F0|CCpedstal  |01E2 01E3           |018A| 0|
01EE|00ED|CCskullDoor|01E0                |0110| 0|
01EF|00DE|CCclawOnlyD|01DF                |0110| 0|
01F0|00B6|CCprisonDoo|01DE                |0110| 0|
01F1|007B|CCriverflow|045F                |0174| 0|
01F2|00B1|CCSharpclaw|01DD                |0189| 0|
01F3|00A8|CCfireCryst|01DC                |00ED| 0|
01F4|00A6|CClightfoot|01D8                |0188| 0|
01F5|0099|CCBridge   |01EC 01ED           |0113| 0|
01F6|0092|CCdarkness |01D9                |012E| 0|
01F7|0087|CCseqobj   |0466                |0113| 0|
01F8|0086|CCqueen    |01D7                |0187| 0|
01F9|02F5|CCclawdoor |01DA                |0110| 0|
01FA|05AC|CCgasvent  |0467                |0185| 0|
01FB|05AD|CCgasventCo|0466                |0186| 0|
01FC|05AE|CCboulder  |01DB                |00EF| 0|
01FD|0757|CCAnimCanno|03B6                |00C6| 0|
01FE|076D|CCgoldbar  |01EE                |00ED| 0|
01FF|07F4|CCFoundGold|01EE                |0269| 0|
0200|0215|CCAnimgoldb|01EE                |00C6| 0|
0201|0545|CC_Pressure|020E                |00FB| 2|
0202|05D4|WORLDplanet|0198                |01D2| 0|
0203|05D5|WORLDcloudr|0199                |01D3| 0|
0204|05D6|WORLDdragro|019A                |01D3| 0|
0205|05D7|WORLDwalled|019B                |01D3| 0|
0206|05D8|WORLDdarkic|019C                |01D3| 0|
0207|05DC|WORLDcloudl|019D                |01D3| 0|
0208|05DD|WORLDpath1 |019E                |01D3| 0|
0209|05ED|WORLDpath2 |019F                |01D3| 0|
020A|05EE|WORLDpath3 |01A0                |01D3| 0|
020B|05EF|WORLDpath4 |01A1                |01D3| 0|
020C|05F0|WORLDpath5 |01A2                |01D3| 0|
020D|05F1|WORLDpath6 |01A3                |01D3| 0|
020E|05F2|WORLDpath7 |01A4                |01D3| 0|
020F|05F3|WORLDpath8 |01A5                |01D3| 0|
0210|05DE|WORLDarwing|01A6                |01D3| 0|
0211|05DF|WORLDgreatf|01A7                |01D3| 0|
0212|05E2|WORLDsun   |01A8 01A9 01AA      |01D3| 0|
0213|05DA|WORLDsunray|01AB                |01D3| 0|
0214|05E3|WORLDpepper|01BD 01BB 01BC 01BD |01D3| 0|
0215|05DB|WORLDsunfla|01AC                |01D3| 0|
0216|05F4|WORLDAstero|01B2 01B3 01B4 01B5…|01D4| 0|
0217|080F|WORLDComet |01B2 01B3 01B4 01B5…|01D3| 0|
0218|061E|WORLDastGen|0467                |01D3| 0|
0219|0621|WORLDhalo  |01AD                |01D3| 0|
021A|0811|WORLDshield|01AF                |012E| 0|
021B|0626|WORLDhalobr|01AE                |01D3| 0|
021C|0740|WORLDarrow |01B0 01B1           |01D3| 0|
021D|0602|WORLDcomm  |01CF                |00C6| 0|
021E|06E9|communicato|01CD                |00C6| 0|communicator on pause screen
021F|0755|commCube   |01CE                |00C6| 0|pause menu background
0220|0756|commCubeFro|01CE                |00C6| 0|
0221|06A8|commRobHead|01CA                |00C6| 0|pause menu heads/icons
0222|06A9|commPepperH|01C9                |00C6| 0|
0223|06AA|commPeppyHe|01CB                |00C6| 0|
0224|06AB|commSlippyH|01CC                |00C6| 0|
0225|06AC|commMemoryC|01C7                |00C6| 0|
0226|0752|commQuitObj|01C8                |00C6| 0|
0227|074F|GFRONT_Asse|045F                |012E| 0|
0228|0847|LINKH_Asset|045F                |012E| 0|
0229|0848|LINKC_Asset|045F                |012E| 0|
022A|084D|LINKE_Asset|045F                |012E| 0|
022B|084F|LINKJ_Asset|045F                |012E| 0|
022C|084E|LINKF_Asset|045F                |012E| 0|
022D|07FD|ANDSeqObjec|0466                |0112| 0|
022E|0826|robotscorpi|04C5                |FFFF| 0|
022F|083A|firebaddie |04C6                |FFFF| 0|
0230|076A|Andross    |04C7                |02BC| 0|
0231|076B|Androssleft|04C8                |02BD| 0|
0232|076C|Androssrigh|04C9                |02BD| 0|
0233|0772|AndrossBrai|04CA                |02BE| 0|
0234|0855|AndrossLigh|04CA                |02BF| 0|
0235|080D|ANDAsteroid|04A2                |029B| 0|
0236|0859|ANDSuckAste|04A2                |029B| 0|
0237|07E4|AndrossRing|04CB                |029B| 0|
0238|0819|ANDSilverRi|0498 0499           |02A0| 0|
0239|0888|AndrossSpir|0294                |012E| 0|
023A|07E5|AnimARWArwi|0480                |00C6| 0|
023B|07E6|AnimWhiteSp|04CE                |00C6| 0|
023C|07EA|HazeSphere2|04CC                |00C6| 0|
023D|07E7|AnimWhitePl|04CD                |00C6| 0|
023E|07E8|AnimConcuss|0012                |00C6| 0|
023F|07F6|WORLDanimpl|0198                |00C6| 0|
0240|07F7|WORLDanimcl|0199                |00C6| 0|
0241|07F8|WORLDanimdr|019A                |00C6| 0|
0242|07F9|WORLDanimwa|019B                |00C6| 0|
0243|07FA|WORLDanimda|019C                |00C6| 0|
0244|07FE|WORLDanimcl|019D                |00C6| 0|
0245|076F|AnimFalco  |01C4                |00C6| 0|
0246|071D|Animpeppy  |01C1                |00C6| 0|
0247|080B|GF_PepperHe|01C9                |00C6| 0|
0248|080C|GF_planet  |01C5                |00C6| 0|
0249|071E|GF_LevelCon|01C2                |02BB| 0|slow fade in, starry sky
024A|0722|GF_sequence|0466                |0112| 0|
024B|0720|Animrob    |01C3                |00C6| 0|
024C|0721|AnimPilotse|01D6                |00C6| 0|
024D|0746|GF_Pilotsea|01D6                |012E| 0|
024E|073C|AnimPlanet |01C5                |00C6| 0|
024F|073D|AnimGreatfo|01A7                |00C7| 0|
0250|0745|Animspanner|01C6                |00C6| 0|
0251|075F|GF_JukeBox |01BE                |012E| 0|
0252|0770|GF_DoorLeft|01BF                |0110| 0|
0253|0771|GF_DoorRigh|01C0                |00C6| 0|
0254|0858|AnimSpaceCr|01D0                |00C6| 0|
0255|0525|MMP_levelco|0467                |017E| 0|
0256|083C|MMPass_Info|0010                |0121| 0|
0257|0854|DIM_InfoTex|0010                |0121| 0|
0258|0825|MMP_MagicCa|0158                |0110| 0|
0259|07AE|MMP_WarpPoi|02D1                |00F0| 0|
025A|06B7|MMP_CraterF|045F                |01E7| 0|
025B|06B4|MMP_Organic|0166                |012A| 0|
025C|02C5|MMP_barrel |0160                |017D| 0|
025D|02CC|MMP_seqobje|0466                |0112| 0|
025E|030B|MMP_telesco|015F                |FFFF| 0|
025F|02D3|MMP_defenDo|0168                |012E| 0|
0260|02D4|MMP_defenDo|0169                |012E| 0|
0261|02D5|MMP_padlock|0163                |0111| 0|
0262|053A|MMP_asteroi|0159 015A           |0180| 0|
0263|0517|MMP_trenchF|045F                |0181| 0|
0264|051C|MMP_asteroi|015E                |00C6| 0|
0265|0518|MMP_gyserve|045F                |0183| 0|
0266|0519|MMP_moonroc|015C                |0182| 0|
0267|0521|MMP_Krazoa |0282                |00C6| 0|
0268|053C|MMP_Bridge |042D 042E 042F      |010F| 0|
0269|0728|MMPAnimShar|001A                |0184| 0|
026A|026D|NWCellLock |03DD                |012E| 0|
026B|034C|NW_GeneralS|0052                |01F5| 0|
026C|022E|NW_Portcull|013E 013F           |0110| 0|
026D|0101|NW_SmallSca|00D1                |00ED| 0|
026E|007F|NW_IcePriso|00C5 00C6 00C7 00C8…|015A| 0|
026F|0081|NW_IcePriso|00C6 00C7 00C8 00C9…|0166| 0|
0270|007A|NWSteppingS|00C4                |0113| 0|
0271|0079|NWCallOFEld|00C3                |012F| 0|
0272|006B|NW_levcontr|0466                |01A5| 0|falling snow
0273|031B|NW_seqobjec|0466                |0113| 0|
0274|0057|NW_geyser  |00B9                |01A0| 0|
0275|0082|NW_AnimGeys|00BA                |00C6| 0|
0276|0056|NW_boulder |00BB                |00EF| 0|
0277|0010|NW_AnimBoul|00BB                |00C6| 0|
0278|03E6|NW_trickyba|00B5                |00ED| 0|
0279|0116|NW_alpinero|00C2                |00ED| 0|
027A|018B|NW_alpinero|00C2                |00C6| 0|
027B|005D|NW_treebrid|00BE 00BF           |019F| 0|
027C|01DB|NW_treebrid|00C0 00C1           |019F| 0|
027D|0117|NW_mammothh|00B6                |01A1| 2|
027E|0065|NW_mammothb|00B7                |01A1| 2|
027F|0849|AnimGoldRoo|0443                |00C6| 0|
0280|0147|NW_mammothw|00B6                |01A1| 0|
0281|0195|NW_mammothg|00B8                |01A1| 0|
0282|0148|NW_guardian|00B6                |00C6| 0|
0283|07C2|NW_animmamm|00B6                |00C6| 0|
0284|031F|NW_tricky  |0467                |01A2| 0|
0285|0562|NW_animice1|03E9                |01A3| 0|
0286|0563|NW_animice2|03EC                |01A3| 0|
0287|0564|NW_animice3|03ED                |01A3| 0|
0288|0565|NW_ice1    |03E9                |01A4| 0|
0289|0566|NW_ice2    |03EC                |01A4| 0|
028A|0567|NW_ice3    |03ED                |01A4| 0|
028B|0638|nw_testobj |02C6                |011A| 0|
028C|081B|NW_InfoText|0010                |0121| 0|
028D|081D|NW_InfoText|0010                |0121| 0|
028E|0868|WaterFlowWe|0101                |02AE| 0|
028F|012F|SH_YellowWh|00F1                |02AD| 0|
0290|0143|SH_BlueWhit|00F2                |02AD| 0|
0291|0865|SH_InfoPoin|0010                |0121| 0|sign "this way to cape claw" (invisible)
0292|014F|SH_RedYello|00F3                |02AD| 0|
0293|015C|SH_BlueFlow|00F4                |02AD| 0|
0294|010F|SH_MagicCav|00F0                |0110| 0|large round door
0295|010E|SH_QueensDo|00EF                |0110| 0|
0296|010C|SH_Portcull|00E0 00DF           |0110| 0|rusty iron gate
0297|010B|SH_FernTree|00EE                |02AF| 0|
0298|0107|SH_AnimMap |00ED                |00C6| 0|map from shop (disappears after 1 frame)
0299|0084|SH_FireWeed|00EC                |0121| 0|
029A|007D|SH_BombWall|00E1 00E2 00E3 00E4…|015A| 0|
029B|007E|SH_BombWall|00E2 00E3 00E4 00E5…|0166| 0|
029C|04A6|SH_BombWall|00F8 00F9 00FA 00FB…|015A| 0|
029D|04B1|SH_BombWall|00F9 00FA 00FB 00FC…|0166| 0|
029E|0256|SH_MediumSc|00DD                |00ED| 0|
029F|0061|SH_LargeSca|00DE                |00ED| 0|
02A0|0045|SH_MMPkey  |0164                |00ED| 0|
02A1|026E|SH_NWkey   |00D2                |00ED| 0|
02A2|005E|SH_EmptyTum|0039                |01B4| 0|
02A3|0055|SH_BeaconTw|004B                |012E| 0|
02A4|003C|SH_Beacon  |0144                |01B3| 0|
02A5|0002|SH_newseqob|0466                |0113| 0|
02A6|016A|SH_BottomSe|0466                |0113| 0|
02A7|016E|SH_krystalH|00F5                |00C6| 0|Krystal head when you pick up staff
02A8|048E|SH_LevelCon|0466                |01AE| 0|displays "ThornTail Hollow" on screen
02A9|0646|SH_staff   |007E                |01B1| 0|
02AA|0659|SH_staffHaz|004D                |01B2| 0|
02AB|02EE|SH_tricky  |0467                |01A6| 0|
02AC|015B|SH_seqobjec|0466                |0112| 0|
02AD|0158|SH_queenear|00D3                |01AC| 0|
02AE|0159|SH_thorntai|00D4                |01AD| 1|
02AF|01FF|SH_thorntai|00D4                |00C6| 0|
02B0|0658|SH_whitemus|00D7                |01A7| 0|
02B1|0031|SH_killermu|00D5                |01A8| 0|
02B2|0581|SH_whitemus|00D7                |00C6| 0|
02B3|04AA|SH_swaplift|00DB                |01AF| 0|warpstone platform; stand on and press A to warp to him
02B4|01CC|SH_swapston|00DC                |01B0| 0|warpstone
02B5|026C|SH_Pressure|0240                |00FB| 2|
02B6|02F8|SH_boulder |00FF                |00EF| 0|
02B7|02F9|SH_AnimBoul|00FF                |00C6| 0|
02B8|0810|AnimSwapGif|0444                |00C6| 0|
02B9|029D|SHAnimBaby |0100                |00C6| 0|
02BA|02A7|SHCloudBaby|0100                |014C| 0|a CloudRunner, the PDA even recognizes it
02BB|0599|KP_sequence|0466                |0112| 0|
02BC|0583|KP_red_orb |045F 045F 045F      |FFFF| 0|
02BD|0584|KP_red_gree|026D 026E 026F      |FFFF| 0|
02BE|0585|KP_red_blue|0270 0271 0272      |FFFF| 0|
02BF|0586|KP_red_yell|0273 0274 0275      |FFFF| 0|
02C0|0587|KP_red_purp|0276 0277           |FFFF| 0|
02C1|0597|KP_AnimKraz|0282                |00C6| 0|
02C2|0598|KP_RedKrazo|0283                |00C6| 0|
02C3|059A|KP_Transpor|045F                |012C| 0|
02C4|058F|KP_console_|0278                |012E| 0|
02C5|0590|KP_console_|0279                |012E| 0|
02C6|0591|KP_console_|027B                |012E| 0|
02C7|0592|KP_console_|027A                |012E| 0|
02C8|0593|KP_textbloc|027C                |0239| 0|spams console: "<textblock.c Init>No Longer supported"
02C9|0594|KP_textbloc|027D                |0239| 0|
02CA|0595|KP_textbloc|027E                |0239| 0|
02CB|0596|KP_textbloc|027F                |0239| 0|
02CC|059C|KP_SectionD|0280                |0110| 0|
02CD|059E|KP_FinDoor |0281                |0110| 0|
02CE|0774|AnimKrystal|04E8                |00C6| 0|used when Fox finds her in Krazoa Palace
02CF|0823|ScalesBelt |0051                |00C6| 0|
02D0|0282|SC_levelcon|0467                |01B6| 0|
02D1|0278|SC_sequence|0466                |0112| 0|
02D2|027E|SC_warppoin|02D1                |00F0| 0|
02D3|0292|SC_chieflig|0132                |01B5| 0|
02D4|027B|SC_lightfoo|0133                |01B5| 0|
02D5|027C|SC_babyligh|0134                |01B5| 0|
02D6|0883|SC_blTarget|045F                |01B5| 0|
02D7|027D|SC_animligh|0133                |00C6| 0|
02D8|028B|SC_animchie|0132                |00C6| 0|
02D9|027A|SC_animbaby|0134                |00C6| 0|
02DA|0713|SC_muscleli|0135                |01B5| 0|
02DB|03FF|SC_animmusc|0135                |00C6| 0|
02DC|07C3|SC_Pressure|0139                |00FB| 0|
02DD|044D|SC_Shrine_d|013E 013F           |0110| 0|
02DE|0288|SC_mounddoo|013C                |0110| 0|
02DF|0289|SC_settelme|013E 013F           |0110| 0|
02E0|0821|BossTRexPor|0140 0141           |0110| 0|
02E1|05C3|SC_capeclaw|0142                |0110| 0|
02E2|05C4|SC_paypoint|0157                |01BD| 0|
02E3|0707|SC_stepping|0147                |0110| 0|
02E4|07D7|SC_hutdoor |013D                |0110| 0|
02E5|07CA|SC_block_tr|0136                |00ED| 0|
02E6|07CB|SC_block_sq|0137                |00ED| 0|
02E7|07CC|SC_block_ci|0138                |00ED| 0|
02E8|07CD|SC_blockpla|0136 0137 0138      |0111| 0|
02E9|038F|SC_totempol|0148                |01B8| 0|
02EA|03C1|SC_totempuz|014F 0150 0151 0152…|01BA| 0|
02EB|033B|SC_totembon|0146                |01BB| 0|
02EC|03CA|SC_MusicTre|014B                |01B7| 0|
02ED|043D|MMP_Key    |0164                |00C6| 0|
02EE|07D0|SC_DummyTri|0136                |011A| 0|
02EF|07D1|SC_DummySqu|0137                |011A| 0|
02F0|07D2|SC_DummyCir|0138                |011A| 0|
02F1|039C|SC_totemstr|013A                |01BC| 0|
02F2|06FA|SC_throne  |013B                |011A| 0|
02F3|0393|SC_BirchTre|014A                |01B7| 0|
02F4|072C|SC_Cloudrun|000E                |01B9| 0|
02F5|008E|SB_Galleon |0097 009B           |01E8| 0|
02F6|0022|SB_Key     |0098                |00ED| 0|
02F7|0803|SB_Wheel   |0099                |01F6| 0|
02F8|073F|SB_Spellsto|02F2                |00ED| 0|
02F9|008C|SB_Cloudrun|000E                |0259| 0|
02FA|0171|SB_FireBall|00AC                |01F5| 0|
02FB|009A|SB_Propelle|009D                |01E9| 0|
02FC|069C|SB_Propelle|009E 009F 00A0 00A1 |01E9| 0|
02FD|00F7|SB_ShipHead|00A4                |01EA| 0|
02FE|00F8|SB_ShipMast|00A2                |01EB| 0|
02FF|00F9|SB_ShipGun |00A6                |01EC| 0|
0300|05A1|SB_ShipGunB|00A7                |01F7| 0|
0301|0113|SB_CannonBa|00AD                |01EE| 0|
0302|0114|SB_FireBall|00AD                |01ED| 0|
0303|0138|SB_MiniFire|00AC                |01F3| 0|
0304|0119|SB_CloudBal|00A8                |01EF| 0|
0305|069D|SB_Sail    |00A3                |01F6| 0|
0306|0120|SB_KyteCage|00AE                |01F0| 0|
0307|0122|SB_SeqDoor |00B3 00B4           |01F1| 0|
0308|0129|SB_SeqDoor2|00B3 00B4           |01F1| 0|
0309|0173|SB_DeckDoor|00B1                |01F1| 0|
030A|0121|SB_CageKyte|000A                |01F2| 0|
030B|0125|SB_Lamp    |00AF                |01F4| 0|
030C|0187|SB_ShipFlag|009C                |01F6| 0|
030D|0157|LevelName  |0468                |00F8| 0|
030E|06BB|CNTcounter |0468                |02B4| 0|
030F|06BC|CNTstopwatc|0468                |02B5| 0|
0310|06CF|CNThitObjec|0468                |02B6| 0|
0311|0800|CNTColideOb|0468                |02B6| 0|
0312|085B|CameraColli|0468                |FFFF| 0|invisible solid object
0313|0313|VFP_InfoTex|0010                |0121| 0|sign
0314|0729|VFP_Warding|0213                |012E| 0|
0315|0708|VFP_newball|01F2 01F3 01F4      |012A| 0|
0316|06BE|VFP_liftgra|0212                |012A| 0|
0317|055A|VFP_lavasta|045F                |0227| 0|
0318|0559|VFP_lavapoo|0210                |0226| 0|
0319|0551|VFP_flamepo|045F                |0225| 0|
031A|054E|VFPSpPl    |045F                |0228| 0|
031B|054A|VFP_Block2 |01F1                |00EF| 0|
031C|0549|VFP_PowerBo|0469                |012A| 0|
031D|0548|VFP_Ladders|01FD                |021C| 0|
031E|0547|VFP_PitSwit|020F                |0111| 0|
031F|0546|VFP_PuzzleP|020E                |00FB| 2|
0320|0540|VFP_PodiumP|0467                |0111| 0|
0321|03CB|VFP_corepla|020A                |0223| 0|
0322|056A|VFP_mocklaz|0211                |00C6| 0|
0323|03C8|VFP_corepla|0209                |0223| 0|
0324|055F|VFP_corepla|0209                |00C6| 0|
0325|03C6|VFP_SmallRo|0202                |00F4| 0|
0326|03C2|VFPDragHead|0207                |0222| 0|
0327|03C0|VFPLavaBloc|0206                |021F| 0|
0328|03B7|VFPLift1   |01FE                |021D| 0|
0329|03BF|VFPLift2   |0205                |021D| 0|
032A|053F|VFPLift3   |01FE                |021D| 0|
032B|06BF|VFP_Spellst|02F2                |012A| 0|
032C|03BD|VFP_seqpoin|0466                |0221| 0|
032D|0820|VFPSeqObj  |0466                |0112| 0|
032E|03BC|VFP_DoorSwi|0204                |0220| 0|
032F|03E7|VFP_LiftInd|020B 020C           |0220| 0|
0330|03BB|VFP_RoundDo|0202                |00F4| 0|
0331|03BA|VFP_Platfor|0201                |021F| 0|
0332|07D9|VFP_Platfor|04E4                |021F| 0|
0333|03B9|VFP_Block1 |0467                |021E| 0|
0334|03B8|VFP_LiftSwi|0203                |0111| 0|
0335|03B0|VFP_Ladders|01FD                |021C| 0|
0336|03A7|VFP_Maindoo|01F5                |012E| 0|
0337|03AC|VFP_Doorloc|01FA                |0110| 0|
0338|03AA|VFP_Maindoo|01F5                |012E| 0|
0339|03A8|VFP_Door2  |01F6                |00F4| 0|
033A|03AB|VFP_Door2B |01F6                |00C6| 0|
033B|03A9|VFP_statueb|01F9 01F7 01F8      |021A| 0|
033C|03A0|VFP_MiniFir|01FB                |0218| 0|
033D|02FF|VFP_LevelCo|0467                |0216| 0|changes music, applies heat effect
033E|02C3|VFP_ObjCrea|0469                |0217| 0|
033F|0622|VFP_locksym|029B                |012A| 0|
0340|0850|VFP_Bobbing|01EF                |0112| 0|
0341|0857|VFP_Bobbing|01F0                |0112| 0|
0342|04DD|LINKA_levco|045F                |0238| 0|spawns an object and puts you in an endless animation loop with weird music
0343|0884|OFPclawOnly|0214                |0110| 0|
0344|082F|DFP_PowerSl|0000                |023C| 0|
0345|082A|DFP_Lightni|0000                |023B| 0|
0346|0828|DFPSpSG    |0219                |012A| 0|
0347|071B|DFP_WaterHi|045F                |012A| 0|
0348|071C|DFP_FireHit|045F                |012A| 0|
0349|06FD|DFP_InnerRi|0238                |012A| 0|
034A|06FE|DFP_OuterRi|0239                |012A| 0|
034B|0726|DFP_PlacePl|023A                |012A| 0|
034C|06FC|DFP_Water  |0237                |012A| 0|
034D|06FB|DFP_Bridge |0236                |0110| 0|
034E|055C|VFP_SpellPl|045F                |0228| 0|
034F|0501|DFP_SmallBr|0235                |00F4| 0|
0350|082E|DFP_ToLinkD|021A                |00F4| 0|
0351|04FA|DFP_PowerBo|0469                |012A| 0|
0352|0504|DFP_transla|0233                |00C6| 0|
0353|04F9|DFP_Platfor|0234                |023A| 0|
0354|04C3|DFPSpPl    |045F                |0237| 0|
0355|0499|DFP_LaserBe|045F                |0236| 0|
0356|04BF|DFP_blockwa|022C 022D 022E      |012A| 0|
0357|04E0|DFP_TargetB|022B                |0235| 0|
0358|04B5|DFP_TargetB|022A                |0235| 0|
0359|049B|DFP_PerchSw|0228                |0234| 0|
035A|049C|DFP_PerchBa|0227                |00F4| 0|
035B|0497|DFP_Statue1|0226                |0233| 0|
035C|0498|DFP_RotateP|0225                |0232| 0|
035D|0493|DFP_BigDoor|0221                |00F4| 0|
035E|0494|DFP_BigDoor|0221                |00C6| 0|
035F|0495|DFP_SmallDo|0222                |00F4| 0|
0360|04DE|DFP_SmallDo|0231                |00F4| 0|
0361|0490|DFP_PitSwit|021F                |0111| 0|
0362|049D|DFP_ForceSw|0229                |0111| 0|
0363|048D|DFP_ForceAw|0469                |0231| 0|
0364|0492|DFP_dish   |0223                |012A| 0|
0365|048C|DFP_PuzzleP|021E                |01FE| 2|
0366|0487|DFP_floorba|0218                |022F| 0|
0367|0488|DFP_wallbar|021B 021C 021D      |0230| 0|
0368|0442|DFP_Torch  |02DC                |022B| 0|
0369|042B|DFPSplstneA|02F3                |00C6| 0|
036A|087B|DFPSplstne |02F3                |012E| 0|
036B|03BE|VFPSplstneA|02F2                |00C6| 0|
036C|087C|VFPSplstne |02F2                |012E| 0|
036D|042C|DFP_seqpoin|0466                |022D| 0|
036E|0491|DFP_DoorSwi|0220                |022E| 0|
036F|042D|DFPSpDA    |023B                |022E| 0|
0370|0741|DFPSpDB    |023C                |012A| 0|
0371|04E6|DFP_Textblo|0232                |0239| 0|"no longer supported"
0372|042E|DFP_RoundDo|0215                |0110| 0|
0373|04C7|DFP_SmallTu|022F                |00F4| 0|
0374|0431|DFP_LevelCo|0467                |0229| 0|sets music
0375|0432|DFP_ObjCrea|045F                |022A| 0|
0376|07D6|WM_dummyfox|0001                |012A| 0|
0377|0797|WM_MediumSc|00DD                |00ED| 0|
0378|078B|WM_krazoast|023D                |012A| 0|
0379|078C|WM_krazoast|023E                |012A| 0|
037A|0783|WM_newcryst|0267                |0215| 0|
037B|0784|WM_newcryst|0266                |0215| 0|
037C|0785|WM_newcryst|0268                |0215| 0|
037D|0760|WM_padlock |0163                |0111| 0|
037E|0761|WM_Explosiv|0305                |012E| 0|
037F|074E|WM_drape   |023F                |02AD| 0|
0380|06AD|WM_Cloudrun|000E                |00C6| 0|
0381|056C|WM_TransTop|0269                |0214| 0|
0382|0569|WM_PlanetsS|045F                |0210| 0|
0383|0561|WM_Planets |045F                |0210| 0|
0384|0344|WM_BossDrak|0000                |00C6| 0|
0385|033E|WM_Krazoa1 |0282                |00C6| 0|
0386|033F|WM_Krazoa2 |0282                |00C6| 0|
0387|0340|WM_thorntai|00D4                |00C6| 0|
0388|0341|WM_thorntai|000E                |00C6| 0|
0389|033D|WM_Spellboo|0000                |00C6| 0|
038A|02E2|WM_BossDrak|0000                |00C6| 0|
038B|02BD|WM_sun     |0259 025A 025B      |020E| 0|
038C|02BC|WM_rock    |0258 0258           |012A| 0|
038D|02BB|WM_fallenco|0256                |012A| 0|
038E|02B7|WM_largeroc|0255                |012A| 0|
038F|0287|WM_consoles|02F2                |00ED| 0|
0390|0286|WM_5pushcra|02C7                |00EF| 0|
0391|0275|WM_WallCraw|0024                |0211| 0|
0392|0293|WM_Walkway1|0252                |012A| 0|
0393|0294|WM_Walkway2|0253                |012A| 0|
0394|0273|WM_NoPassVi|0250                |012A| 0|
0395|028C|WM_NoPassHo|0251                |012A| 0|
0396|0271|WM_MoonSeed|0044                |012A| 0|
0397|0265|WM_WarpPoin|02D1                |00F0| 0|
0398|022D|WM_Column_l|0246                |012A| 0|
0399|0264|WM_SpiritSe|0294                |020F| 0|
039A|0262|WM_Crystal |025D                |020E| 0|
039B|0268|WM_Planet  |045F                |012A| 0|
039C|0276|WM_PlanetMo|045F                |012A| 0|
039D|0277|WM_VConsole|024F                |0213| 0|
039E|013B|WM_seqobjec|0466                |01FA| 0|
039F|0139|WM_Galleon |0097                |01F8| 0|
03A0|00FB|WM_ObjCreat|0469                |01F9| 0|
03A1|0189|WM_GeneralS|0050                |020A| 0|
03A2|013D|WM_deaddino|000B                |028A| 1|
03A3|0142|WM_LaserBea|045F                |01FC| 0|
03A4|0144|WM_Pressure|0240                |01FE| 2|
03A5|013E|WM_Door1   |0241                |0110| 0|
03A6|013F|WM_Door2   |0242                |00C6| 0|
03A7|0140|WM_Door3   |0243                |00C6| 0|
03A8|0141|WM_Door4   |0244                |00C6| 0|
03A9|037A|WM_PlanDoor|0261                |00F4| 0|
03AA|037B|WM_PlanDoor|0262                |00C6| 0|
03AB|037C|WM_PlanDoor|0263                |00C6| 0|
03AC|037D|WM_PlanDoor|0264                |00C6| 0|
03AD|0145|WM_Column  |0245                |0116| 1|
03AE|0146|WM_Column_T|0246                |0116| 3|
03AF|014D|WM_LaserTar|031B 031C           |01FD| 0|
03B0|0151|WM_WarpDoor|0247                |00F4| 0|
03B1|0284|WM_Animcolr|0248                |00C6| 1|
03B2|015D|WM_colrise |0248                |0201| 1|
03B3|0150|WM_spiritpl|025E                |020C| 0|
03B4|072F|WM_Animspir|025E                |00C6| 0|
03B5|025F|WM_seqpoint|0466                |020D| 0|
03B6|0161|WMFinalDoor|0257                |0110| 0|
03B7|0174|WM_Torch   |046A                |0204| 0|
03B8|0177|WM_Vein    |046A                |0205| 0|
03B9|0178|WM_WallTorc|024B                |0206| 0|
03BA|0179|WM_Worm    |046A                |0207| 0|
03BB|017A|WM_Wallpowe|045F                |0208| 0|
03BC|017E|WM_LevelCon|0467                |0209| 0|sets music/rain SFX, gives everything green tint
03BD|04AE|SPitembeam |043E                |0289| 0|
03BE|0483|SPDrape    |0438                |0288| 0|
03BF|047F|SPScarab   |02B1 02B0           |0287| 0|
03C0|0481|SPSeqObj   |0466                |0112| 0|
03C1|047E|SPDoor     |0437                |0110| 0|
03C2|045C|SPShop     |0467                |0285| 0|
03C3|045D|SPShopKeepe|0436                |0286| 0|
03C4|045E|SPFruitSmal|02BB                |0284| 0|spawning shop items outside the shop gives "pick up" but you can't. inside, you can buy them
03C5|045F|SPEggSmall |02B9                |0284| 0|
03C6|0460|SPFruitLarg|043F                |0284| 0|
03C7|0461|SPEggLarge |0440                |0284| 0|
03C8|0462|SPBombSpore|0447                |0284| 0|
03C9|0463|SPMoonSeed |0161                |0284| 0|
03CA|0464|SPLantern  |037F                |0284| 0|
03CB|0465|SPBlueArtef|0443                |0284| 0|
03CC|0466|SPBlueMushr|00D6                |0284| 0|
03CD|07EF|SPSwapGift |0444                |0284| 0|
03CE|07F2|SPPda      |0445                |0284| 0|Would have been buyable PDA; appears as placeholder cube
03CF|0804|SPBinocular|0446                |0284| 0|
03D0|0467|SPFireFly  |02EF                |0284| 0|
03D1|0468|SPFuelCell |00F6                |0284| 0|
03D2|0701|SPSidekickB|00B5                |0284| 0|
03D3|0702|SPDusterHol|0441                |0284| 0|
03D4|0703|SPStaffHitB|0442                |0284| 0|
03D5|0469|SPMapTTH   |0439                |0284| 0|
03D6|086E|SPMapMMP   |0439                |0284| 0|
03D7|086F|SPMapLF    |0439                |0284| 0|
03D8|0870|SPMapCRF   |0439                |0284| 0|
03D9|0871|SPMapDIM   |0439                |0284| 0|
03DA|0873|SPMapWC    |0439                |0284| 0|
03DB|0874|SPMapDR    |0439                |0284| 0|
03DC|0875|SPMapKP    |0439                |0284| 0|
03DD|0876|SPMapOFP   |0439                |0284| 0|
03DE|0877|SPMapSW    |0439                |0284| 0|
03DF|0878|SPMapVFP   |0439                |0284| 0|
03E0|0879|SPMapCC    |0439                |0284| 0|
03E1|046A|SPReplayDis|0467                |0284| 0|"Level control" object, draws fuel cell?
03E2|0476|SPWell     |0467                |01BD| 0|
03E3|0866|GM_TokenPic|0448                |00ED| 0|
03E4|00F5|FElevContro|0467                |0142| 0|
03E5|00F6|FEseqobject|0466                |0143| 0|
03E6|002F|Rarelogo   |02D3                |00C6| 0|
03E7|002C|N64logo    |02D1                |00C6| 0|
03E8|077D|FrontFox   |01D1                |02C0| 2|title screen Fox - steals camera focus
03E9|077E|FrontPeppy |01D2                |02C0| 0|
03EA|077F|FrontSlippy|01D3                |02C0| 0|
03EB|0780|FrontRob   |01D4                |02C0| 0|
03EC|0841|FrontFalco |01C4                |02C0| 0|
03ED|0781|FrontPilots|01D6                |02C0| 0|pilot seat?
03EE|078A|FrontPilots|01D5                |02C0| 0|
03EF|07A7|FrontPlanet|01C5                |02C0| 0|
03F0|0840|FrontSeq   |0466                |0112| 0|
03F1|078F|DFSH_seqpoi|0466                |0221| 0|
03F2|036B|DFSH_LaserB|045F                |017B| 0|
03F3|01D0|DFSHcol    |0292                |012A| 0|
03F4|019C|DFSH_Shrine|0294                |0178| 0|
03F5|06B6|DFSH_Spirit|0294                |02AD| 0|
03F6|019E|DFSH_ObjCre|045F                |0179| 0|
03F7|01A0|DFSH_Spirit|0294                |00C6| 0|
03F8|01A2|DFSH_Door1 |028A                |00F4| 0|
03F9|01A3|DFSH_Door2 |028B                |00C6| 0|
03FA|01A4|DFSH_Door3 |028C                |00C6| 0|
03FB|01A5|DFSH_Door4 |028D                |00C6| 0|
03FC|07AF|MMSH_seqpoi|0466                |0221| 0|
03FD|01AC|MMSH_Shrine|0294                |018C| 0|
03FE|01B2|MMSH_Scales|0050                |018D| 0|
03FF|01D9|SpiritPrize|0294                |017A| 0|
0400|01B8|scalessword|0090                |012A| 0|
0401|03EE|MMSH_WaterS|045F                |018E| 0|
0402|085E|AnimShadowH|0040                |00C6| 0|
0403|085F|AnimShadowC|001C                |00C6| 0|
0404|071F|ECSH_seqpoi|0466                |0221| 0|
0405|01B9|ECSH_Shrine|0294                |018F| 0|
0406|01DF|SpiritPrize|0294                |017A| 0|
0407|01E0|ECSH_Spirit|0294                |017A| 0|
0408|01BF|ECSH_Cup   |02A3                |0190| 0|
0409|0743|EC_Shrine_d|013E 013F           |0110| 0|
040A|066E|ECSH_LaserB|045F                |01FC| 0|
040B|066F|ECSH_Pressu|0240                |01FE| 2|
040C|03F3|ECSH_Creato|0469                |0191| 0|
040D|01D7|ECSHcol    |02A4                |012A| 0|
040E|01BB|ECSH_Door1 |029F                |00F4| 0|
040F|01BC|ECSH_Door2 |02A0                |00C6| 0|
0410|01BD|ECSH_Door3 |02A1                |00C6| 0|
0411|01BE|ECSH_Door4 |02A2                |00C6| 0|
0412|0852|GPSH_seqpoi|0466                |0221| 0|
0413|01E7|GPSH_Shrine|0294                |0192| 0|
0414|01F1|GPSH_ObjCre|045F                |0193| 0|
0415|01F3|GPSH_Scene |045F                |0194| 0|
0416|01F4|GPSHpickobj|02A5                |0116| 3|
0417|01F5|GPSHpickobj|02A6                |0116| 3|
0418|01F6|GPSHpickobj|02A7                |0116| 3|
0419|01F7|GPSHpickobj|02A8                |0116| 3|
041A|01F8|GPSHpickobj|02A9                |0116| 3|
041B|01F9|GPSHpickobj|02AA                |0116| 3|
041C|07E3|DBSH_seqpoi|0466                |0221| 0|
041D|020F|DBSH_PushCl|0016                |00C6| 0|
041E|0202|DBSH_Shrine|0294                |0195| 0|
041F|020D|DBSH_Symbol|02AB                |0196| 0|
0420|0231|NWSH_Seqobj|0466                |0112| 0|
0421|07F1|NWSH_levcon|0467                |0198| 0|purple haze, chanting
0422|085D|Animscaless|007D                |00C6| 0|
0423|0723|DBprotectZo|0471                |012E| 0|
0424|05BC|DBHoleContr|0471                |0243| 0|
0425|0539|DBstealerwo|0022                |0242| 0|
0426|05C1|DBAnimThief|0022                |00C6| 0|
0427|02DF|DB_egg     |0353                |023F|12|
0428|035A|DB_AnimEgg |0353                |00C6| 0|
0429|05C0|DBAttractor|0466                |015F| 0|
042A|02E1|DBPointMum |045F                |023D| 0|
042B|0751|KillerSpike|0363                |012E| 0|
042C|0734|DRProjectil|02C8                |00F9| 0|
042D|06F5|DR_EarthSad|0355                |FFFF| 0|
042E|0864|DR_EarthDoo|0387                |0110| 0|
042F|0704|DR_BarrelGr|0360                |0283| 0|
0430|04A5|DR_AnimEart|000D                |00C6| 0|
0431|0416|DR_EarthWar|000D                |0257| 0|
0432|07CE|DRearthwalk|045F                |0111| 0|
0433|0419|DR_CloudRun|000E                |0258| 0|
0434|0484|DR_HighTop |0094                |0272| 0|
0435|0872|AnimHightop|0094                |00C6| 0|
0436|042A|GM_MazeWell|0467                |0263| 0|
0437|0843|GM_Token   |0448                |00C6| 0|
0438|03B4|DR_LiftLeve|0325                |00C6| 0|
0439|06CC|DR_Shield  |0385                |0110| 0|
043A|07CF|DR_TowerSwi|0386                |02B6| 0|
043B|06CD|DR_ShieldIn|0385                |00C6| 0|
043C|06D0|DR_Tower   |0388                |012E| 0|
043D|03B1|DR_Platform|02D7                |00EF| 0|
043E|06F3|DR_TestWall|03A3                |012E| 0|
043F|0417|DR_LaserCan|036A                |0261| 0|
0440|0716|DR_Generato|036C                |026F| 0|
0441|072E|DR_WallGene|037E                |026F| 0|
0442|0418|DR_PushCart|0365                |0271| 0|
0443|0428|DR_IonCanno|0375                |012E| 0|
0444|0429|DRbullet   |04D7 04D6           |0262| 0|
0445|03B6|DR_Seqobj  |0466                |0112| 0|
0446|073E|FireHoleCon|0466                |0112| 0|
0447|0706|DR_SeqobjBo|0466                |0112| 0|
0448|0435|DRBlastedWa|0376                |0159| 0|
0449|04E8|DR_AnimColl|0356                |00C6| 0|
044A|0437|DRExplodePi|0377 0378 0379 037A…|0166| 0|
044B|0777|ExplodePlan|0170 0171 0172 0173…|0166| 0|
044C|04E9|DRSmallExpl|0377 0378 0379 037A…|015A| 0|
044D|04EA|DRSmallExpl|0377 0378 0379 037A…|0166| 0|
044E|043E|DR_BigSkeet|0026                |0211| 0|
044F|0441|DR_SmallSke|0027                |0211| 0|
0450|043F|DR_Creator |045F                |0265| 0|
0451|06BD|DRHomingMis|04AA                |00DA| 0|
0452|046B|DR_Vines   |0380                |026D| 0|
0453|046D|DR_ExplodeD|0366                |0269| 0|
0454|046C|DR_Geezer  |045F                |026A| 0|
0455|0470|DR_Chimmey |045F                |026B| 0|
0456|0471|DR_CageCont|045F                |0268| 0|
0457|0472|DR_CageWith|0381                |026C| 0|
0458|086A|DR_CageNoRo|0382                |026C| 0|
0459|086B|DR_CageRope|0383                |026C| 0|
045A|0473|DR_CloudDoo|0373                |0110| 0|
045B|0474|DR_CloudDoo|0374                |00C6| 0|
045C|0477|DRPerch    |031F                |FFFF| 4|
045D|047C|DR_Shackle |0384                |026E| 0|
045E|047D|DR_BigShack|0389                |026E| 0|
045F|0486|DR_Rock    |038A                |0270| 0|
0460|0489|DR_HighDoor|0370                |0110| 0|
0461|048A|DR_HighDoor|0371                |00C6| 0|
0462|0737|DR_James1Bo|035A                |0110| 0|
0463|0738|DR_James2Bo|035B                |00C6| 0|
0464|04A4|FirePipe   |03A1                |0273| 0|
0465|0789|ProximityMi|0309                |0260| 0|
0466|0710|FireHole   |0362                |0273| 0|
0467|074B|FlameMuzzle|036B                |0273| 0|
0468|06F9|IceHole    |0362                |0273| 0|
0469|0730|SteamHoleNo|0362                |0273| 0|
046A|0731|SteamHoleFi|0362                |0273| 0|
046B|0732|SteamHoleDe|0362                |0273| 0|
046C|04A1|DR_pulley  |016C                |0274| 0|
046D|04A7|DR_cradle  |016B                |0275| 0|
046E|04A2|DR_TrackDoo|038E                |0112| 0|
046F|04A3|DR_TrackDoo|038F                |012E| 0|
0470|07E0|DR_DrakorDo|0372                |0110| 0|
0471|04B4|DRCollapseP|037D                |0278| 0|
0472|04B7|DRPlatformC|0393                |0278| 0|
0473|04B8|DRPlatformC|0394                |0278| 0|
0474|0438|DR_EnergyDi|035F                |0279| 0|
0475|04BC|DR_Collapse|0467                |027A| 0|
0476|04C0|DR_CaveIn  |0395 0396           |027B| 0|
0477|04E7|DR_CaveInFl|0397 0398           |027B| 0|
0478|03B2|DR_LightBea|0399                |027C| 0|
0479|04C8|DR_LandSqua|038C                |00C6| 0|
047A|04D2|DRMusicCont|0467                |027E| 0|
047B|04D5|DR_LightPol|039B                |0131| 0|
047C|04D6|DR_LightHal|0467                |027F| 0|
047D|04F4|DR_LightPol|039A                |027F| 0|
047E|0513|DR_LightLam|00AF                |027F| 0|
047F|04F8|DR_LightLam|039C                |027F| 0|
0480|04DA|DR_CloudPer|039D                |0280| 0|
0481|0733|DR_EarthCal|039E                |0281| 0|
0482|04E5|DR_CloudCal|03A0                |012E| 0|
0483|0881|DieSeqObjec|0466                |012E| 0|
0484|04F3|DieDuster  |02C6                |010E| 0|everything else goes black, game crashes
0485|0882|DieFox     |0001                |010E| 0|Fox death animation - you can still walk around
0486|0887|DieKrystal |04E8                |010E| 0|Krystal death animation
0487|07B0|AnimFox    |0001                |00C6| 0|
0488|07E1|AnimFoxLink|0001                |00C6| 0|
0489|03EB|SB_Cloudrun|000E                |00C6| 0|
048A|0078|CampFire   |02DA                |0129| 0|
048B|0436|ExplodeWall|0377 0378 0379 037A…|015A| 0|
048C|0776|ExplodePlan|0170 0171 0172 0173…|015A| 0|
048D|0778|ExplodePlan|016E 016F           |0269| 0|
048E|0573|Fall_Ladder|02BC 02BD 02BE 02BF |010A| 0|
048F|0285|sfxPlayer  |046A                |0133| 0|
0490|04CF|InvisibleHi|031B                |00FA| 0|
0491|006E|curve      |0465                |0125| 0|debug object?
0492|0005|checkpoint4|0458                |00E8| 0|
0493|000D|setuppoint |02D9                |00E9| 0|
0494|03E9|EndObject  |02D9                |0108| 0|
0495|0075|sideload   |02D9                |00EA| 0|
0496|05E7|siderepel  |0010                |00EB| 0|
0497|015F|siderepelWi|0010                |00EB| 0|
0498|0414|PortalSpell|0364                |010D| 0|
0499|0479|PortalDoorA|0364                |00C6| 0|
049A|043B|FireFlyLant|037F                |010B| 0|
049B|043C|LanternFire|02EF                |010C| 0|
049C|002E|MagicCaveTo|04CF                |011F| 0|staff glows when nearby
049D|0029|MagicCaveBo|0466                |011E| 0|dark effect; press A to do an animation and crash
049E|0106|MCProjDoor |04D0 04D1           |0110| 0|
049F|011A|MCUpgrade  |0466                |02B7| 0|
04A0|01C3|MCUpgradeMa|0466                |02B8| 0|
04A1|011B|MCStaffEffe|0472                |02B9| 0|
04A2|011C|MCLightning|0472                |02BA| 0|
04A3|086C|Lightning  |0472                |0141| 0|
04A4|0384|PerchObject|046B                |FFFF| 0|
04A5|0786|KPLandingPa|0466                |0112| 0|
04A6|0782|CF_BobbingC|017A                |0112| 0|
04A7|05EA|CFLandingPa|0466                |0112| 0|
04A8|0635|LandingPad_|0466                |0112| 0|
04A9|0889|WC_LandingP|0466                |0112| 0|
04AA|02DE|SH_NT_Landi|0466                |0112| 0|
04AB|063A|Arwingsteps|04C3                |00C6| 0|
04AC|0636|Landed_Arwi|0480                |011B| 0|Arwing on ground; can use it
04AD|087F|Landed_Arwi|0480                |011B| 0|can't be used
04AE|000F|texscroll  |046B                |0135| 0|
04AF|0014|texscroll2 |046B                |0134| 0|
04B0|0263|LFXEmitter |0479                |012D| 0|
04B1|00EC|Transporter|045F                |012C| 0|warp pad (won't let you warp)
04B2|0058|WarpPoint  |02D1                |00F0| 0|
04B3|0060|RestartPoin|046C                |00F0| 0|
04B4|00B3|CFDungeonBl|02D7                |00EF| 0|
04B5|0066|InvHit     |046A                |00F1| 0|
04B6|04EC|iceblast   |046C                |00F2| 0|
04B7|04F0|flameblast |046C                |00F3| 0|makes Tricky spew fire
04B8|019B|WaveAnimato|046D                |0136| 0|
04B9|04A8|TexFrameAni|046D                |013F| 0|
04BA|01B3|AlphaAnimat|046E                |0137| 0|
04BB|01CA|GroundAnima|0471                |0138| 0|
04BC|024F|HitAnimator|0478                |0139| 0|
04BD|047A|VisAnimator|046F                |013A| 0|
04BE|0160|WallAnimato|0471                |013B| 0|makes Tricky think there's something near
04BF|0008|XYZAnimator|0471                |013C| 0|
04C0|0133|ExplodeAnim|0471                |013D| 0|
04C1|001A|PadlockKey |02D4                |00ED| 0|
04C2|009E|GuardPass  |02D1                |00ED| 0|
04C3|000A|Spellstone |02F2                |00ED| 0|
04C4|031C|TrickyWarp |02D9                |0100| 0|
04C5|0440|TrickyGuard|045F                |0101| 0|
04C6|06F0|TrickyGuard|045F                |0120| 0|
04C7|001E|AnimCamera |045E                |00C6| 0|Cutscene camera, overrides normal camera
04C8|0006|Override   |0476                |00C6| 0|Controls another object during cutscenes
04C9|065A|DepthOfFiel|0476                |00C8| 0|
04CA|06D1|DepthOfFiel|0476                |00C6| 0|
04CB|0443|VariableObj|045F                |00C6| 0|Maybe "not a real object"; placeholder in scripts
04CC|0028|ExplodingWa|02CC                |00C6| 0|
04CD|061A|hologrambas|044B                |00C6| 0|
04CE|062E|hologramhaz|044C                |00C6| 0|
04CF|06CA|hazesphere |044E                |00C6| 0|
04D0|06EA|RipplePlain|044D                |00C6| 0|
04D1|0037|EffectBox  |02D5                |00EE| 0|
04D2|0070|xyzpoint   |0464                |FFFF| 0|
04D3|0044|StaticCamer|045E                |025A| 0|Overrides normal camera
04D4|0046|WalkCamera |045E                |FFFF| 0|
04D5|0130|Area       |0477                |00F6| 0|
04D6|0053|DigHole    |0471                |FFFF| 0|
04D7|014A|DigTunnel  |045F                |FFFF| 0|
04D8|006F|GroundQuake|046A                |FFFF| 0|a blue cube with FX written on it
04D9|0112|SidekickBal|00B5                |00F5| 0|Tricky's ball. you automatically pick it up. when thrown it flies off VERY fast and Tricky won't follow it.
04DA|05BA|SidekickBal|00B5                |00C6| 0|Tricky's ball, instantly despawns
04DB|01FE|LockIcon   |0451 0454 0455      |FFFF| 0|
04DC|0572|coldWaterCo|0467                |0119| 0|makes nearby water cold (you take damage being in it)
04DD|056E|animbubble |02FA                |00C6| 0|
04DE|005A|Duster     |02C6                |0118| 0|Bafomdad (1up); flies away to random spots
04DF|006A|BlueMushroo|00D6                |01A7| 0|
04E0|0169|BlueMushroo|00D6                |00C6| 0|
04E1|000B|EnergyEgg  |02B9                |00ED| 0|health pickup; frequently disappears, can't be collected
04E2|0446|EnergyEggAn|02B9                |00C6| 0|
04E3|03CD|Apple      |02BB                |00ED| 0|small health pickup
04E4|06A6|MoonSeedCol|0161                |00ED| 0|
04E5|0444|AppleAnim  |02BB                |00C6| 0|
04E6|0210|AppleOnTree|02BA 02BB           |0117| 0|
04E7|02C4|MagicDustSm|02C5                |00FF| 0|
04E8|05B0|MagicDustSm|02C5                |00C6| 0|
04E9|02CD|MagicDustMi|02C5                |00FF| 0|
04EA|05B1|MagicDustMi|02C5                |00C6| 0|
04EB|02CE|MagicDustLa|02C5                |00FF| 0|
04EC|05B2|MagicDustLa|02C5                |00C6| 0|
04ED|02CF|MagicDustHu|02C5                |00FF| 0|magic energy pickup
04EE|05B3|MagicDustHu|02C5                |00C6| 0|
04EF|03D3|GreenScarab|02B0                |0106| 0|
04F0|03D4|RedScarab  |02B0                |0106| 0|
04F1|03D5|GoldScarab |02B0                |0106| 0|
04F2|03D6|RainScarab |02B0                |0106| 0|
04F3|0451|GreenScarab|02B0                |00C7| 0|
04F4|0452|RedScarabAn|02AF                |00C6| 0|
04F5|0453|GoldScarabA|02B0                |00C6| 0|
04F6|0259|FireFly    |02EF                |020B| 0|
04F7|03CF|SmallBasket|02AC                |0104| 3|
04F8|03DE|LargeBasket|02AD                |0105| 3|empty
04F9|049F|LargeCrate |02B2                |0105| 3|
04FA|0831|LargeCrateL|02B3                |0105| 3|
04FB|0662|ReinforcedC|02B4                |0104| 3|
04FC|0663|TreasureChe|02B7                |011D| 3|
04FD|010A|MapTreasure|02B7 02B8           |011D| 3|"TREASURE CHEST"
04FE|02C0|MagicPlant |02C3 02C4           |00FE| 0|plant that drops magic pickups
04FF|0104|StayPoint  |0467                |0102| 0|
0500|01D3|ProjectileS|02C8 02C9           |00F9| 0|switch activated by fireball
0501|006D|GunPowderBa|016A                |0158| 0|
0502|0754|MetalBarrel|033E                |0158| 0|
0503|05E0|BarrelGener|033C                |0282| 0|doesn't actually generate barrels
0504|0748|BarrelPad  |033D                |012F| 0|
0505|085A|MetalPushBl|02B5                |00EF| 0|
0506|0794|SpiritDoorL|033F                |0167| 0|
0507|0795|SpiritDoorS|0340                |0157| 0|
0508|0194|BurnableVin|00D9                |00E7| 0|
0509|036D|BombPlant  |00D8                |01A9| 0|
050A|0198|BombPlantSp|0447                |01AA| 0|bomb spore, collectible
050B|0667|BombPlantSp|0447                |00C6| 0|bomb spore, despawns
050C|04B2|BombPlantin|045F                |01AB| 0|
050D|03F0|HoloPoint  |0341                |0168| 0|crashes Dolphin
050E|0523|MSBush     |0165                |017F| 0|
050F|0524|MSVine     |0167                |017F| 0|
0510|084C|MSSeqObject|0466                |0112| 0|
0511|054B|animMoonSee|0161                |00C6| 0|
0512|054C|MSPlantingS|0161                |025B| 0|
0513|0015|InfoPoint  |02C1                |00EC| 0|press A to temporarily hide the HUD
0514|077B|GroundQuake|0131                |00FB| 0|
0515|0176|fuelCell   |00F6                |0123| 0|
0516|0258|ReStartMark|00F7                |00E6| 0|
0517|017D|deathGas   |045F                |0124| 0|
0518|0837|deathGasNoF|045F                |0124| 0|
0519|07D5|fogControl |045F                |0140| 0|
051A|004B|TrigPnt    |0473 0461           |0126| 0|Probably triggers a seq when player is within some distance of this
051B|0230|TrigCyl    |0473                |0126| 0|Trigger Cylinder
051C|004C|TrigPln    |0472 045A           |0126| 0|Trigger Plane
051D|004D|TrigArea   |0474 0461           |0126| 0|Trigger Area
051E|004E|TrigTime   |0474 0461           |0126| 0|Trigger Time
051F|004F|TrigButt   |0474 0461           |0126| 0|Trigger Button?
0520|0050|TriggSetp  |0474 0461           |0126| 0|Trigger Setup?
0521|0054|TrigBits   |0474 0461           |0126| 0|Trigger GameBits?
0522|00F4|TrigCrve   |0475 0461           |0126| 0|Trigger Curve
0523|0601|ARWArwing  |0480                |029A| 0|
0524|06DE|ARWArwingTa|04A3                |012E| 0|
0525|0604|ARWArwingLa|0487 0486           |029B| 0|
0526|06AE|ARWArwingLa|0488                |029B| 0|
0527|0605|ARWArwingBo|048A                |029C| 0|
0528|0606|ARWArwingBo|0484                |029D| 0|
0529|0607|ARWArwingFo|0485                |00C6| 0|
052A|0608|ARWBombColl|0490 048F           |029F| 0|
052B|0609|ARWLaserCol|0490 0495           |029F| 0|
052C|060A|ARWContaine|0490                |029F| 0|
052D|06D9|ARWSporeCol|0492                |029F| 0|
052E|06DA|ARWDinoEggC|0494                |029F| 0|
052F|06DB|ARWMoonSeed|0493                |029F| 0|
0530|060B|ARWGoldRing|0496 0497           |02A0| 0|
0531|060C|ARWSilverRi|0498 0499           |02A0| 0|
0532|07E9|ARWBlocker |048B                |02A8| 0|
0533|07ED|ARWBlockerS|048C                |02A8| 0|
0534|07EB|ARWBlockerD|048D                |00C6| 0|
0535|07EC|ARWBlockerD|048E                |00C6| 0|
0536|060D|ARWLevelCon|0467                |02A1| 0|
0537|060F|ARWSpeedStr|049A                |02A2| 0|
0538|0610|ARWArwingGu|049D 049F           |029D| 0|
0539|0615|ARWArwingGu|049E 04A0           |029D| 0|
053A|0611|ARWArwingRo|049B 049C           |029D| 0|
053B|07F0|ARWSquadron|0467                |02A6| 0|
053C|0616|ARWBigAster|04A1                |02A6| 0|
053D|0617|ARWSmallAst|04A2                |02A6| 0|
053E|06D3|ARWAnimSmal|04A2                |00C6| 0|
053F|07EE|ARWAnimBigA|04A1                |00C6| 0|
0540|0618|ARWGenerato|0467                |02A5| 0|
0541|0671|ARWProximit|04A6                |02A7| 0|
0542|069E|ARWTimedMin|04A6                |02A7| 0|
0543|069F|ARWStaticGu|0467                |FFFF| 0|
0544|06A0|ARWMobileGu|04A5                |02A6| 0|
0545|06A1|ARWGroundGu|0467                |02A6| 0|
0546|06D5|ARWShipFly |04A7                |02A6| 0|
0547|06D6|ARWShipTwin|04A8                |02A6| 0|
0548|06D7|ARWShipAnge|04A9                |02A6| 0|
0549|06D4|ARWSeqObjec|0466                |0112| 0|
054A|06DD|ARWStarFiel|01BA                |012E| 0|
054B|06DF|ARWDarkIceP|019C                |00C6| 0|
054C|06E0|ARWDragonRo|019A                |00C6| 0|
054D|06E1|ARWCloudRun|0199                |00C6| 0|
054E|06E2|ARWWalledCi|019B                |00C6| 0|
054F|06E3|ARWDinoPlan|0198                |00C6| 0|
0550|0814|ARWAnimBomb|048A                |00C6| 0|
0551|061B|LGTPointLig|047C 047D           |02A9| 0|illuminates area
0552|061C|LGTDirectio|047E                |02AA| 0|
0553|061D|LGTProjecte|0467                |02AB| 0|
0554|064C|LGTControlL|0467                |02AC| 0|
0555|0627|SKYScapeDef|04AB                |FFFF| 0|clouds
0556|0629|SKYScapeSto|04AC                |FFFF| 0|
0557|075E|SKYScapeSto|04AD                |FFFF| 0|
0558|05F5|SKYScapeSpa|01BA                |FFFF| 0|
0559|0628|SKYRingDefa|04AE                |FFFF| 0|
055A|0762|SKYRingStor|04AF                |FFFF| 0|
055B|062A|SKYMountain|04B0                |FFFF| 0|
055C|085C|SKYmountain|04B1                |FFFF| 0|
055D|0861|SKYmountain|04B2                |FFFF| 0|
055E|0863|SKYmountain|04B3                |FFFF| 0|
055F|062B|SKYSun     |04B4                |FFFF| 0|the sun
0560|062C|SKYMoon    |04B5                |FFFF| 0|the moon
0561|0829|SkyVortS   |04B6                |02B3| 0|
0562|029A|SkyVortC   |04B7                |02B3| 0|
0563|0835|WndLiftS   |04B8                |02B3| 0|
0564|0838|WndLiftC   |04B9                |02B3| 0|
0565|083D|DIM_PitVort|04BA                |02B3| 0|
0566|081A|DirectionSi|0102 0103           |012E| 0|
0567|008A|FirePole   |02EE                |012E| 0|
0568|06AF|BlueFernFlo|0104                |02AD| 0|
0569|06B0|WhiteFernFl|0105                |02AD| 0|
056A|06B1|YellowFernF|0106                |02AD| 0|
056B|06B2|AlienTreePa|0107                |011A| 0|
056C|06B8|AlienSpore |0162                |02AD| 0|
056D|05CE|BlueFlowerP|0108                |02AD| 0|
056E|0630|BlueWhiteFl|0109                |02AD| 0|
056F|0631|RedYellowFl|010A                |02AD| 0|
0570|0632|YellowWhite|010B                |02AD| 0|
0571|05CF|BullRush   |0113                |02AD| 0|
0572|05D0|BullRushClu|0114                |02AD| 0|
0573|0634|LongGrassCl|0115                |02AD| 0|
0574|0880|DragonRockG|04D5                |02AD| 0|
0575|06B3|AlienGrassC|0119                |02AD| 0|
0576|06B9|AlienGrassC|011A                |02AD| 0|
0577|05D1|FernTree   |010C                |02AF| 0|
0578|0798|smallfern  |010E                |02AF| 0|
0579|0799|tallpalmtre|010F                |02AF| 0|
057A|077A|JungleTree |0110 0111           |02AF| 0|
057B|0719|BrokenPipe |0357                |02B0| 0|
057C|071A|MetalRafter|0358                |02B0| 0|
057D|0649|BoulderOne |0116                |02B0| 0|
057E|0700|RedBoulder |0361                |02B0| 0|
057F|0727|ThornBush  |0359                |024E| 0|
0580|0749|Cactus     |04D3                |02B0| 0|
0581|064A|DragonFly  |0117                |012E| 0|
0582|02D7|CurveFish  |0118                |0103| 0|
0583|07AA|AnimFish   |0118                |00C6| 0|
0584|0030|SnowGrass  |011B                |02AD| 0|
0585|074A|RootPlant  |04D4                |02AF| 0|
0586|0032|SnowBullrus|011C                |02AD| 0|
0587|0038|SnowBoulder|011D                |02B0| 0|
0588|0039|SnowTree1  |011E                |02AF| 0|
0589|003B|SnowBush   |011F                |011A| 0|
058A|0624|SnowTree2  |0120                |02AF| 0|
058B|070C|SnowTree3  |0121                |02AF| 0|
058C|070D|SnowTree4  |0122                |02AF| 0|
058D|070E|SnowLog    |0123                |011A| 0|
058E|0625|SnowFruitTr|0124                |02AF| 0|
058F|0062|SulphurCrys|0125                |011A| 0|
0590|0063|CraterFlame|045F                |01E7| 0|
0591|06C5|CobwebCorne|0126                |011A| 0|
0592|06C6|CobwebCeili|0127                |011A| 0|
0593|06C7|CobwebEdge |0128                |011A| 0|
0594|06C8|HangingPlan|0129                |02AD| 0|
0595|06C9|HangingPlan|012A                |02AD| 0|
0596|06E5|GrassWeedCl|012B                |011A| 0|
0597|06E6|GrassSupaCh|012C                |011A| 0|
0598|06EE|FernBush   |012D                |011A| 0|
0599|06EF|FernCurly  |012E                |011A| 0|
059A|06F6|WaterLillyL|012F                |02AD| 0|
059B|06F7|WaterLillyF|0130                |011A| 0|
059C|06E8|CmbSrc     |0000                |02B1| 0|
059D|07A8|CmbSrcTPole|014D                |02B1| 0|
059E|0853|CmbSrcTWall|024C                |02B1| 0|
059F|0758|ThusterSour|0000                |02B1| 0|
05A0|0802|DustMoteSou|045F                |02B2| 0|
05A1|0807|TailLightSo|045F                |02B2| 0|
05A2|080E|FireWorkSou|045F                |02B2| 0|
05A3|0705|HangingLigh|014C                |0206| 0|
05A4|0712|PoleLight  |014E                |0206| 0|
05A5|0717|PoleFlame  |014D                |0206| 0|
05A6|075D|LightSource|045F                |0206| 0|burning sound effect?
05A7|00D4|FXEmit     |0000                |012B| 0|
05A8|0354|AreaFXEmit |0000                |0130| 0|
05A9|0377|WaterFallSp|0000                |0132| 0|
05AA|035E|TAreaFXEmit|0000                |0130| 0|
05AB|06ED|Sea        |0000                |FFFF| 0|
05AC|064D|StaffAction|0467                |011C| 0|
05AD|064F|StaffBoostP|0088                |011C| 0|
05AE|0650|StaffBoulde|0089                |011C| 0|
05AF|0651|StaffBoulde|008A                |011C| 0|
05B0|0668|StaffBoulde|008B                |011C| 0|
05B1|066B|StaffLeverO|008C                |011C| 0|
05B2|066D|StaffLeverT|008D                |011C| 0|
05B3|065E|CommandMenu|04BC 04BD 04BE      |FFFF| 0|the C stick menu from the HUD
05B4|065F|CommandMenu|04BF                |FFFF| 0|
05B5|07DA|CommandMenu|04C0                |FFFF| 0|
05B6|07DB|CommandMenu|04C1 04C2           |FFFF| 0|
05B7|0665|FrontEndLog|04C4                |FFFF| 0|
05B8|03DF|Blue_bean  |02BB                |0106| 0|
05B9|0009|EnergyGem1 |046A                |012A| 0|another FX cube
05BA|0445|beanAnim   |02BB                |00C6| 0|
05BB|00A3|DFropenode |0000                |0175| 0|
05BC|0018|DFsequences|0466                |0112| 0|
05BD|008B|DFSH_Door1S|028E                |0176| 0|
05BE|03A1|DFSH_Door2S|028F                |0177| 0|
05BF|0272|WM_PureMagi|02EB                |00ED| 0|
05C0|03A2|DFSH_Door3S|0290                |0177| 0|
05C1|03A3|DFSH_Door4S|0291                |0177| 0|
05C2|078E|Footstep   |0002                |FFFF| 0|a light yellow cylinder
05C3|0885|WarpCigar  |04E6                |00C6| 0|
05C4|0886|WarpGasCyli|04E7                |00C6| 0|
