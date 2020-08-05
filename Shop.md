The ThornTail Shop has several items for sale, including a few unused ones and many deleted entries.

* No: List index
* P$: Normal price
* D1, D2, D3: Discounted price
* aval: [GameBit](GameBits) that must be set for the item to be available
    * 0x0095 is always set; 0x0096 is never set.
* bght: GameBit that tells whether you've already bought the item. This is 0xFFFF for consumable items that can be bought more than once.
* text: Which text shows when you stand near the item. Add 0x2710 to get the [GameText](Gametext) ID.

No|P$ |D1 |D2 |D3 |aval|bght|text|item
--|---|---|---|---|----|----|----|----
00|  3|  2|  2|  3|0095|ffff|003f|DumbleDang Pod (1/2 heart)
01| 10|  7|  8| 10|0095|ffff|0040|4x DumbleDang Pod (2 hearts)
02|  6|  4|  5|  6|0095|ffff|0041|PukPuk Egg (1 heart)
03| 15| 10| 12| 15|0095|ffff|0042|7x PukPuk Eggs (7 hearts)
04|  5|  3|  4|  5|0095|ffff|0043|Bomb Spore
05| 30| 25| 27| 30|0095|ffff|0044|Moon Seed
06| 12| 11| 11| 12|0095|ffff|0045|GrubTub Fungus
07| 10|  7|  8| 10|0095|ffff|0046|Firefly
08| 10|  7|  8| 10|0095|ffff|0047|Fuel Cell
09|  0|  0|  0|  0|ffff|ffff|ffff|
0A|  0|  0|  0|  0|ffff|ffff|ffff|
0B|  0|  0|  0|  0|ffff|ffff|ffff|
0C|  0|  0|  0|  0|ffff|ffff|ffff|
0D|  0|  0|  0|  0|ffff|ffff|ffff|
0E|  0|  0|  0|  0|ffff|ffff|ffff|
0F|  0|  0|  0|  0|ffff|ffff|ffff|
10|  0|  0|  0|  0|ffff|ffff|ffff|
11|  0|  0|  0|  0|ffff|ffff|ffff|
12|  0|  0|  0|  0|ffff|ffff|ffff|
13|  0|  0|  0|  0|ffff|ffff|ffff|
14| 15| 10| 12| 15|0095|0025|0053|Tricky's Ball
15| 20| 15| 18| 20|0095|013e|0048|Firefly Lantern
16|130|110|120|130|0095|01a2|0049|SnowHorn Artifact
17| 20| 15| 17| 20|0095|0eb2|004b|Bafomdad Holder
18| 50| 45| 47| 50|0096|0eb0|004c|Bad Guy Alert (unused)
19| 10|  8|  9| 10|0095|0c7c|0052|Rock Candy
1A| 22| 18| 20| 22|0095|0c8d|004c|PDA (unused)
1B| 20| 17| 18| 20|0095|0c64|000f|Viewfinder
1C|  0|  0|  0|  0|ffff|ffff|ffff|
1D|  0|  0|  0|  0|ffff|ffff|ffff|
1E|  0|  0|  0|  0|ffff|ffff|ffff|
1F|  0|  0|  0|  0|ffff|ffff|ffff|
20|  0|  0|  0|  0|ffff|ffff|ffff|
21|  0|  0|  0|  0|ffff|ffff|ffff|
22|  0|  0|  0|  0|ffff|ffff|ffff|
23|  0|  0|  0|  0|ffff|ffff|ffff|
24|  0|  0|  0|  0|ffff|ffff|ffff|
25|  0|  0|  0|  0|ffff|ffff|ffff|
26|  0|  0|  0|  0|ffff|ffff|ffff|
27|  0|  0|  0|  0|ffff|ffff|ffff|
28|  5|  3|  4|  5|0095|059e|004d|DarkIce Mines Map
29|  5|  3|  4|  5|0095|082f|004e|Cape Claw Map
2A|  5|  3|  4|  5|0095|05a3|0050|ThornTail Hollow Map
2B|  5|  3|  4|  5|0095|0835|004f|Moon Pass Map
2C|  5|  3|  4|  5|0095|082e|0051|Walled City Map
2D|  5|  3|  4|  5|0095|05a1|0054|CloudRunner Fortress Map
2E|  5|  3|  4|  5|0095|05a2|0055|LightFoot Village Map
2F|  5|  3|  4|  5|0095|07dd|013b|Dragon Rock Map
30|  5|  3|  4|  5|0095|07e5|013c|Krazoa Palace Map
31| 10|  7|  8| 10|0095|07e9|013d|Ocean Force Point Map
32|  5|  3|  4|  5|0095|05a0|013e|SnowHorn Wastes Map
33| 10|  7|  8| 10|0095|059d|013f|Volcano Force Point Map
34|  0|  0|  0|  0|ffff|ffff|ffff|
35|  0|  0|  0|  0|ffff|ffff|ffff|
36|  0|  0|  0|  0|ffff|ffff|ffff|
37|  0|  0|  0|  0|ffff|ffff|ffff|
38|  0|  0|  0|  0|ffff|ffff|ffff|
39|  0|  0|  0|  0|ffff|ffff|ffff|
3A|  0|  0|  0|  0|ffff|ffff|ffff|
3B|  0|  0|  0|  0|ffff|ffff|ffff|

# Discounts

When you enter the shop, the ShopKeeper decides on a minimum price for each item by randomly choosing either D1, D2 or D3 (which is always the same as the normal price).

# Unused Items

* Item 0x18 is labelled "Bad Guy Alert", and is set to never be available (GameBit 0x0096 is always zero). A description in the unused `GAMETEXT.bin` suggests this would make the staff glow red when enemies are nearby. (The code responsible for making the staff glow does not appear to have red as one of the available colors.)
* Item 0x1A is Fox's PDA (the map/fuel cell scanner/info box on the HUD). This is set to be available if you don't have the PDA, which is normally impossible as Fox starts with it and never loses it. (This also raises the question of how you'd see the item name without it.) It has the same text ID as Bad Guy Alert.
* Even if you set the appropriate GameBits to make these items available, they're nowhere to be found inside the shop.
* The PDA does have an object, `SPPda`, but it just appears as a placeholder cube, with no interaction.
* The fuel cell is called `SPReplayDis`. Unused `GAMETEXT.bin` suggests there was once a way to replay boss fights; this could be related?
