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

The full table is too large for the wiki, so only known entries are shown. Refer to `notes/gamebits.txt` in the main repository for the full list.

Bit#|T|??|?|MaxValue|Note
----|-|--|-|--------|----
0000|0|00|0|00000001|Have Call Tricky ability
0001|0|00|0|00000001|Have Tricky's Find Secret ability
0003|0|00|0|00000001|Have Tricky's Stay ability
0004|0|00|0|00000001|Have Tricky's Flame ability
0005|1|00|0|00000001|Have Tricky's Ball
0018|0|00|0|00000001|climbing onto SnowHorn (will warp you to nearby one)
0019|0|00|0|00000001|climbing off SnowHorn
0025|2|00|0|00000001|Bought Tricky's Ball
002D|2|0B|1|00000001|Have fireball spell
0040|2|00|0|00000001|Have SharpClaw Disguise
0075|1|00|0|00000001|Have staff
0095|0|00|0|00000001|Always 1
0096|0|00|0|00000001|Always 0
00C1|2|00|0|0000000F|Number of Tricky foods (GrubTub Fungus)
0107|2|40|1|00000001|Have Ground Quake spell
0123|2|35|1|00000001|Related to HP
013D|2|00|0|0000001F|Number of fireflies
013E|2|1D|1|00000001|Have firefly lantern
0186|2|00|0|00000001|Load Tricky badge
018B|2|0A|1|00000001|related to staff
01A2|2|85|1|00000001|Bought SnowHorn Artifact
01B8|2|00|0|000000FF|destination map ID of some warp
01BE|2|00|0|000000FF|Money (in Give Scarabs option)
01EE|2|2C|1|00000001|Have Horn
02E8|2|5C|1|00000001|Related to HP
03E3|0|00|0|00000001|related to riding SnowHorn
03F5|2|00|0|000000FF|Number of fuel cells
04E4|2|00|0|00000001|can use Tricky commands
059D|2|00|0|00000001|Have Volcano Force Point Map
059E|2|00|0|00000001|Have DarkIce Mines Map
05A0|2|00|0|00000001|Have SnowHorn Wastes Map
05A1|2|00|0|00000001|Have CloudRunner Fortress Map
05A2|2|00|0|00000001|Have LightFoot Village Map
05A3|2|00|0|00000001|Have ThornTail Hollow Map
05BA|0|00|0|00000001|related to riding SnowHorn
05BB|0|00|0|00000001|related to riding SnowHorn
05BD|2|00|0|00000001|Have Open Portal spell
05CE|2|3A|1|00000001|Have Ice Blast spell
05D6|2|00|0|0000001F|Number of fireflies (not shown)
066C|2|00|0|00000007|Number of Bomb Spores
07DD|2|00|0|00000001|Have Dragon Rock Map
07E5|2|00|0|00000001|Have Krazoa Palace Map
07E9|2|00|0|00000001|Have Ocean Force Point Map
082E|2|00|0|00000001|Have Walled City Map
082F|2|00|0|00000001|Have Cape Claw Map
0835|2|00|0|00000001|Have Moon Pass Map
083B|2|7D|1|00000001|Have SpellStone (XXX which?)
083C|2|9D|1|00000001|Related to HP
086A|2|00|0|00000007|Number of Moon Seeds
090D|2|00|0|00000001|related to collecting magic
0912|2|00|0|00000001|related to warp pads
0919|2|00|0|00000001|Have 50 Scarab Bag
091A|2|00|0|00000001|Have 100 Scarab Bag
091B|2|00|0|00000001|Have 200 Scarab Bag
091E|0|00|0|00000001|related to warp pads
0953|2|00|0|00000001|Have flute
0957|2|1C|1|00000001|Have Staff Booster
0958|2|00|0|00000001|Have Rapid Fire Laser Spell (unused)
0960|2|00|0|00000001|Staff related
0961|2|00|0|00000001|Staff related
0964|2|00|0|00000001|Staff related
0965|2|00|0|00000001|Staff related
0967|2|00|0|00000001|Have no fireflies (set at start of new game)
0969|2|00|0|00000001|Staff related
096B|2|00|0|00000001|Staff related
0986|2|00|0|00000001|Staff related
0C11|2|00|0|00000001|Have Tricky
09D5|0|00|0|00000001|Incoming communication
0C30|0|00|0|00000001|Player is disguised
0C55|2|78|1|00000001|Have Super Ground Quake spell
0C64|2|A5|1|00000001|have viewfinder
0C7C|2|00|0|00000001|Bought Rock Candy
0C8B|2|00|0|00000001|broke open wind tunnel in LinkE
0C8D|2|00|0|00000001|Have PDA
0DDC|2|00|0|00000001|Cheat Token 0
0DDD|2|00|0|00000001|Cheat Token 3
0DDE|2|00|0|00000001|Cheat Token 2
0DDF|2|00|0|00000001|Cheat Token 6
0DE0|2|00|0|00000001|Cheat Token 4
0DE1|2|00|0|00000001|Cheat Token 7
0DE2|2|00|0|00000001|Cheat Token 1
0DE3|2|00|0|00000001|Cheat Token 5
0DE4|2|00|0|00000001|Cheat Token 8
0DE5|2|00|0|00000001|Have cheat 0 (Display Credits)
0DE6|2|00|0|00000001|Have cheat 3 (Dino Language)
0DE7|2|00|0|00000001|Have cheat 2 (Music Test)
0DE8|2|00|0|00000001|Have cheat 6
0DE9|2|00|0|00000001|Have cheat 4
0DEA|2|00|0|00000001|Have cheat 7
0DEB|2|00|0|00000001|Have cheat 1 (Sepia Mode)
0DEC|2|00|0|00000001|Have cheat 5
0DED|2|00|0|00000001|Have cheat 8
0EB0|2|00|0|00000001|Bought Bad Guy Alert (unused)
0EB1|2|00|0|00000001|Have magic
0EB2|2|00|0|00000001|Have Bafomdad Holder
0EFB|0|00|0|00000001|related to warp pads
0EFE|0|00|0|00000001|related to shopkeeper
0F10|2|00|0|00000001|Map Bits
0F34|2|00|0|00000001|Enabled? cheat 0 (Display Credits)
0F35|2|00|0|00000001|Enabled? cheat 3 (Dino Language)
0F36|2|00|0|00000001|Enabled? cheat 2 (Music Test)
0F37|2|00|0|00000001|Enabled? cheat 6
0F38|2|00|0|00000001|Enabled? cheat 4
0F39|2|00|0|00000001|Enabled? cheat 7
0F3A|2|00|0|00000001|Enabled? cheat 1 (Sepia Mode)
0F3B|2|00|0|00000001|Enabled? cheat 5
0F3C|0|00|0|00000001|should be Enabled? cheat 8, but that doesn't exist?
