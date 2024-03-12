Objects are anything that moves around. (Sometimes called "actors" in other game engines.)

There are many components to an object: (most names made up by me)

# ObjectFileStruct
The object's basic definition, found in `OBJECTS.bin`.

Offset|Type                |Name              |Description
------|--------------------|------------------|----------
00|float                   |                  |copied to shadow field 0
04|float                   |scale             |
08|u32*                    |pModelList        |-> list of model IDs
0C|pointer                 |textures          |
10|pointer                 |                  |
14|pointer                 |                  |
18|ObjSeqCmd*              |offset_0x18       |[OPTIONAL] a file containing functions
1C|u16*                    |pSeq	          |[OPTIONAL] -> seq IDs
20|undefined*              |pEvent	          |[OPTIONAL] offset into the file. changed to pointer on load
24|undefined*              |pHits	          |[OPTIONAL]
28|undefined*              |pWeaponDa         |[OPTIONAL]
2C|AttachPoint*            |pAttachPoints     |
30|short*                  |pModLines         |ignored in file (zeroed on load)
34|pointer                 |pIntersectPoints  |ignored in file (zeroed on load)
38|pointer                 |nextIntersectPoint|
3C|pointer                 |nextIntersectLine |
40|AButtonInteraction*     |aButtonInteraction|[OPTIONAL] count in field 0x72 -> something 0x12 or 0x18 bytes per model
44|ObjFileStructFlags44    |flags             |
48|ObjFileStruct_ShadowType|shadowType        |
4A|s16                     |shadowTexture     |
4C|undefined               |                  |
4D|undefined               |                  |
4E|HitboxFlags60           |hitbox_flags60    |
50|DLL_ID16                |dll_id            |if not -1, load this DLL; func 0 is a model callback
52|ObjCategory             |catId             |object category, used for scripting
53|undefined               |                  |
54|undefined               |                  |
55|byte                    |nModels           |
56|byte                    |numPlayerObjs     |if > 0, objAddObjectType(obj, 8)
57|u8                      |                  |never read?
58|u8                      |nAttachPoints     |
59|byte                    |nTextures         |-> 0x10 bytes
5A|u8                      |numVecs           |count of something 0x12 bytes; crashes if reduced
5B|undefined               |                  |
5C|byte                    |modLinesSize      |ignored in file
5D|s8                      |modLinesIdx       |
5E|u8                      |numSeqs           |
5F|ObjFileStructFlags5F    |flags_0x5f        |
60|byte                    |hitbox_fieldB0    |
61|byte                    |hasHitbox         |or # hitboxes, but should only be 1
62|byte                    |hitboxSizeXY      |
63|byte                    |hitbox_field6A    |
64|undefined1              |hitbox_field6B    |
65|HitboxFlags62           |hitbox_flags62    |8=has something 0x1C8 bytes
66|byte                    |                  |
67|byte                    |hitbox_fieldB5    |
68|short                   |hitboxSizeX1      |
6A|word                    |hitboxSizeY1      |> 0x169 = no shadow; also hitbox related
6C|short                   |hitboxSizeZ1      |
6E|short                   |hitboxSizeZ2      |
70|byte                    |hitbox_fieldB4    |related to hitbox (height?)
71|u8                      |flags_0x71        |related to hitbox
72|byte                    |numFocusPoints    |
73|byte                    |stateVar73        |1=translucent; 3=invincible - not flags
74|undefined               |                  |
75|undefined               |                  |
76|ObjectFileStructFlags76 |flags76           |
77|byte                    |hitboxSizeZ       |
78|MapDirIdx16             |map               |crashes loudly if invalid
7A|undefined               |                  |
7B|undefined               |                  |
7C|GameTextId16[4]         |helpTexts         |one per model
84|undefined2              |                  |
86|undefined2              |                  |
88|float                   |lagVar88          |causes lag at ~65536.0; GPU hang at much more; related to shadow; maybe causing excessive map loads?
8C|byte                    |nLights           |
8D|byte                    |lightIdx          |
8E|byte                    |                  |related to textures; 1=dark, 2=default, 3+=corrupt, 77=crash, 0=normal
8F|byte                    |                  |related to hitbox
90|HitboxFlags62           |hitbox_flagsB6    |< 0xE = invincible
91|char[11]	               |name              |null-padded but not terminated (but game acts as if it is...); only used for debug messages


# ObjInstance
An instance of an object, such as the player character.

## Message Queue
An object instance can have a message queue, whose size is hard-coded in the object's setup method. This is used by scripts or code to signal objects to do something. This system seems to not be very widely used.

The message queue is pointed to by field 0xDC of the ObjInstance. Its structure is:

* int numMsgs;
* int maxMsgs; //set by the object's init code on allocation
* messages[maxMsgs]:
    * uint         msg;   //the message
    * ObjInstance* from;  //the sender
    * void*        param; //type depends on message

An object can send a message to:

* Another object, directly, by pointer
* All objects of a specified defNo or category
* All objects within a certain distance
* All objects

It has the option to exclude itself from the recipients. Objects with no message queue are ignored.

An object can pop or peek messages from its queue, which is normally done in its update method. An error message is printed to the console if any message is dropped due to the recipient's queue being full.

A message consists of:

* The message ID (u32)
* The sender (ObjInstance*)
* A parameter (any 32-bit type)

While message IDs are always treated as an opaque u32, they appear to be composed of two u16s: the higher is a category, and the lower is a specific message in that category.

### Category 0x0000
* 0000 0001: unknown, used by DLL 0x19
* 0000 0008: used by CF power things
* 0000 0009: used by CF power things
* 0000 000E: when sent to a pushable object, deletes it
* 0000 000F: used by GunPowderBarrel
* 0000 0010: used by GunPowderBarrel
* 0000 0011: used by DB_egg

### Category 0x0003
* 0003 0002: ?
* 0003 0003: ?
* 0003 0005: used by DLL 0x199, 0x19B
* 0003 0006: used by DLL 0x199, 0x19B

### Category 0x0004
* 0004 0001: used by pushable objects, but only defNo 0x21E and 0x411 which don't exist?
    * param: pointer to a float

### Category 0x0005
* 0005 0001: related to player item get anim?
* 0005 0002: related to player item get anim?
* 0005 0003: related to player item get anim?

### Category 0x0006
* 0006 0001: ?
* 0006 0002: ?
* 0006 0003: related to player throwing obj and/or dying
* 0006 0004: related to player being hurt
* 0006 0005: ?

### Category 0x0007: Collectibles
* 0007 000A: related to collectibles; triggers "got new item" anim on player
    * sent from fuel cell to player
    * sent from magic gem to player if they've never picked one up before
    * param: unknown pointer
* 0007 000B: sent to a collectible when it's picked up; no parameter.
    * Triggers the actual collectible action. eg when sent to a Scarab, plays the sound effect and adds to the player's money.
These don't seem to always be used; eg collecting a Scarab doesn't generate a message, though the code is there to handle it.

### Category 0x0008: Items
* 0008 0001: sent to player when using an item. param is the item's GameBit.
* 0008 0002: sent to player to set the pending spell ID. param is the "have this spell" GameBit.

### Category 0x000A
* 000A 0001: used by DLL 0x19
* 000A 0002: ?
* 000A 0003: ?
* 000A 0004: ?
* 000A 0005: sets a GameBit related to prison key
* 000A 0006: ?

### Category 0x000E
* 000E 0000: used by DLL 0x19

### Category 0x000F
* 000F 0003: when sent to a pushable object, the sender is saved for some later use
* 000F 0004: used by CloudPrisonControl
* 000F 000B: ?
* 000F 000C: used by FEseqobject
* 000F 000D: ?
* 000F 000E: ?
* 000F 000F: ?
* 000F 0010: ?

### Category 0x0010: Carryables
* 0010 0008: related to player collecting item
    * sent from carryable object to player sometimes
* 0010 0010: related to player, staff?
    * sent from carryable object to player every frame while carrying

### Category 0x0011: CloudRunner Power Generator
* 0011 0001: related to CloudRunner power crystals
* 0011 0002: related to CloudRunner power crystals
* 0011 0003: related to CloudRunner power crystals
* 0011 0004: related to CloudRunner power crystals

### Category 0x0013: Ship Battle
* 0013 0001: used by SB_ShipHead
* 0013 0002: used by SB_ShipHead
* 0013 0003: used by SB_ShipHead


# Object Names

Some objects have a prefix explaining where they're meant to be used or what they are:

Prefix |Meaning
-------|--------
Anim   |cutscene
AND    |Andross
ARW    |Arwing (flying shmup sections)
BGS    |only one instance, "BGSweapon"
CC     |Cape Claw
CF     |CloudRunner Fortress
CFGC   |
comm   |pause menu ("communicator")
CNT    |control objects
CR     |CloudRunner Race?
DB     |Diamond Bay
DBSH   |Diamond Bay Shrine
DF     |Dfalls
DFSH   |Dfalls Shrine
DFP    |Dragon Force Point?
Die    |death cutscene
DIM    |DarkIce Mines
DIM2   |DarkIce Mines 2
DR     |DragonRock
ECSH   |? Shrine
FE     |
Front  |title screen
GC     |
GF     |Great Fox (title screen, cutscenes)
GFRONT |title screen (unused?)
GM     |Game Maze (cheat tokens)
GPSH   |GP shrine
IM     |Ice Mountain
KP     |Krazoa Palace? (but see WM)
KT     |T-Rex Boss
LGT    |lighting
LINK*  |corridors between maps
LF     |Lightfoot Village
MC     |Magic Cave (where staff upgrades are found)
MMSH   |Moon Mountain Shrine
MMP    |Moon Mountain Pass
MS     |
NW     |SnowHorn Wastes
NWSH   |SnowHorn Wastes Shrine
OFP    |Ocean Force Point
SB     |Ship Battle (Krystal shooting down ship at start of game)
SC     |SwapCircle (Lightfoot Village)
SH     |ThornTail Hollow (internally called SwapHol)
SKY    |sky decals (sun, moon...)
SP     |Shop
Trig   |trigger for events?
VFP    |Volcano Force Point
WC     |Walled City
WM     |Krazoa Palace (internally "Warlock", was once called Warlock Mountain)
WORLD  |world map (in orbit)

After the prefix, some names follow helpful patterns:

Name     |Meaning
---------|-------
Badge    |icon above someone's head
CAMERA   |camera control/viewpoint
Cont     |control (sets parameters for area)
Dummy    |unused placeholder
Duster   |Bafomdad (1up)
InfoText |sign explaining the area
LevelCo  |truncation of "Level Control", see Cont
levco    |see Cont
LGT      |light
pickobj  |something that can be picked up?
Pilot    |characters on title screen
Sabre    |Fox (was called Sabre in early development)
Seq      |used in an animation sequence
textblock|unused?

Refer to `objects.xml` for the list.

These names are only used in debug messages. Since they're truncated to 11 characters, they aren't unique. (In the kiosk demo version they're 15 characters.)


# Object Categories
Each object is assigned a category ID (s16), which is used in some code to simplify checking for various types of object (eg "any weapon" or "any door"). The categories aren't named in the game. Several categories are only used by one object; there are also unused categories (skipped here).

ID  |Description
----|-----------
0000|DummyObject, xyzpoint
0001|Player
0002|Tricky
0004|setuppoint
0005|checkpoint4
0006|collectible
0008|InfoPoint
0009|EffectBox
0010|AnimatedObj
0011|Unused? but checked for by seq cmd 0x03
0012|StaticCamera
0013|WalkCamera
0014|TrigPnt
0015|TrigPln
0016|TrigCyl
0017|TrigArea
0018|TrigTime
0019|TrigButt
001A|TriggSetp
001B|TrigBits
001C|most baddies
001D|torch
001E|sideload
001F|siderepel
0021|texscroll
0024|fireball
0025|warp (transporter, WarpPoint)
0026|mammoth
0027|InvHit
0028|falling rock
0029|edible mushroom
002A|enemy mushroom
002B|bomb plant
002C|curve
002D|player weapon (and ScalesSword)
002E|bike
0030|many things
0031|InfoText, TrickyGuard, ReStartMarker
0032|CampFire
0033|PressureSwitch
0035|CCriverflow
0036|DFropenode
0037|ObjCreator
0038|Some doors
0039|LevelControl
003A|Pushable
003B|TrigCrve
003C|SidekickBall
003D|CFPerch
003E|CFPrisonUncle
003F|CFPrisonCage, CFCageSwitch
0040|CloudRunner
0041|Area
0042|DigTunnel
0043|LevelName
0044|SH_thorntail
0045|DIMLavaBall
0046|DIMSnowBall
0047|DIM2PathGen
0048|WaveAnimator
0049|AlphaAnimator
004A|GroundAnimator
004B|HitAnimator
004C|WallAnimator
004D|XYZAnimator
004E|VisAnimator
004F|ExplodeAnimator
0050|IceSmash
0051|ProjectileSwitch
0052|PressureSwitch52
0053|Other doors
0054|Lock, Landed_Arwing
0055|SeqObject
0056|SeqObj2
0057|IMMultiSeq
0059|WM_Column
005C|sfxPlayer
005D|AppleOnTree
0060|MAGICMaker, LFXEmitter
0061|many things
0063|Exploded, Explodable
0065|MagicPlant
0066|IMIcePillar
0067|KT_FallingRocks, MMP_trenchFX, AreaFXEmit
0068|PerchObject, MoonSeedPlantingSpot
0069|CurveFish
006A|Tree
006B|DIMbosscrackpar, FXEmit
006C|KT_RexFloorSwitch
006D|KT_Rex
006E|SPShop
006F|SPShopKeeper
0070|ShopItem
0071|Cannon, CannonClaw
0072|SkeetlaWall
0073|WaterFallSpray
0078|ARWGenerator
0079|Light
007A|StaffActivated
007B|ProjectedLight
007C|ArwingLevelObj
007D|MagicCaveTop
007E|CmbSrc, DustMoteSou
007F|Decorative
0080|DeathGas
0081|FogControl
0082|GuardClaw
0083|Lightning
FFFF|DR_TestWall


# MODELIND.bin
Just like [OBJINDEX.bin](Romlist#objindex-bin), this maps model IDs to different model IDs, but this time each map has its own file. Again, a model ID can be negative to prevent remapping.
