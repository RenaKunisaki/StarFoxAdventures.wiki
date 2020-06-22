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
Bit#|Name                   |??|?|MaxValue|NewGame |Chapter2|Chapter3|Chapter4|Chapter5|EndGame |Note
----|-----------------------|--|-|--------|--------|--------|--------|--------|--------|--------|----
0000|HaveCallTricky         |00|0|       1|       1|       0|       0|       0|       0|       0|why in temporary table?
0001|HaveTrickyFind         |00|0|       1|       0|       0|       0|       0|       0|       0|
0003|HaveTrickyStay         |00|0|       1|       0|       0|       0|       0|       0|       0|
0004|HaveTrickyFlame        |00|0|       1|       0|       0|       0|       0|       0|       0|
0018|ClimbOnSnowHorn        |00|0|       1|       0|       0|       0|       0|       0|       0|climbing onto SnowHorn (will warp you to nearby one)
0019|ClimbOffSnowHorn       |00|0|       1|       0|       0|       0|       0|       0|       0|
0095|Always1                |00|0|       1|       0|       0|       0|       0|       0|       0|used for always-available shop items
0096|Always0                |00|0|       1|       0|       0|       0|       0|       0|       0|used for never-available (unused) shop items
03E3|SnowHorn03E3           |00|0|       1|       0|       0|       0|       0|       0|       0|related to riding SnowHorn
04E3|TrickyTalk             |00|0|      FF|       0|      FF|      FF|      FF|      FF|       0|if < FF, can talk to Tricky, but he won't say anything
058D|NoMapData              |00|0|       1|       0|       0|       0|       0|       0|       0|Force No Map Data
05BA|SnowHown05BA           |00|0|       1|       0|       0|       0|       0|       0|       0|related to riding SnowHorn
05BB|SnowHown05BB           |00|0|       1|       0|       0|       0|       0|       0|       0|related to riding SnowHorn
091E|WarpRelated091E        |00|0|       1|       0|       0|       0|       0|       0|       0|related to warp pads
09D5|IncomingCommunication  |00|0|       1|       0|       0|       0|       0|       0|       0|Slippy calling you
0C30|PlayerIsDisguised      |00|0|       1|       0|       0|       0|       0|       0|       0|
0EFB|WarpRelated0EFB        |00|0|       1|       0|       0|       0|       0|       0|       0|related to warp pads
0EFE|ShopRelated0EFE        |00|0|       1|       0|       0|       0|       0|       0|       0|related to shopkeeper
0F3C|                       |00|0|       1|       1|       0|       0|       0|       0|       0|should be Enabled? cheat 8, but that doesn't exist?

# Table 1
Bit#|Name                   |??|?|MaxValue|NewGame |Chapter2|Chapter3|Chapter4|Chapter5|EndGame |Note
----|-----------------------|--|-|--------|--------|--------|--------|--------|--------|--------|----
0005|HaveTrickysBall        |00|0|       1|       0|       0|       0|       0|       1|       1|separate from BoughtTrickysBall
0075|HaveStaff              |00|0|       1|       0|       1|       1|       1|       1|       1|
0970|SavedWithOneLessHealth |00|0|       1|       0|       0|       0|       0|       0|       0|game saved with one less health - no idea why this exists

# Table 2
Bit#|Name                   |??|?|MaxValue|NewGame |Chapter2|Chapter3|Chapter4|Chapter5|EndGame |Note
----|-----------------------|--|-|--------|--------|--------|--------|--------|--------|--------|----
0025|BoughtTrickysBall      |00|0|       1|       0|       0|       0|       0|       0|       1|separate from HaveTrickysBall
002D|HaveFireballSpell      |0B|1|       1|       0|       1|       1|       1|       1|       1|
0040|HaveSharpClawDisguise  |00|0|       1|       0|       0|       1|       1|       1|       1|
00C1|NumTrickyFoods         |00|0|       F|       0|       9|       B|       B|       F|       F|Number of Tricky foods (GrubTub Fungus)
0107|HaveGroundQuake        |40|1|       1|       0|       0|       1|       1|       1|       1|
0123|HaveFireSpellStone0123 |35|1|       1|       0|       1|       0|       0|       0|       0|XXX which stone?
013D|NumFireflies           |00|0|      1F|       0|       4|       6|       6|       6|       7|
013E|HaveFireflyLantern     |1D|1|       1|       0|       1|       1|       1|       1|       1|
0186|LoadTrickyBadge        |00|0|       1|       0|       0|       0|       0|       0|       1|
018B|StaffRelated018B       |0A|1|       1|       0|       1|       1|       1|       1|       1|
01A2|BoughtSnowHornArtifact |85|1|       1|       0|       0|       0|       0|       1|       1|
01B8|MapId01B8              |00|0|      FF|       0|      5F|      10|      15|      15|      35|destination map ID of some warp
01BE|MoneyGiveScarabs       |00|0|      FF|       0|      2C|       B|      13|      14|      22|Money (in Give Scarabs option)
01EE|HaveDinosaurHorn       |2C|1|       1|       0|       1|       1|       1|       1|       1|
02E8|HaveWaterSpellStone02E8|5C|1|       1|       0|       0|       1|       0|       0|       0|XXX which stone?
03F5|NumFuelCells           |00|0|      FF|       0|       1|       0|       0|       A|      18|
03F9|WorldMapDarkIce        |24|1|       1|       0|       1|       1|       1|       1|       1|unlocked DarkIce Mines on world map
03FA|WorldMapCloudFort      |4F|1|       1|       0|       0|       1|       1|       1|       1|unlocked CloudRunner Fortress on world map
03FB|WorldMapWallCity       |73|1|       1|       0|       0|       0|       1|       1|       1|unlocked Walled City on world map
03FC|WorldMapDragRock       |8C|1|       1|       0|       0|       0|       0|       1|       1|unlocked Dragon Rock on world map
04E4|CanUseTricky           |00|0|       1|       0|       1|       1|       1|       1|       0|can use Tricky commands
059D|HaveVolcanoMap         |00|0|       1|       0|       0|       0|       0|       0|       1|Have Volcano Force Point Map
059E|HaveDarkIceMap         |00|0|       1|       0|       0|       0|       0|       0|       1|Have DarkIce Mines Map
05A0|HaveSnowWastesMap      |00|0|       1|       0|       0|       0|       0|       0|       1|Have SnowHorn Wastes Map
05A1|HaveCloudFortMap       |00|0|       1|       0|       0|       0|       0|       0|       1|Have CloudRunner Fortress Map
05A2|HaveLightFootMap       |00|0|       1|       0|       0|       0|       0|       0|       1|Have LightFoot Village Map
05A3|HaveHollowMap          |00|0|       1|       0|       0|       0|       0|       0|       1|Have ThornTail Hollow Map
05BD|HaveOpenPortal         |00|0|       1|       0|       0|       0|       1|       1|       1|
05CE|HaveIceBlast           |3A|1|       1|       0|       0|       1|       1|       1|       1|
05D6|NumFirefliesNotShown   |00|0|      1F|       0|       4|       6|       6|       6|       7|
066C|NumBombSpores          |00|0|       7|       0|       0|       3|       2|       4|       3|
07DD|HaveDragRockMap        |00|0|       1|       0|       0|       0|       0|       0|       1|
07E5|HaveKrazoaMap          |00|0|       1|       0|       0|       0|       0|       0|       1|
07E9|HaveOceanMap           |00|0|       1|       0|       0|       0|       0|       0|       1|Have Ocean Force Point Map
082E|HaveWallCityMap        |00|0|       1|       0|       0|       0|       0|       0|       1|
082F|HaveCapeClawMap        |00|0|       1|       0|       0|       0|       0|       0|       1|
0835|HaveMoonPassMap        |00|0|       1|       0|       0|       0|       0|       0|       1|
083B|HaveFireSpellStone083B |7D|1|       1|       0|       0|       0|       1|       0|       0|XXX which stone?
083C|HaveWaterSpellStone083C|9D|1|       1|       0|       0|       0|       0|       1|       0|XXX which stone?
086A|NumMoonSeeds           |00|0|       7|       0|       0|       1|       1|       0|       7|
090D|HaveStaffGem           |00|0|       1|       0|       1|       1|       1|       1|       1|Have collected a Staff Energy Gem (if 0, explain it when you collect one)
0912|WarpRelated0912        |00|0|       1|       0|       1|       1|       1|       1|       1|related to warp pads
0919|Have50ScarabBag        |00|0|       1|       0|       1|       1|       1|       1|       1|
091A|Have100ScarabBag       |00|0|       1|       0|       0|       1|       1|       1|       1|
091B|Have200ScarabBag       |00|0|       1|       0|       0|       0|       0|       1|       1|
0953|HaveFlute              |00|0|       1|       0|       0|       1|       1|       1|       1|
0957|HaveStaffBooster       |1C|1|       1|       0|       1|       1|       1|       1|       1|
0958|HaveLaserSpell         |00|0|       1|       0|       0|       0|       0|       0|       0|Have Rapid Fire Laser Spell (unused)
0960|StaffRelated0960       |00|0|       1|       0|       1|       1|       1|       1|       1|
0961|StaffRelated0961       |00|0|       1|       0|       0|       0|       0|       0|       0|
0964|StaffRelated0964       |00|0|       1|       0|       1|       1|       1|       1|       1|
0965|StaffRelated0965       |00|0|       1|       0|       1|       0|       0|       0|       0|
0967|HaveNoFireflies        |00|0|       1|       1|       0|       0|       0|       0|       0|set at start of new game
0969|StaffRelated0969       |00|0|       1|       0|       1|       0|       0|       0|       0|
096B|StaffRelated096B       |00|0|       1|       0|       1|       0|       0|       0|       0|
0986|StaffRelated0986       |00|0|       1|       0|       1|       0|       0|       0|       0|
0A63|WorldMapDinoPlanet     |00|0|       1|       0|       1|       1|       1|       1|       1|unlocked Dinosaur Planet on world map (automatically set when loading the world map)
0B98|ShowBombCounter        |00|0|       1|       0|       1|       1|       1|       1|       1|on HUD
0B99|ShowTrickyFoodCounter  |00|0|       1|       0|       1|       1|       1|       1|       1|
0B9A|ShowFireflyCounter     |00|0|       1|       0|       1|       1|       1|       1|       1|
0B9B|ShowMoonSeedCounter    |00|0|       1|       0|       0|       1|       1|       1|       1|
0B9C|ShowScarabCounter      |00|0|       1|       0|       1|       1|       1|       1|       1|
0C11|HaveTricky             |00|0|       1|       0|       0|       0|       0|       0|       0|
0C55|HaveSuperQuake         |78|1|       1|       0|       0|       0|       1|       1|       1|
0C64|HaveViewfinder         |A5|1|       1|       0|       0|       0|       1|       1|       1|aka High-Defnition Display Device or Zoom Goggles
0C7C|BoughtRockCandy        |00|0|       1|       0|       1|       1|       1|       1|       1|
0C8B|LinkETunnelOpen        |00|0|       1|       0|       0|       1|       1|       1|       1|broke open wind tunnel in LinkE
0C8D|HavePDA                |00|0|       1|       0|       1|       1|       1|       1|       1|
0D97|ShowFuelCellCounter    |00|0|       1|       0|       1|       1|       1|       1|       1|on HUD
0DDC|CheatToken0            |00|0|       1|       0|       0|       0|       0|       0|       1|XXX what exactly are these? collected?
0DDD|CheatToken3            |00|0|       1|       0|       0|       0|       0|       0|       1|
0DDE|CheatToken2            |00|0|       1|       0|       0|       0|       0|       0|       0|
0DDF|CheatToken6            |00|0|       1|       0|       0|       0|       0|       0|       0|
0DE0|CheatToken4            |00|0|       1|       0|       0|       0|       0|       0|       1|
0DE1|CheatToken7            |00|0|       1|       0|       0|       0|       0|       0|       1|
0DE2|CheatToken1            |00|0|       1|       0|       0|       0|       0|       0|       0|
0DE3|CheatToken5            |00|0|       1|       0|       0|       0|       0|       0|       1|
0DE4|CheatToken8            |00|0|       1|       0|       0|       0|       0|       0|       0|
0DE5|HaveCheat0_Credits     |00|0|       1|       0|       0|       0|       0|       0|       0|Display Credits
0DE6|HaveCheat3_Dino        |00|0|       1|       0|       0|       0|       0|       0|       0|Dino Language
0DE7|HaveCheat2_MusicTest   |00|0|       1|       0|       0|       0|       0|       0|       0|Music Test
0DE8|HaveCheat6             |00|0|       1|       0|       0|       0|       0|       0|       0|
0DE9|HaveCheat4             |00|0|       1|       0|       0|       0|       0|       0|       0|
0DEA|HaveCheat7             |00|0|       1|       0|       0|       0|       0|       0|       0|
0DEB|HaveCheat1_Sepia       |00|0|       1|       0|       0|       0|       0|       0|       0|Sepia Mode
0DEC|HaveCheat5             |00|0|       1|       0|       0|       0|       0|       0|       0|
0DED|HaveCheat8             |00|0|       1|       0|       0|       0|       0|       0|       0|
0EB0|BoughtBadGuyAlert      |00|0|       1|       0|       0|       0|       0|       0|       0|unused shop item
0EB1|HaveMagic              |00|0|       1|       0|       1|       1|       1|       1|       1|
0EB2|HaveBafomdadHolder     |00|0|       1|       0|       0|       0|       0|       0|       1|
0F10|MapBits                |00|0|       1|       0|       1|       1|       1|       1|       1|
0F34|Cheat0                 |00|0|       1|       0|       0|       0|       0|       0|       0|Enabled? cheat 0 (Display Credits)
0F35|Cheat3                 |00|0|       1|       0|       0|       0|       0|       0|       0|Enabled? cheat 3 (Dino Language)
0F36|Cheat2                 |00|0|       1|       0|       0|       0|       0|       0|       0|Enabled? cheat 2 (Music Test)
0F37|Cheat6                 |00|0|       1|       0|       0|       0|       0|       0|       0|Enabled? cheat 6
0F38|Cheat4                 |00|0|       1|       0|       0|       0|       0|       0|       0|Enabled? cheat 4
0F39|Cheat7                 |00|0|       1|       0|       0|       0|       0|       0|       0|Enabled? cheat 7
0F3A|Cheat1                 |00|0|       1|       0|       0|       0|       0|       0|       0|Enabled? cheat 1 (Sepia Mode)
0F3B|Cheat5                 |00|0|       1|       0|       0|       0|       0|       0|       0|Enabled? cheat 5

# Table 3
Bit#|Name                   |??|?|MaxValue|NewGame |Chapter2|Chapter3|Chapter4|Chapter5|EndGame |Note
----|-----------------------|--|-|--------|--------|--------|--------|--------|--------|--------|----
02BA|Envfx02BA              |00|0|      FF|       0|       C|       3|       F|       0|       5|related to player envfx
03B0|Envfx03B0              |00|0|       1|       0|       0|       1|       0|       0|       1|related to envfx
0D00|TrickyRelated0D00      |00|0|       1|       0|       0|       0|       0|       0|       0|
