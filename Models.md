Models are comprised of several structures.

# Wrapper
The first 4 bytes of the model data tell what format it's wrapped in:

* 0x5A4C4200: [ZLB archive](Formats#zlb)
* 0xFACEFEED: [FACEFEED header](Formats#facefeed)
* 0xE0E0E0E0: Uncompressed
    * Following is size, offset. XXX how to interpret?

The contents within the wrapper are the same for all three types.


# Header

Offset|Type              |Name              |Note
------|------------------|------------------|----
000000|u8                |refCount          |0 in file, set on load
000001|?                 |?                 |
000002|ModelDataFlags2   |flags             |
000004|u16               |modelId           |set on load
000006|?                 |?                 |
000007|?                 |?                 |
000008|dword		     |?                 |
00000c|32                |fileSize          |size of this file
000010|?                 |?                 |		
000011|?                 |?                 |		
000012|?                 |?                 |		
000013|?                 |?                 |		
000014|?                 |?                 |		
000015|?                 |?                 |		
000016|?                 |?                 |		
000017|?                 |?                 |		
000018|u16               |flags18           |
00001a|u16               |?                 |
00001c|u32               |extraAmapSize     |
000020|u32*              |textures          |-> texture IDs that get turned into pointers
000024|ModelDataFlags24  |flags_0x24        |
000025|byte		         |?                 |relates to lighting
000027|?                 |?                 |		
000026|?                 |?                 |		
000028|vec3s*            |vtxs              |used by models whose flag_60 is set
00002c|vec3s*            |normals           |
000030|u16*              |colors            |presumably 16bpp
000034|vec2s*            |texCoords         |
000038|Material*         |materials         |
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
000088|astruct_54        |?                 |
000098|?                 |?                 |
0000a4|ObjInstance*      |obj               |related to animBuf/vtxs; field_88.nVtxs = how many
0000a8|pointer		     |?                 |
0000ac|?                 |?                 |		
0000ad|?                 |?                 |		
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
0000db|?                 |?                 |
0000dc|short**           |ptrs_0xdc         |relates to animations; crash if reduced; crazy if reduced by 2; actual ptrs never read!?
0000e0|short             |?                 |related to lighting, vtxs? converted to float
0000e2|ModelHeaderFlagsE2|flagsE2           |related to textures; 2=use obj->colorIdx
0000e4|short             |nVtxs             |
0000e6|short             |nNormals          |
0000e8|short             |nColors           |guessed
0000ea|short             |nTexCoords        |
0000ec|short             |nAnimations       |0 in file???
0000ee|?                 |?                 |
0000f2|u8                |nTextures         |
0000f3|u8                |nBones            |# mtxs at Model->mtxs
0000f4|u8                |nVtxGroups        |added to field nBones if that isn't zero; nVtxGroups?
0000f5|u8                |nDlists           |
0000f6|u8                |?                 |
0000f7|u8                |nHitBoxes         |
0000f8|u8                |nMaterials        |#items at field_0x38; relates to shadow; inc=crash, dec=lines everywhere; 0=crash Dolphin
0000f9|u8                |nPtrsDC           |related to fuzz?
0000fa|u8                |nTexMtxs          |
0000fb|u8                |?                 |


# Render Instructions
Each model's render data is a simple binary "script" packed into fields of various bit widths.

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
