Models are comprised of several structures. The game also calls them characters.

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
000058|HitSphere*        |hitspheres        |sometimes wrongly called hitboxes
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
0000f7|u8                |nHitSpheres       |
0000f8|u8                |nShaders          |
0000f9|u8                |nPtrsDC           |related to fuzz?
0000fa|u8                |nTexMtxs          |
0000fb|u8                |?                 |

The texture IDs are not translated by TEXTABLE.bin, and are always treated as indices into TEX1. A moodel can have a maximum of 64 textures.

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


## HitSphere
Offset|Type   |Name  |Description
------|-------|------|-----------
000000|short  |bone  |Bone index to place this sphere at
000000|short  |?     |Always 0?
000004|float  |radius|Sphere radius
000008|vec3f  |pos   |Position offset from bone
000014|short  |?     |Always 0?
000016|s8     |?     |Always equals the sphere's index in the list?
000017|s8     |?     |Same as 0x16?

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
000018|u32     |?             |always 07 00 00 00 (N64 RSP segment leftover?)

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
    * 1 bit (ONLY PRESENT IF NORMALS ARE USED): Normal size (8/16 bits)
    * 1 bit (ONLY PRESENT IF COLORS ARE USED): COL0 size (8/16 bits)
    * 1 bit: TEXn size (8/16 bits; single bit for all n=0 to 7)
        * This is not necessarily related to TEX0.bin/TEX1.bin. The GameCube allows up to 8 textures to be loaded in cache at once; eg one for color, one for bump map, one for lighting...
    * Character models use VAT 5; map blocks use VAT 6.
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
000000|s8     |parent|Parent bone index, -1 = none
000001|byte[3]|idx   |Matrix idxs to write? High bit is a flag
000004|vec3f  |head  |aka translation
000010|vec3f  |tail  |aka bindTranslation

The tail doesn't appear to have any function in-game.

For example, the bones of the Krystal model:
nr      |pt|01|02|03|head                      |tail                      |Note
--------|--|--|--|--|--------------------------|--------------------------|----
00      |FF|80|00|00| +0.0000 +19.6406  -0.0849| +0.0000 +19.6406  -0.0849|root
├01     |00|01|01|01| +0.0000  +2.0095  -0.0198| +0.0000 +21.6501  -0.1048|spine lower
│└02    |01|02|02|02| +0.0000  +2.2367  -0.2165| +0.0000 +23.8868  -0.3213|spine middle
│ ├03   |02|03|03|03| -3.3808  +2.0499  +1.0357| -3.3808 +25.9367  +0.7145|L clavicle
│ │└04  |03|04|04|04| -3.9540  -0.0885  +0.0550| -7.3348 +25.8482  +0.7694|L upper arm
│ │ └05 |04|05|05|05| -4.7680  +0.0295  +0.0550|-12.1028 +25.8777  +0.8244|L lower arm
│ │  ├06|05|06|06|06| -1.8866  -0.1180  -0.0402|-13.9893 +25.7597  +0.7842|L hand
│ │  ├07|05|07|07|07| -0.7227  -0.4200  -0.8433|-12.8255 +25.4577  -0.0189|L thumb
│ │  └08|05|08|08|08| -1.6234  -0.4706  -0.1325|-13.7262 +25.4071  +0.6919|L fingers
│ ├09   |02|09|09|09| +3.3808  +2.0499  +1.0357| +3.3808 +25.9367  +0.7145|R clavicle
│ │└0A  |09|0A|0A|0A| +3.9540  -0.0885  +0.0550| +7.3348 +25.8482  +0.7694|R upper arm
│ │ └0B |0A|0B|0B|0B| +4.7680  +0.0295  +0.0550|+12.1028 +25.8777  +0.8244|R lower arm
│ │  ├0C|0B|0C|0C|0C| +1.8449  -0.1181  -0.1037|+13.9477 +25.7596  +0.7207|R hand
│ │  ├0D|0B|0D|0D|0D| +0.8627  -0.4143  -0.9076|+12.9654 +25.4634  -0.0832|R thumb
│ │  └0E|0B|0E|0E|0E| +1.7885  -0.4494  -0.1530|+13.8913 +25.4283  +0.6714|R fingers
│ ├0F   |02|0F|0F|0F| +0.0000  +3.7506  +1.0553| +0.0000 +27.6374  +0.7340|spine upper
│ │└10  |0F|10|10|10| +0.0000  +1.1586  -0.2619| +0.0000 +28.7960  +0.4721|neck
│ │ ├11 |10|11|11|11| -0.0000  +0.5997  -3.4703| -0.0000 +29.3956  -2.9982|jaw
│ │ ├12 |10|12|12|12| -3.0284  +5.2904  +0.2657| -3.0284 +34.0863  +0.7378|L ear
│ │ └13 |10|13|13|13| +2.9654  +5.3219  +0.2657| +2.9654 +34.1179  +0.7378|R ear
│ └14   |02|14|14|14| +0.0000  +0.5912  -1.2251| +0.0000 +24.4779  -1.5463|breasts
├15     |00|95|15|15| +1.7501  -1.3009  +0.0849| +1.7501 +18.3397  +0.0000|R hip
│└16    |15|96|16|16| +0.1537  -7.8522  -0.3766| +1.9038 +10.4875  -0.3766|R upper leg
│ └17   |16|97|17|17| -0.0054  -8.2982  +1.5920| +1.8984  +2.1893  +1.2155|R lower leg
│  └18  |17|98|18|18| +0.0326  -1.3988  -2.3927| +1.9310  +0.7905  -1.1772|R foot
├19     |00|99|19|19| -1.7050  -1.3009  +0.0849| -1.7050 +18.3397  +0.0000|L hip
│└1A    |19|9A|1A|1A| -0.1107  -7.8507  -0.3851| -1.8158 +10.4890  -0.3851|L upper leg
│ └1B   |1A|9B|1B|1B| -0.0469  -8.2880  +1.6107| -1.8627  +2.2010  +1.2256|L lower leg
│  └1C  |1B|9C|1C|1C| -0.0004  -1.4182  -2.4007| -1.8630  +0.7828  -1.1751|L foot
├1D     |00|9D|1D|1D| +0.0000  +0.0467  +2.8864| +0.0000 +19.6873  +2.8015|tail 1 (base)
│└1E    |1D|9E|1E|1E| +0.0000  +0.1697  +3.0110| +0.0000 +19.8569  +5.8125|tail 2
│ └1F   |1E|9F|1F|1F| +0.0000  -0.2437  +3.5427| +0.0000 +19.6132  +9.3552|tail 3
│  └20  |1F|A0|20|20| +0.0000  -0.0470  +3.2567| +0.0000 +19.5663 +12.6119|tail 4
│   └21 |20|A1|21|21| +0.0000  -0.1453  +2.4147| +0.0000 +19.4209 +15.0265|tail 5 (tip)
├22     |00|A2|22|22| +0.0000  +0.1969  -2.1053| +0.0000 +19.8375  -2.1902|loincloth front
└23     |00|A3|23|23| +0.0000  -0.8256  +3.1312| +0.0000 +18.8150  +3.0463|loincloth rear

Fox's model has the same structure, with the loincloth bones either unused or fine-tuning the torso animation, and the breast bone fine-tuning chest motion. (TODO: investigate)
