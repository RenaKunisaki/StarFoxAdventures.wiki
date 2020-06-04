The GameBits system is a set of bit-packed tables that store game state information. There are four tables in total:

Tbl|Offset  |Size|Note
---|--------|----|-----
  0|803a4198|0080|temporary table
  1|00000564|0074|
  2|00000024|0144|
  3|000005D8|00AC|

Table 0 is temporary (offset is a RAM address); the other three are saved (offset is within the save file).

"Size" is number of bytes. Each "bit" (as the game calls them) is a variable number of bits wide (1 to 32) packed in the table.

The file `BITTABLE.bin` defines the location of each Bit:

Offset|Type |Description
------|-----|-----------
000000|u16  |Bit (not byte) offset into table
000002|u8   |High 2 bits: table index; low 6 bits: unknown
000003|u8   |unknown

Curiosities:
* Bits 0x95, 0x96 are forced to always be 1 and 0 respectively. Changing this doesn't seem to have a noticeable effect.
* Although there are only 0xF58 bits, the max bit ID is 0x1EA0 (which is 0xF50 * 2).
* There is a bit which tracks money, but a separate money variable is used for the actual displayed amount.
* There are two bits that track fireflies, but only one is displayed. There's also another bit that indicates having 0 fireflies.

The following lists all bits by ID.
* T: Which table the bit is in
* ?: Unknown (fields 0x03, 0x13)
* MaxValue: the largest possible value (size of this field)

The full table is too large for the wiki, so only known entries are shown. Refer to `notes/gamebits.txt` in the main repository for the full list.

Bit#|T|??|?|MaxValue|Note
----|-|--|-|--------|----
0025|2|00|0|00000001|Bought item 0x14
002D|2|0B|1|00000001|Have fireball spell
0075|1|00|0|00000001|Have staff
0095|0|00|0|00000001|Always 1 - related to texscroll2
0096|0|00|0|00000001|Always 0 - related to EggSnatcher
00C1|2|00|0|0000000F|Number of Tricky foods
0107|2|40|1|00000001|Have Ground Quake spell
0123|2|35|1|00000001|Related to HP
013D|2|00|0|0000001F|Number of fireflies
013E|2|1D|1|00000001|Bought item 0x15
0186|2|00|0|00000001|Load Tricky badge
01A2|2|85|1|00000001|Bought item 0x16
01BE|2|00|0|000000FF|Money (not shown)
02E8|2|5C|1|00000001|Related to HP
03F5|2|00|0|000000FF|Number of fuel cells
05BD|2|00|0|00000001|Have ??? spell
05CE|2|3A|1|00000001|Have Ice Blast spell
05D6|2|00|0|0000001F|Number of fireflies (not shown)
066C|2|00|0|00000007|Number of bombs
083B|2|7D|1|00000001|Related to HP
083C|2|9D|1|00000001|Related to HP
086A|2|00|0|00000007|Number of Moon Seeds
0919|2|00|0|00000001|Have 50 Scarab Bag
091A|2|00|0|00000001|Have 100 Scarab Bag
091B|2|00|0|00000001|Have 200 Scarab Bag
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
0DE5|2|00|0|00000001|Have cheat 0
0DE6|2|00|0|00000001|Have cheat 3
0DE7|2|00|0|00000001|Have cheat 2
0DE8|2|00|0|00000001|Have cheat 6
0DE9|2|00|0|00000001|Have cheat 4
0DEA|2|00|0|00000001|Have cheat 7
0DEB|2|00|0|00000001|Have cheat 1
0DEC|2|00|0|00000001|Have cheat 5
0DED|2|00|0|00000001|Have cheat 8
0EB1|2|00|0|00000001|Have magic
0EB2|2|00|0|00000001|Have Bafomdad Holder
0F10|2|00|0|00000001|Map Bits
0F34|2|00|0|00000001|Have cheat 0A
0F35|2|00|0|00000001|Have cheat 0D
0F36|2|00|0|00000001|Have cheat 0C
0F37|2|00|0|00000001|Have cheat 10
0F38|2|00|0|00000001|Have cheat 0E
0F39|2|00|0|00000001|Have cheat 11
0F3A|2|00|0|00000001|Have cheat 0B
0F3B|2|00|0|00000001|Have cheat 0F
