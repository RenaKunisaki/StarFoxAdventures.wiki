Models are comprised of several structures.

# Wrapper
The first 4 bytes of the model data tell what format it's wrapped in:

* 0x5A4C4200: [ZLB archive](Formats#zlb)
* 0xFACEFEED: [FACEFEED header](Formats#facefeed)
* 0xE0E0E0E0: Uncompressed
    * Following is size, offset. XXX how to interpret?

The contents within the wrapper are the same for all three types.


# Common Structures
* Quaternion: float x, y, z, w
* vec2s: s16 x, y
* vec3f: float x, y, z
* vec3s: s16 x, y, z


# Header
Many fields are an offset into the model data which gets converted to a pointer on load.

Offset|Type              |Name              |Note
------|------------------|------------------|----
000000|u8                |refCount          |0 in file, set on load
000001|?                 |?                 |
000002|ModelDataFlags2   |flags             |
000004|u16               |modelId           |set on load
000006|?                 |?                 |
000008|dword		     |?                 |
00000c|u32               |fileSize          |size of this file
000010|?                 |?                 |		
000018|u16               |flags18           |
00001a|u16               |?                 |
00001c|u32               |extraAmapSize     |
000020|u32*              |textures          |-> texture IDs that get turned into pointers on load
000024|ModelDataFlags24  |flags_0x24        |
000025|byte		         |?                 |relates to lighting
000026|?                 |?                 |		
000028|vec3s*            |vtxs              |used by models whose flag_60 is set
00002c|vec3s*            |normals           |
000030|u16*              |colors            |presumably 16bpp
000034|vec2s*            |texCoords         |
000038|Shader*           |shaders           |aka materials
00003c|Bone*             |bones             |
000040|Quaternion*       |boneQuats         |
000044|u32[3]		     |?                 |
000050|u32               |?                 |
000054|ModelVtxGroup*    |vtxGroups         |
000058|HitboxStruct*     |hitboxes          |
00005c|?                 |?                 |
000064|pointer           |pAltIndBuf        |
000068|pointer           |pAnimBuf          |
00006c|short*            |pModAnim          |0 in file; -> animation tables
000070|ushort[8]         |animIdxs          |related to animation - FFxx disables walk anim; last crashes if >7FFF
000080|u32               |amapTabEntry      |
000084|ushort		     |?                 |
000086|?                 |?                 |
000087|?                 |?                 |
000088|astruct_54        |?                 |posFineSkinningConfig (vtxs)
000098|?                 |?                 |
0000a4|ObjInstance*      |obj               |posFineSkinningPieces; field_88.nVtxs = how many
0000a8|pointer		     |?                 |posFineSkinningWeights
0000ac|?                 |?                 |nrmFineSkinningConfig
0000ae|word              |?                 |maybe #normals
0000b0|?                 |?                 |
0000b8|dword		     |?                 |
0000bc|?                 |?                 |
0000c8|pointer           |bCopyNormalsOnLoad|-> sth 0x4 bytes; related to normals/textures; field AE = how many
0000cc|pointer		     |?                 |
0000d0|DisplayListPtr*   |dlists            |
0000d4|byte*             |renderInstrs      |bit-packed instruction code
0000d8|ushort            |nRenderInstrs     |# bytes
0000da|?                 |?                 |
0000dc|short**           |ptrs_0xdc         |relates to animations; crash if reduced; crazy if reduced by 2; actual ptrs never read!?
0000e0|short             |?                 |related to lighting, vtxs? converted to float
0000e2|ModelHeaderFlagsE2|flagsE2           |related to textures; 2=use obj->colorIdx
0000e4|short             |nVtxs             |
0000e6|short             |nNormals          |
0000e8|short             |nColors           |
0000ea|short             |nTexCoords        |
0000ec|short             |nAnimations       |0 in file???
0000ee|?                 |?                 |
0000f2|u8                |nTextures         |
0000f3|u8                |nBones            |# mtxs at Model->mtxs
0000f4|u8                |nVtxGroups        |added to field nBones if that isn't zero
0000f5|u8                |nDlists           |
0000f6|u8                |?                 |
0000f7|u8                |nHitBoxes         |
0000f8|u8                |nShaders          |
0000f9|u8                |nPtrsDC           |related to fuzz?
0000fa|u8                |nTexMtxs          |
0000fb|u8                |?                 |

## ModelDataFlags2
Bit flags (u16):
Val |Description
----|-----------
0002|No animations
0010|On load, make a copy of the vertices and use that
0040|Use local MODANIM.TAB
0400|No depth testing
2000|Enable alpha Z update
8000|Changes how some pointers are interpreted

## ModelDataFlags24
Bit flags (u8):
Val |Description
----|-----------
  02|makes everything very bright
  08|use 9 normals instead of 3


## ModelVtxGroup
Offset|Type   |Name  |Description
------|-------|------|-----------
000000|u8     |bone0 |bone index
000001|u8     |bone1 |
000002|u8     |weight|used as low byte of a float? bone1 weight is 1 - this
000003|u8     |?     |padding?
- noclip calls this CoarseBlend and says there should be two weights


## HitboxStruct
Offset|Type   |Name  |Description
------|-------|------|-----------
000000|dword  |?     |
000004|float  |?     |
000008|float  |?     |
00000c|float  |?     |
000010|float  |?     |
000014|dword  |?     |

## astruct_54
Offset|Type   |Name       |Description
------|-------|-----------|-----------
000000|?      |?          |
000002|ushort |nVtxs      |
000004|?      |?          |
00000c|int	  |vtxOffs_0xc|

## DisplayListPtr
Offset|Type    |Name          |Description
------|--------|-----------   |-----------
000000|u32     |offset        |pointer to display list
000004|u16     |size          |number of bytes
000006|vec3s[2]|bbox          |bounding box
000012|u16     |shader        |shader index
000014|u16     |?             |offset relating to shader
000016|u16     |?             |offset
000018|u32     |?             |always 07 00 00 00

* only `offset` and `size` seem to be actually used
* shader index is redundant, since render instructions select a shader
* field 0x14 is zero if the shader index is zero
* field 0x16 increases with each list
    * if shader != 0, the two offsets both increase, as if whatever data they're referring to is interleaved. no idea what or where this data is.


# Render Instructions
Each model's render data is a simple binary "script" packed into fields of various bit widths.

The first 4 bits are an opcode:
* 0: Unused, should function the same as 4
* 1: Select texture and shader
    * Next 6 bits are the index (same for both texture and shader)
* 2: Call display list
    * Next 8 bits are the index
* 3: Set vertex descriptors
    * 1 bit: Vertex position size (8/16 bits)
    * 1 bit: Normal size (8/16 bits)
    * 1 bit (ONLY PRESENT IF COLORS ARE USED): COL0 size (8/16 bits)
    * 1 bit: TEXn size (8/16 bits; single bit for all n=0 to 7)
        * This is not necessarily related to TEX0.bin/TEX1.bin. The GameCube allows up to 8 textures to be loaded in cache at once; eg one for color, one for bump map, one for lighting...
* 4: renderOpMatrix (name extracted from debug messages)
    * Next 4 bits are the number of matrices
        * The game raises an error if this is > 20, but being only 4 bits, this is impossible.
    * 8 bits per matrix: the index (`model->mtxs`)
    * each matrix is initialized in some manner that involves the camera matrix.
    * "skipped by SFA block renderer"
        * indeed, the map block renderer handles this differently. Looks like 64 bits per matrix? Needs more investigation.
* 5: End of script


# Bone

## Data structure
Offset|Type   |Name  |Description
------|-------|------|-----------
000000|s8     |parent|bone index; high bit is a flag?
000001|byte[3]|idx   |idx to write to? or just s8 bone#, 3x padding?
000004|vec3f  |head  |aka translation
000010|vec3f  |tail  |aka bindTranslation
