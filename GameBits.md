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
* T: Which table the bit is in
* ?: Unknown (fields 0x03, 0x13)
* MaxValue: the largest possible value (size of this field)
* NewGame: value at the very beginning of the game
* ChapterN: value in Chapter N (from the hidden chapter select)
* EndGame: value near the very end of the game (after collecting the last spirit)
values are in hex.

The full table is too large for the wiki, so only known entries are shown. Refer to `notes/gamebits.txt` in the main repository for the full list.

Bit#|T|??|?|MaxValue|NewGame |Chapter2|Chapter3|Chapter4|Chapter5|EndGame |Name                   |Note
----|-|--|-|--------|--------|--------|--------|--------|--------|--------|-----------------------|----
0000|0|00|0|       1|       1|       0|       0|       0|       0|       0|HaveCallTricky         |strangely in temporary table
0001|0|00|0|       1|       0|       0|       0|       0|       0|       0|HaveTrickyFind         |
0003|0|00|0|       1|       0|       0|       0|       0|       0|       0|HaveTrickyStay         |
0004|0|00|0|       1|       0|       0|       0|       0|       0|       0|HaveTrickyFlame        |
0005|1|00|0|       1|       0|       0|       0|       0|       1|       1|HaveTrickysBall        |separate from BoughtTrickysBall
0018|0|00|0|       1|       0|       0|       0|       0|       0|       0|ClimbOnSnowHorn        |climbing onto SnowHorn (will warp you to nearby one)
0019|0|00|0|       1|       0|       0|       0|       0|       0|       0|ClimbOffSnowHorn       |
0025|2|00|0|       1|       0|       0|       0|       0|       0|       1|BoughtTrickysBall      |separate from HaveTrickysBall
002D|2|0B|1|       1|       0|       1|       1|       1|       1|       1|HaveFireballSpell      |
0040|2|00|0|       1|       0|       0|       1|       1|       1|       1|HaveSharpClawDisguise  |
0075|1|00|0|       1|       0|       1|       1|       1|       1|       1|HaveStaff              |
0095|0|00|0|       1|       0|       0|       0|       0|       0|       0|Always1                |used for always-available shop items
0096|0|00|0|       1|       0|       0|       0|       0|       0|       0|Always0                |used for never-available (unused) shop items
00C1|2|00|0|       F|       0|       9|       B|       B|       F|       F|NumTrickyFoods         |Number of Tricky foods (GrubTub Fungus)
0107|2|40|1|       1|       0|       0|       1|       1|       1|       1|HaveGroundQuake        |
0123|2|35|1|       1|       0|       1|       0|       0|       0|       0|HaveFireSpellStone0123 |XXX which stone?
013D|2|00|0|      1F|       0|       4|       6|       6|       6|       7|NumFireflies           |
013E|2|1D|1|       1|       0|       1|       1|       1|       1|       1|HaveFireflyLantern     |
0186|2|00|0|       1|       0|       0|       0|       0|       0|       1|LoadTrickyBadge        |
018B|2|0A|1|       1|       0|       1|       1|       1|       1|       1|StaffRelated018B       |
01A2|2|85|1|       1|       0|       0|       0|       0|       1|       1|BoughtSnowHornArtifact |
01B8|2|00|0|      FF|       0|      5F|      10|      15|      15|      35|MapId01B8              |destination map ID of some warp
01BE|2|00|0|      FF|       0|      2C|       B|      13|      14|      22|MoneyGiveScarabs       |Money (in Give Scarabs option)
01EE|2|2C|1|       1|       0|       1|       1|       1|       1|       1|HaveDinosaurHorn       |
02BA|3|00|0|      FF|       0|       C|       3|       F|       0|       5|Envfx02BA              |related to player envfx
02E8|2|5C|1|       1|       0|       0|       1|       0|       0|       0|HaveWaterSpellStone02E8|XXX which stone?
03B0|3|00|0|       1|       0|       0|       1|       0|       0|       1|Envfx03B0              |related to envfx
03E3|0|00|0|       1|       0|       0|       0|       0|       0|       0|SnowHorn03E3           |related to riding SnowHorn
03F5|2|00|0|      FF|       0|       1|       0|       0|       A|      18|NumFuelCells           |
03F9|2|24|1|       1|       0|       1|       1|       1|       1|       1|WorldMapDarkIce        |unlocked DarkIce Mines on world map
03FA|2|4F|1|       1|       0|       0|       1|       1|       1|       1|WorldMapCloudFort      |unlocked CloudRunner Fortress on world map
03FB|2|73|1|       1|       0|       0|       0|       1|       1|       1|WorldMapWallCity       |unlocked Walled City on world map
03FC|2|8C|1|       1|       0|       0|       0|       0|       1|       1|WorldMapDragRock       |unlocked Dragon Rock on world map
04E3|0|00|0|      FF|       0|      FF|      FF|      FF|      FF|       0|TrickyTalk             |if < FF, can talk to Tricky, but he won't say anything
04E4|2|00|0|       1|       0|       1|       1|       1|       1|       0|CanUseTricky           |can use Tricky commands
058D|0|00|0|       1|       0|       0|       0|       0|       0|       0|NoMapData              |Force No Map Data
059D|2|00|0|       1|       0|       0|       0|       0|       0|       1|HaveVolcanoMap         |Have Volcano Force Point Map
059E|2|00|0|       1|       0|       0|       0|       0|       0|       1|HaveDarkIceMap         |Have DarkIce Mines Map
05A0|2|00|0|       1|       0|       0|       0|       0|       0|       1|HaveSnowWastesMap      |Have SnowHorn Wastes Map
05A1|2|00|0|       1|       0|       0|       0|       0|       0|       1|HaveCloudFortMap       |Have CloudRunner Fortress Map
05A2|2|00|0|       1|       0|       0|       0|       0|       0|       1|HaveLightFootMap       |Have LightFoot Village Map
05A3|2|00|0|       1|       0|       0|       0|       0|       0|       1|HaveHollowMap          |Have ThornTail Hollow Map
05BA|0|00|0|       1|       0|       0|       0|       0|       0|       0|SnowHown05BA           |related to riding SnowHorn
05BB|0|00|0|       1|       0|       0|       0|       0|       0|       0|SnowHown05BB           |related to riding SnowHorn
05BD|2|00|0|       1|       0|       0|       0|       1|       1|       1|HaveOpenPortal         |
05CE|2|3A|1|       1|       0|       0|       1|       1|       1|       1|HaveIceBlast           |
05D6|2|00|0|      1F|       0|       4|       6|       6|       6|       7|NumFirefliesNotShown   |
066C|2|00|0|       7|       0|       0|       3|       2|       4|       3|NumBombSpores          |
07DD|2|00|0|       1|       0|       0|       0|       0|       0|       1|HaveDragRockMap        |
07E5|2|00|0|       1|       0|       0|       0|       0|       0|       1|HaveKrazoaMap          |
07E9|2|00|0|       1|       0|       0|       0|       0|       0|       1|HaveOceanMap           |Have Ocean Force Point Map
082E|2|00|0|       1|       0|       0|       0|       0|       0|       1|HaveWallCityMap        |
082F|2|00|0|       1|       0|       0|       0|       0|       0|       1|HaveCapeClawMap        |
0835|2|00|0|       1|       0|       0|       0|       0|       0|       1|HaveMoonPassMap        |
083B|2|7D|1|       1|       0|       0|       0|       1|       0|       0|HaveFireSpellStone083B |XXX which stone?
083C|2|9D|1|       1|       0|       0|       0|       0|       1|       0|HaveWaterSpellStone083C|XXX which stone?
086A|2|00|0|       7|       0|       0|       1|       1|       0|       7|NumMoonSeeds           |
090D|2|00|0|       1|       0|       1|       1|       1|       1|       1|HaveStaffGem           |Have collected a Staff Energy Gem (if 0, explain it when you collect one)
0912|2|00|0|       1|       0|       1|       1|       1|       1|       1|WarpRelated0912        |related to warp pads
0919|2|00|0|       1|       0|       1|       1|       1|       1|       1|Have50ScarabBag        |
091A|2|00|0|       1|       0|       0|       1|       1|       1|       1|Have100ScarabBag       |
091B|2|00|0|       1|       0|       0|       0|       0|       1|       1|Have200ScarabBag       |
091E|0|00|0|       1|       0|       0|       0|       0|       0|       0|WarpRelated091E        |related to warp pads
0953|2|00|0|       1|       0|       0|       1|       1|       1|       1|HaveFlute              |
0957|2|1C|1|       1|       0|       1|       1|       1|       1|       1|HaveStaffBooster       |
0958|2|00|0|       1|       0|       0|       0|       0|       0|       0|HaveLaserSpell         |Have Rapid Fire Laser Spell (unused)
0960|2|00|0|       1|       0|       1|       1|       1|       1|       1|StaffRelated0960       |
0961|2|00|0|       1|       0|       0|       0|       0|       0|       0|StaffRelated0961       |
0964|2|00|0|       1|       0|       1|       1|       1|       1|       1|StaffRelated0964       |
0965|2|00|0|       1|       0|       1|       0|       0|       0|       0|StaffRelated0965       |
0967|2|00|0|       1|       1|       0|       0|       0|       0|       0|HaveNoFireflies        |set at start of new game
0969|2|00|0|       1|       0|       1|       0|       0|       0|       0|StaffRelated0969       |
096B|2|00|0|       1|       0|       1|       0|       0|       0|       0|StaffRelated096B       |
0970|1|00|0|       1|       0|       0|       0|       0|       0|       0|SavedWithOneLessHealth |game saved with one less health - no idea why this exists
0986|2|00|0|       1|       0|       1|       0|       0|       0|       0|StaffRelated0986       |
09D5|0|00|0|       1|       0|       0|       0|       0|       0|       0|IncomingCommunication  |Slippy calling you
0A63|2|00|0|       1|       0|       1|       1|       1|       1|       1|WorldMapDinoPlanet     |unlocked Dinosaur Planet on world map (automatically set when loading the world map)
0B98|2|00|0|       1|       0|       1|       1|       1|       1|       1|ShowBombCounter        |on HUD
0B99|2|00|0|       1|       0|       1|       1|       1|       1|       1|ShowTrickyFoodCounter  |
0B9A|2|00|0|       1|       0|       1|       1|       1|       1|       1|ShowFireflyCounter     |
0B9B|2|00|0|       1|       0|       0|       1|       1|       1|       1|ShowMoonSeedCounter    |
0B9C|2|00|0|       1|       0|       1|       1|       1|       1|       1|ShowScarabCounter      |
0C11|2|00|0|       1|       0|       0|       0|       0|       0|       0|HaveTricky             |
0C30|0|00|0|       1|       0|       0|       0|       0|       0|       0|PlayerIsDisguised      |
0C55|2|78|1|       1|       0|       0|       0|       1|       1|       1|HaveSuperQuake         |
0C64|2|A5|1|       1|       0|       0|       0|       1|       1|       1|HaveViewfinder         |aka High-Defnition Display Device or Zoom Goggles
0C7C|2|00|0|       1|       0|       1|       1|       1|       1|       1|BoughtRockCandy        |
0C8B|2|00|0|       1|       0|       0|       1|       1|       1|       1|LinkETunnelOpen        |broke open wind tunnel in LinkE
0C8D|2|00|0|       1|       0|       1|       1|       1|       1|       1|HavePDA                |
0D00|3|00|0|       1|       0|       0|       0|       0|       0|       0|TrickyRelated0D00      |
0D97|2|00|0|       1|       0|       1|       1|       1|       1|       1|ShowFuelCellCounter    |on HUD
0DDC|2|00|0|       1|       0|       0|       0|       0|       0|       1|CheatToken0            |XXX what exactly are these? collected?
0DDD|2|00|0|       1|       0|       0|       0|       0|       0|       1|CheatToken3            |
0DDE|2|00|0|       1|       0|       0|       0|       0|       0|       0|CheatToken2            |
0DDF|2|00|0|       1|       0|       0|       0|       0|       0|       0|CheatToken6            |
0DE0|2|00|0|       1|       0|       0|       0|       0|       0|       1|CheatToken4            |
0DE1|2|00|0|       1|       0|       0|       0|       0|       0|       1|CheatToken7            |
0DE2|2|00|0|       1|       0|       0|       0|       0|       0|       0|CheatToken1            |
0DE3|2|00|0|       1|       0|       0|       0|       0|       0|       1|CheatToken5            |
0DE4|2|00|0|       1|       0|       0|       0|       0|       0|       0|CheatToken8            |
0DE5|2|00|0|       1|       0|       0|       0|       0|       0|       0|HaveCheat0_Credits     |Display Credits
0DE6|2|00|0|       1|       0|       0|       0|       0|       0|       0|HaveCheat3_Dino        |Dino Language
0DE7|2|00|0|       1|       0|       0|       0|       0|       0|       0|HaveCheat2_MusicTest   |Music Test
0DE8|2|00|0|       1|       0|       0|       0|       0|       0|       0|HaveCheat6             |
0DE9|2|00|0|       1|       0|       0|       0|       0|       0|       0|HaveCheat4             |
0DEA|2|00|0|       1|       0|       0|       0|       0|       0|       0|HaveCheat7             |
0DEB|2|00|0|       1|       0|       0|       0|       0|       0|       0|HaveCheat1_Sepia       |Sepia Mode
0DEC|2|00|0|       1|       0|       0|       0|       0|       0|       0|HaveCheat5             |
0DED|2|00|0|       1|       0|       0|       0|       0|       0|       0|HaveCheat8             |
0EB0|2|00|0|       1|       0|       0|       0|       0|       0|       0|BoughtBadGuyAlert      |unused shop item
0EB1|2|00|0|       1|       0|       1|       1|       1|       1|       1|HaveMagic              |
0EB2|2|00|0|       1|       0|       0|       0|       0|       0|       1|HaveBafomdadHolder     |
0EFB|0|00|0|       1|       0|       0|       0|       0|       0|       0|WarpRelated0EFB        |related to warp pads
0EFE|0|00|0|       1|       0|       0|       0|       0|       0|       0|ShopRelated0EFE        |related to shopkeeper
0F10|2|00|0|       1|       0|       1|       1|       1|       1|       1|MapBits                |
0F34|2|00|0|       1|       0|       0|       0|       0|       0|       0|Cheat0                 |Enabled? cheat 0 (Display Credits)
0F35|2|00|0|       1|       0|       0|       0|       0|       0|       0|Cheat3                 |Enabled? cheat 3 (Dino Language)
0F36|2|00|0|       1|       0|       0|       0|       0|       0|       0|Cheat2                 |Enabled? cheat 2 (Music Test)
0F37|2|00|0|       1|       0|       0|       0|       0|       0|       0|Cheat6                 |Enabled? cheat 6
0F38|2|00|0|       1|       0|       0|       0|       0|       0|       0|Cheat4                 |Enabled? cheat 4
0F39|2|00|0|       1|       0|       0|       0|       0|       0|       0|Cheat7                 |Enabled? cheat 7
0F3A|2|00|0|       1|       0|       0|       0|       0|       0|       0|Cheat1                 |Enabled? cheat 1 (Sepia Mode)
0F3B|2|00|0|       1|       0|       0|       0|       0|       0|       0|Cheat5                 |Enabled? cheat 5
0F3C|0|00|0|       1|       1|       0|       0|       0|       0|       0|                       |should be Enabled? cheat 8, but that doesn't exist?
