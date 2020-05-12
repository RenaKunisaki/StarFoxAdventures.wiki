# Animation data
Each animation's data is a simple binary "script" packed into fields of various bit widths.

The first 4 bits are an opcode:
* 0: Unused, should function the same as 4
* 1: Select texture and material
    * Next 6 bits are the index (same for both texture and material)
* 2: Call display list
    * Next 8 bits are the index
* 3: Set vertex descriptors
    * 1 bit: Vertex position size (8/16 bits)
    * 1 bit: Normal size (8/16 bits)
    * 1 bit (ONLY PRESENT IF COLORS ARE USED): COL0 size (8/16 bits)
    * 1 bit: TEXn size (8/16 bits; single bit for all n=0 to 7)
* 4: renderOpMatrix
    * Next 4 bits are the number of matrices
        * The game raises an error if this is > 20, but being only 4 bits, this is impossible.
    * 8 bits per matrix: the index (`model->mtxs`)
    * each matrix is initialized in some manner that involves the camera matrix.
* 5: End of script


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
