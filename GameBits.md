The GameBits system is a set of bit-packed tables that store game state information. There are four tables in total:

Tbl|Offset  |Size|Note
---|--------|----|-----
  0|803a4198|0080|temporary table
  1|00000564|0074|
  2|00000024|0144|
  3|000005D8|00AC|

Table 0 is temporary (offset is a RAM address); the other three are saved (offset is within the save file).

"Size" is number of bytes. Each "bit" (as the game calls them) is a variable number of (binary) bits wide (1 to 32) packed in the table.

The file `BITTABLE.bin` defines the location of each Bit:

Offset|Type |Description
------|-----|-----------
000000|u16  |Bit (not byte) offset into table
000002|u8   |High 2 bits: table index; low 6 bits: unknown
000003|u8   |unknown

Curiosities:
* Bits 0x95, 0x96 are forced to always be 1 and 0 respectively. These are used to mark items in the [shop](Shop) as always or never available. They're apparently also referenced by the Egg Stealers and scrolling textures, but changing them seems to have no effect there.
* Although there are only 0xF58 bits, the max bit ID is 0x1EA0 (which is 0xF50 * 2).
* Bit 0x1BE tracks how many scarabs you have, and is displayed in the C menu under Give Scarabs. However, a separate variable tracks how many you have for spending, and is shown in the HUD.
* There are two bits that track fireflies, but only one is displayed. There's also another bit that indicates having 0 fireflies.
* Most items use the same bit for "have item" and "bought item"; however, there are a few exceptions, such as Tricky's Ball.

The following lists all known bits by ID.
* Name: a name I've made up
* ?: Unknown (fields 0x03, 0x13)
* MaxValue: the largest possible value (size of this field)
* NewGame: value at the very beginning of the game
* ChapterN: value in Chapter N (from the hidden chapter select)
* EndGame: value near the very end of the game (after collecting the last spirit)
* Note: a note, surprisingly enough

values are in hex.

Bits 0x95 and 0x96 are overridden in the function that checks bits, ignoring the actual values shown here.

The full table is too large for the wiki, so only known entries are shown. Refer to `notes/gamebits/gamebits.txt` in the main repository for the full list.

# Table 0 (temporary)
Bit#|Name                    |??|?|MaxValue|NewGame |Chapter2|Chapter3|Chapter4|Chapter5|EndGame |Note
----|------------------------|--|-|--------|--------|--------|--------|--------|--------|--------|----
0000|CantCallTricky          |00|0|       1|       1|       0|       0|       0|       0|       0|
0001|HaveTrickyFind          |00|0|       1|       0|       0|       0|       0|       0|       0|
0002|HaveCallTricky          |00|0|       1|       0|       0|       0|       0|       0|       0|
0003|HaveTrickyStay          |00|0|       1|       0|       0|       0|       0|       0|       0|
0004|HaveTrickyFlame         |00|0|       1|       0|       0|       0|       0|       0|       0|
0018|ClimbOnSnowHorn         |00|0|       1|       0|       0|       0|       0|       0|       0|climbing onto SnowHorn (will warp you to nearby one)
0019|ClimbOffSnowHorn        |00|0|       1|       0|       0|       0|       0|       0|       0|
0095|Always1                 |00|0|       1|       0|       0|       0|       0|       0|       0|used for always-available shop items
0096|Always0                 |00|0|       1|       0|       0|       0|       0|       0|       0|used for never-available (unused) shop items
0241|HaveSilverKey241        |00|0|       1|       0|       0|       0|       0|       0|       0|
03E3|SnowHorn03E3            |00|0|       1|       0|       0|       0|       0|       0|       0|related to riding SnowHorn
04E3|TrickyTalk              |00|0|      FF|       0|      FF|      FF|      FF|      FF|       0|if < FF, can talk to Tricky, but he won't say anything
058D|NoMapData               |00|0|       1|       0|       0|       0|       0|       0|       0|Force No Map Data
05BA|SnowHown05BA            |00|0|       1|       0|       0|       0|       0|       0|       0|related to riding SnowHorn
05BB|SnowHown05BB            |00|0|       1|       0|       0|       0|       0|       0|       0|related to riding SnowHorn
091E|WarpRelated091E         |00|0|       1|       0|       0|       0|       0|       0|       0|related to warp pads
09D5|IncomingCommunication   |00|0|       1|       0|       0|       0|       0|       0|       0|Slippy calling you
0C30|PlayerIsDisguised       |00|0|       1|       0|       0|       0|       0|       0|       0|
0EFB|WarpRelated0EFB         |00|0|       1|       0|       0|       0|       0|       0|       0|related to warp pads
0EFE|ShopRelated0EFE         |00|0|       1|       0|       0|       0|       0|       0|       0|related to shopkeeper
0F3C|                        |00|0|       1|       1|       0|       0|       0|       0|       0|should be UsedCheatToken8, but that doesn't exist?

# Table 1
Bit#|Name                    |??|?|MaxValue|NewGame |Chapter2|Chapter3|Chapter4|Chapter5|EndGame |Note
----|------------------------|--|-|--------|--------|--------|--------|--------|--------|--------|----
0005|HaveTrickysBall         |00|0|       1|       0|       0|       0|       0|       1|       1|separate from BoughtTrickysBall
0044|HavePrisonKey           |00|0|       1|       0|       0|       0|       0|       0|       0|
0075|HaveStaff               |00|0|       1|       0|       1|       1|       1|       1|       1|
02D6|HaveFireGem             |00|0|       1|       0|       0|       0|       0|       0|       0|
0336|HaveKey336              |00|0|       1|       0|       0|       0|       0|       0|       0|XXX where is this key from?
07BF|HaveSpellStone7BF       |00|0|       1|       0|       0|       0|       0|       0|       0|
091C|HaveKPGoldKey           |00|0|       1|       0|       1|       1|       1|       1|       1|from Krazoa Palace
0970|SavedWithOneLessHealth  |00|0|       1|       0|       0|       0|       0|       0|       0|game saved with one less health - no idea why this exists

# Table 2
Bit#|Name                    |??|?|MaxValue|NewGame |Chapter2|Chapter3|Chapter4|Chapter5|EndGame |Note
----|------------------------|--|-|--------|--------|--------|--------|--------|--------|--------|----
0025|BoughtTrickysBall       |00|0|       1|       0|       0|       0|       0|       0|       1|separate from HaveTrickysBall
002A|UsedShackleKey          |27|1|       1|       0|       1|       1|       1|       1|       1|
002B|HaveShackleKey          |00|0|       1|       0|       1|       1|       1|       1|       1|
002D|HaveFireballSpell       |0B|1|       1|       0|       1|       1|       1|       1|       1|
0040|HaveSharpClawDisguise   |00|0|       1|       0|       0|       1|       1|       1|       1|
0051|HaveRedCrystal          |00|0|       1|       0|       0|       0|       0|       0|       0|
0052|HaveGreenCrystal        |00|0|       1|       0|       0|       0|       0|       0|       0|
0053|HaveBlueCrystal         |00|0|       1|       0|       0|       0|       0|       0|       0|
0060|HavePowerKey            |00|0|       1|       0|       0|       0|       0|       0|       0|
00A9|NumFireGems             |00|0|       3|       0|       0|       0|       0|       0|       0|
00B4|UsedUnknownItem         |00|0|       1|       0|       0|       0|       0|       0|       0|
00C1|NumTrickyFoods          |00|0|       F|       0|       9|       B|       B|       F|       F|Number of Tricky foods (GrubTub Fungus)
00C2|NumMushroomsFedToQueen  |00|0|       7|       0|       6|       6|       6|       6|       6|
00C7|HaveUnknownItem         |00|0|       1|       0|       0|       0|       0|       0|       0|Item name is "Unknown"
0107|HaveGroundQuake         |40|1|       1|       0|       0|       1|       1|       1|       1|
0123|HaveFireSpellStone1     |35|1|       1|       0|       1|       0|       0|       0|       0|
013D|NumFireflies            |00|0|      1F|       0|       4|       6|       6|       6|       7|
013E|HaveFireflyLantern      |1D|1|       1|       0|       1|       1|       1|       1|       1|
0170|NumAlpineRoots170       |00|0|       3|       0|       0|       0|       0|       0|       0|
017B|HaveCog1                |00|0|       1|       0|       1|       1|       1|       1|       1|
017E|HaveCog2                |00|0|       1|       0|       1|       1|       1|       1|       1|
017F|HaveCog3                |00|0|       1|       0|       1|       1|       1|       1|       1|
0180|HaveCog4                |00|0|       1|       0|       1|       1|       1|       1|       1|
0181|PlacedCog1              |00|0|       1|       0|       1|       1|       1|       1|       1|
0182|PlacedCog2              |00|0|       1|       0|       1|       1|       1|       1|       1|
0183|PlacedCog3              |00|0|       1|       0|       1|       1|       1|       1|       1|
0184|PlacedCog4              |00|0|       1|       0|       1|       1|       1|       1|       1|
0186|LoadTrickyBadge         |00|0|       1|       0|       0|       0|       0|       0|       1|
018B|StaffRelated018B        |0A|1|       1|       0|       1|       1|       1|       1|       1|
0194|NumFireWeeds            |00|0|       3|       0|       0|       0|       0|       0|       0|
01A2|BoughtSnowHornArtifact  |85|1|       1|       0|       0|       0|       0|       1|       1|
01A3|UsedSnowHownArtifact    |86|1|       1|       0|       0|       0|       0|       1|       1|
01B8|MapId01B8               |00|0|      FF|       0|      5F|      10|      15|      15|      35|destination map ID of some warp - dimhornplinth, clouddungeon, kraztest, kamdrag
01BE|MoneyGiveScarabs        |00|0|      FF|       0|      2C|       B|      13|      14|      22|Money (in Give Scarabs option)
01EE|HaveDinosaurHorn        |2C|1|       1|       0|       1|       1|       1|       1|       1|
01F1|HaveGoldKey             |00|0|       1|       0|       1|       1|       1|       1|       1|
01F3|HaveSilverKey1F3        |00|0|       1|       0|       1|       1|       1|       1|       1|
0201|HaveSunStone            |00|0|       1|       0|       0|       0|       0|       0|       1|
0202|UsedSunStone            |00|0|       1|       0|       0|       0|       0|       0|       1|
0219|UsedGoldKey             |00|0|       1|       0|       1|       1|       1|       1|       1|
021A|UsedSilverKey1F3        |00|0|       1|       0|       1|       1|       1|       1|       1|
022B|UsedFireSpellStone1     |00|0|       1|       0|       0|       0|       0|       0|       0|
0242|UsedSilverKey241        |00|0|       1|       0|       0|       0|       0|       0|       0|
0243|UsedMoonStone           |00|0|       1|       0|       0|       0|       0|       0|       1|
025A|UsedGoldTooth           |00|0|       1|       0|       0|       0|       1|       1|       1|
025B|UsedSilverTooth         |00|0|       1|       0|       0|       0|       1|       1|       1|
0264|HaveMoonStone           |00|0|       1|       0|       0|       0|       0|       0|       1|
0282|HaveSilverKey282        |00|0|       1|       0|       0|       0|       0|       0|       0|
0283|UsedSilverKey282        |00|0|       1|       0|       0|       0|       0|       0|       0|
02E8|HaveWaterSpellStone1    |5C|1|       1|       0|       0|       1|       0|       0|       0|
03F5|NumFuelCells            |00|0|      FF|       0|       1|       0|       0|       A|      18|
03F8|CanThrowBall            |00|0|       1|       0|       0|       0|       0|       0|       1|set after throwing and you can throw multiple balls!
03F9|WorldMapDarkIce         |24|1|       1|       0|       1|       1|       1|       1|       1|unlocked DarkIce Mines on world map
03FA|WorldMapCloudFort       |4F|1|       1|       0|       0|       1|       1|       1|       1|unlocked CloudRunner Fortress on world map
03FB|WorldMapWallCity        |73|1|       1|       0|       0|       0|       1|       1|       1|unlocked Walled City on world map
03FC|WorldMapDragRock        |8C|1|       1|       0|       0|       0|       0|       1|       1|unlocked Dragon Rock on world map
0453|UsedKey611              |37|1|       1|       0|       0|       1|       1|       1|       1|
04E4|CanUseTricky            |00|0|       1|       0|       1|       1|       1|       1|       0|can use Tricky commands
0576|NumAlpineRoots576       |00|0|       7|       0|       0|       0|       0|       0|       0|
059D|HaveVolcanoMap          |00|0|       1|       0|       0|       0|       0|       0|       1|Have Volcano Force Point Map
059E|HaveDarkIceMap          |00|0|       1|       0|       0|       0|       0|       0|       1|Have DarkIce Mines Map
05A0|HaveSnowWastesMap       |00|0|       1|       0|       0|       0|       0|       0|       1|Have SnowHorn Wastes Map
05A1|HaveCloudFortMap        |00|0|       1|       0|       0|       0|       0|       0|       1|Have CloudRunner Fortress Map
05A2|HaveLightFootMap        |00|0|       1|       0|       0|       0|       0|       0|       1|Have LightFoot Village Map
05A3|HaveHollowMap           |00|0|       1|       0|       0|       0|       0|       0|       1|Have ThornTail Hollow Map
05BD|HaveOpenPortal          |00|0|       1|       0|       0|       0|       1|       1|       1|
05CE|HaveIceBlast            |3A|1|       1|       0|       0|       1|       1|       1|       1|
05D6|NumFirefliesNotShown    |00|0|      1F|       0|       4|       6|       6|       6|       7|
0611|HaveKey611              |00|0|       1|       0|       0|       1|       1|       1|       1|
0647|UsedBlock2              |00|0|       1|       0|       0|       0|       1|       1|       1|
066C|NumBombSpores           |00|0|       7|       0|       0|       3|       2|       4|       3|
066D|NumWhiteMushrooms       |00|0|       7|       0|       0|       0|       0|       0|       0|
07BD|HaveSpellStone7BD       |00|0|       1|       0|       0|       0|       0|       0|       0|unused?
07DD|HaveDragRockMap         |00|0|       1|       0|       0|       0|       0|       0|       1|
07E5|HaveKrazoaMap           |00|0|       1|       0|       0|       0|       0|       0|       1|
07E9|HaveOceanMap            |00|0|       1|       0|       0|       0|       0|       0|       1|Have Ocean Force Point Map
081D|HaveSilverTooth         |00|0|       1|       0|       0|       0|       1|       1|       1|
081E|HaveGoldTooth           |00|0|       1|       0|       0|       0|       1|       1|       1|
082E|HaveWallCityMap         |00|0|       1|       0|       0|       0|       0|       0|       1|
082F|HaveCapeClawMap         |00|0|       1|       0|       0|       0|       0|       0|       1|
0835|HaveMoonPassMap         |00|0|       1|       0|       0|       0|       0|       0|       1|
083A|HaveSpellStone83A       |00|0|       1|       0|       0|       0|       0|       0|       0|unused?
083B|HaveFireSpellStone2     |7D|1|       1|       0|       0|       0|       1|       0|       0|
083C|HaveWaterSpellStone2    |9D|1|       1|       0|       0|       0|       0|       1|       0|
086A|NumMoonSeeds            |00|0|       7|       0|       0|       1|       1|       0|       7|
08A0|HaveUnknownItem8A0      |71|1|       1|       0|       0|       0|       0|       0|       0|
08A2|UsedUnknownItem8A0      |00|0|       1|       0|       0|       0|       1|       1|       1|
090D|HaveStaffGem            |00|0|       1|       0|       1|       1|       1|       1|       1|Have collected a Staff Energy Gem (if 0, explain it when you collect one)
0912|WarpRelated0912         |00|0|       1|       0|       1|       1|       1|       1|       1|related to warp pads
0919|Have50ScarabBag         |00|0|       1|       0|       1|       1|       1|       1|       1|
091A|Have100ScarabBag        |00|0|       1|       0|       0|       1|       1|       1|       1|
091B|Have200ScarabBag        |00|0|       1|       0|       0|       0|       0|       1|       1|
0953|HaveFlute               |00|0|       1|       0|       0|       1|       1|       1|       1|
0957|HaveStaffBooster        |1C|1|       1|       0|       1|       1|       1|       1|       1|
0958|HaveLaserSpell          |00|0|       1|       0|       0|       0|       0|       0|       0|Have Rapid Fire Laser Spell (unused)
0960|CantUsePortalSpell      |00|0|       1|       0|       1|       1|       1|       1|       1|
0961|StaffRelated0961        |00|0|       1|       0|       0|       0|       0|       0|       0|
0964|CantUseStaffBooster     |00|0|       1|       0|       1|       1|       1|       1|       1|
0965|StaffRelated0965        |00|0|       1|       0|       1|       0|       0|       0|       0|
0967|CantUseFireflies        |00|0|       1|       1|       0|       0|       0|       0|       0|disables lantern in menu
0969|CantUseSharpClawDisguise|00|0|       1|       0|       1|       0|       0|       0|       0|
096B|CantUseSuperQuake       |00|0|       1|       0|       1|       0|       0|       0|       0|
0986|CantUseFireballSpell    |00|0|       1|       0|       1|       0|       0|       0|       0|
0A63|WorldMapDinoPlanet      |00|0|       1|       0|       1|       1|       1|       1|       1|unlocked Dinosaur Planet on world map (automatically set when loading the world map)
0ADA|UsedKPGoldKey           |00|0|       1|       0|       1|       1|       1|       1|       1|in Krazoa Palace
0AF7|NumGoldBars             |00|0|       7|       0|       0|       0|       0|       0|       0|
0B98|ShowBombCounter         |00|0|       1|       0|       1|       1|       1|       1|       1|on HUD
0B99|ShowTrickyFoodCounter   |00|0|       1|       0|       1|       1|       1|       1|       1|
0B9A|ShowFireflyCounter      |00|0|       1|       0|       1|       1|       1|       1|       1|
0B9B|ShowMoonSeedCounter     |00|0|       1|       0|       0|       1|       1|       1|       1|
0B9C|ShowScarabCounter       |00|0|       1|       0|       1|       1|       1|       1|       1|
0BDE|UsedBlock3              |00|0|       1|       0|       0|       0|       1|       1|       1|
0BE5|UsedBlock1              |00|0|       1|       0|       0|       0|       0|       0|       1|
0C11|HaveTricky              |00|0|       1|       0|       0|       0|       0|       0|       0|maybe wrong
0C25|HaveBlock1              |00|0|       1|       0|       0|       0|       0|       0|       1|in LightFoot Village
0C26|HaveBlock2              |00|0|       1|       0|       0|       0|       1|       1|       1|
0C27|HaveBlock3              |00|0|       1|       0|       0|       0|       1|       1|       1|
0C55|HaveSuperQuake          |78|1|       1|       0|       0|       0|       1|       1|       1|
0C64|HaveViewfinder          |A5|1|       1|       0|       0|       0|       1|       1|       1|aka High-Defnition Display Device or Zoom Goggles
0C7C|BoughtRockCandy         |00|0|       1|       0|       1|       1|       1|       1|       1|
0C7D|UsedRockCandy           |0E|1|       1|       0|       1|       1|       1|       1|       1|
0C8B|LinkETunnelOpen         |00|0|       1|       0|       0|       1|       1|       1|       1|broke open wind tunnel in LinkE
0C8D|HavePDA                 |00|0|       1|       0|       1|       1|       1|       1|       1|
0CBC|CantUseSpellStone       |00|0|       1|       0|       0|       0|       0|       0|       0|dims them in the menu
0D16|UsedGateKey             |00|0|       1|       0|       1|       1|       1|       1|       1|
0D20|HaveGateKey             |1F|1|       1|       0|       1|       1|       1|       1|       1|
0D97|ShowFuelCellCounter     |00|0|       1|       0|       1|       1|       1|       1|       1|on HUD
0DDC|HaveCheatToken0         |00|0|       1|       0|       0|       0|       0|       0|       1|Display Credits
0DDD|HaveCheatToken3         |00|0|       1|       0|       0|       0|       0|       0|       1|Dino Language
0DDE|HaveCheatToken2         |00|0|       1|       0|       0|       0|       0|       0|       0|Music Test
0DDF|HaveCheatToken6         |00|0|       1|       0|       0|       0|       0|       0|       0|
0DE0|HaveCheatToken4         |00|0|       1|       0|       0|       0|       0|       0|       1|
0DE1|HaveCheatToken7         |00|0|       1|       0|       0|       0|       0|       0|       1|
0DE2|HaveCheatToken1         |00|0|       1|       0|       0|       0|       0|       0|       0|Sepia Mode
0DE3|HaveCheatToken5         |00|0|       1|       0|       0|       0|       0|       0|       1|
0DE4|HaveCheatToken8         |00|0|       1|       0|       0|       0|       0|       0|       0|No corresponding UsedCheatToken8? doesn't show up in C menu
0DE5|HaveCheat0_Credits      |00|0|       1|       0|       0|       0|       0|       0|       0|Display Credits
0DE6|HaveCheat3_Dino         |00|0|       1|       0|       0|       0|       0|       0|       0|Dino Language
0DE7|HaveCheat2_MusicTest    |00|0|       1|       0|       0|       0|       0|       0|       0|Music Test
0DE8|HaveCheat6              |00|0|       1|       0|       0|       0|       0|       0|       0|
0DE9|HaveCheat4              |00|0|       1|       0|       0|       0|       0|       0|       0|
0DEA|HaveCheat7              |00|0|       1|       0|       0|       0|       0|       0|       0|
0DEB|HaveCheat1_Sepia        |00|0|       1|       0|       0|       0|       0|       0|       0|Sepia Mode
0DEC|HaveCheat5              |00|0|       1|       0|       0|       0|       0|       0|       0|
0DED|HaveCheat8              |00|0|       1|       0|       0|       0|       0|       0|       0|
0EB0|BoughtBadGuyAlert       |00|0|       1|       0|       0|       0|       0|       0|       0|unused shop item
0EB1|HaveMagic               |00|0|       1|       0|       1|       1|       1|       1|       1|
0EB2|HaveBafomdadHolder      |00|0|       1|       0|       0|       0|       0|       0|       1|
0EB5|CantUseFlute            |00|0|       1|       0|       1|       0|       1|       1|       1|
0F10|MapBits                 |00|0|       1|       0|       1|       1|       1|       1|       1|
0F34|UsedCheatToken0         |00|0|       1|       0|       0|       0|       0|       0|       0|Display Credits
0F35|UsedCheatToken3         |00|0|       1|       0|       0|       0|       0|       0|       0|Dino Language
0F36|UsedCheatToken2         |00|0|       1|       0|       0|       0|       0|       0|       0|Music Test
0F37|UsedCheatToken6         |00|0|       1|       0|       0|       0|       0|       0|       0|
0F38|UsedCheatToken4         |00|0|       1|       0|       0|       0|       0|       0|       0|
0F39|UsedCheatToken7         |00|0|       1|       0|       0|       0|       0|       0|       0|
0F3A|UsedCheatToken1         |00|0|       1|       0|       0|       0|       0|       0|       0|Sepia Mode
0F3B|UsedCheatToken5         |00|0|       1|       0|       0|       0|       0|       0|       0|

# Table 3
Bit#|Name                    |??|?|MaxValue|NewGame |Chapter2|Chapter3|Chapter4|Chapter5|EndGame |Note
----|------------------------|--|-|--------|--------|--------|--------|--------|--------|--------|----
02BA|Envfx02BA               |00|0|      FF|       0|       C|       3|       F|       0|       5|related to player envfx
03B0|Envfx03B0               |00|0|       1|       0|       0|       1|       0|       0|       1|related to envfx
0966|CantUseDinosaurHorn     |00|0|       1|       0|       0|       0|       0|       0|       0|
0968|CantFeedTricky          |00|0|       1|       0|       0|       0|       0|       0|       0|
0D00|NoBallsAllowed          |00|0|       1|       0|       0|       0|       0|       0|       0|Disables/despawns Tricky's ball
