# MODANIM.TAB (global)
This file contains one `u32` per model, indexed by model ID.
* Krystal: 0x1E60
* Fox: 0x0000 or 0x06B4 (XXX which?)

When the game reads this file it reads 0x10 bytes at a time, but this is just working around the fact that the DVD subsystem doesn't allow smaller reads.


# AMAP.TAB (global)
This file contains 4 bytes per model, indexed by model ID.
* Krystal: 18 19 1A 1B
* Fox: 04 05 06 07

The whole file is strings of incrementing bytes like this. For the most part it repeats 0x00 to 0x23 followed by four 0x00.

Presumably this maps model IDs to some type of animation ID.
