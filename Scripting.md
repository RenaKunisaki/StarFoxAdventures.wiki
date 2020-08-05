This game employs multiple simple scripting systems, making it difficult to grasp how they're all put together.

# ANIMCURV
This system is used for some scripted animations, such as the "got new item" animation.

1. Sequence number is looked up in `OBJSEQ2C.tab` ("Object Sequence to Curve"). This file is one u16 per sequence number, and gives the corresponding curve number.
2. The curve number is looked up in `ANIMCURV.tab`, which is one u32 per curve number, and gives the curve's offset within `ANIMCURV.bin`.
3. Each curve in `ANIMCURV.bin` has the following structure:

* char[4] signature; //always "SEQA" or "SEQB" - difference unknown
* s16 size; //in bytes
* s16 nActions;

Following this header is the sequence actions, each of which are:

* u8 command;
* u8 unknown;
* s16 param;

After this comes a block of data which is somehow used by the sequence, and appears to be either double-precision floating point values, or sets of interleaved single-precision floats and integers.

## Commands

* 0x00: Relates to repetition or flow control
    * If field_58 < param, stop here.
    * Otherwise, set field_68 to param.
* 0x02: Play animation `param`. (Affects object currently running the sequence.)
* 0x03: Relates to animations.
* 0x04: Relates to models.
* 0x06: Play sound `param`, emanating from current object.
* 0x0B: Condition. If (unknown condition), skip the next `param` actions.
* 0x0D: Subcommand. High 4 bits of `param` are command, low 12 are parameter:
    * 0x0: Play song `param` (maybe only certain songs?)
    * 0x2: Passes `param` to `getEnvFxAct`
    * 0x6: Warp to map `param`
    * 0x7: Do nothing
        * Possibly a removed debug command, as this does appear in sequences with various parameters.
    * 0x8: Set current object's eyelid state and texture 5 state. (XXX what is texture 5?)
    * 0xE: Set current object's texture 5 state.
    * 0xF: Set current object's eyelid state. (Eyelids are texture 4.)
* 0x0E: Show NPC dialogue (gametext `param`).
* 0x0F: Unknown. For all commands except this one, the unknown second byte of the action is added to field_68.
* 0xFF: Possibly related to animation looping.

field_58 seems to be "current action" and field_68 is "stop at this action".

Eyelid states depend on the object; for player characters, they are:

State|Fox        |Krystal
-----|-----------|-------
00   |Normal     |Normal
01   |Half closed|Half closed
02   |Closed     |Closed
03   |3/4 closed |3/4 closed
04   |Wide open  |N/A
05   |Confused   |N/A
06   |Annoyed    |N/A

The game outputs the message "ACRomTab is NULL" if nActions = 0 or if the sequence doesn't begin with `SEQA` or `SEQB`; ACRomTab is presumed to stand for Animation Curve ROM Table.


# OBJSEQ
This system seems to be the "master" scripting system that choreographs the ANIMCURV scripts. However, these sequences are still triggered by native code.

The file `OBJSEQ.tab` contains one u16 per sequence number. (XXX how are these interpreted?)

`OBJSEQ.bin` contains the actual sequences. These are a series of 8-byte entries:

* u32 uniqueID;
* u16 flags;
* u16 objDef;

`uniqueID`, if not zero, specifies a particular object to affect. If it is zero, `objDef` specifies an object type to create.

These sequences tend to be very short; eg the sequence for buying Tricky's ball is only three entries:

UniqueID|Flags|ObjDef|ObjType
--------|-----|------|-----------
00000000|0001 |FFFF  |Override
00000000|8010 |FFFE  |AnimCamera
00000000|C010 |0443  |VariableObj

* `Override` controls the player's animation, and in fact may be a "clone" of the player object while the real player is hidden.
* `AnimCamera` is the cutscene camera; deleting this object returns the camera to normal.
* `VariableObj` seems to be a placeholder for an actual object (the ball, in this case), though it does have an entry in `OBJECTS.bin`
* When `ObjDef` is 0xFFFF, an `Override` is used; when 0xFFFE, `AnimCamera` is used.

In this case, three objects are spawned: Override (controlling player), AnimCamera, and Override (controlling ball).

Flags:
* 0x1000: Sets a flag on player object
* 0x4000: Force the use of `Override` instead of `ObjDef`
    * There's a special case when `ObjDef` is `VariableObj`
    * This probably means "use the object previously set by something else"
* 0x8000: Sets bytes 0x20, 0x21 of ObjDef struct of newly created object
* Most others are copied to various parts of the object's animstate

At field 0x1C of the entry in `OBJECTS.bin` is the offset of a list of sequence numbers (u16s). These are indices into `OBJSEQ.tab`, which (when multiplied by 8) give the offset of the sequence in `OBJSEQ.bin`. (The next offset minus this one gives the length.)

eg for Fox, the sequence list is:
```
023E 03AA 032E 0318  031C 032A 031D 023F
009F 0017 03AC 040E  0472 0479 03A3 047E
04DF 0471 0476 0478
```

Entry 0x23E in `OBJSEQ.tab` is 0x63A, and next entry is 0x63D, meaning three 8-byte entries at 0x31D0 of `OBJSEQ.bin`, which are listed in the table above. When buying the ball (or presumably getting any new item), the game executes sequence 0 of the player object (entry 0x23E). Probably it also executes sequences on other objects to specify the item and description text?


# Romlist
Some objects have a script beginning at field 0x18 of their [Romlist entry](Romlist).

There appears to be a maximum of 8 entries per object.

* u8 flags;
* u8 command;
* u8 param1, param2;

Flags seem to determine when each action should be executed (eg: every frame, when first touched...)

Commands: (xx=param1, yy=param2)

* 0x00: Possibly end of script
* 0x01: Something with player and xx
* 0x04: Play sound effect `xxyy`
* 0x05: Do nothing
* 0x06: `camActFn_80102aa0(xx, yy, 0)`
* 0x08: Subcommand xx (XXX commands)
* 0x0A: Trigger environmental effect #`xxxx`
    * 0x0000, 0x0005, 0x0008: Remove fog
    * 0x0001: Snow
    * 0x0004: Fade everything to red
    * 0x0007: Rain
    * ...
* 0x0B: `ObjSeqVar_8039a45c[xx] = yy` (0 <= xx <= 0x54)
    * Seems to trigger the execution of other scripts.
    * 0x0000: Warpstone dialogue asking where to warp to
    * 0x0001: Warpstone "Nobody brings me gifts"
    * 0x0002: "My son will not even speak to me." (random NPC?)
* 0x0C: Recurse
    * looks for an object whose type is 0x54, 0x230, or in range 0x4B..0x50
    * the object must have value `xxyy` at offset 0x38 in its romlist entry
    * recurses calling this script interpreter with that object in place of the current one, other parameters the same
    * repeat for all matching objects
* 0x0D: Get `LACTIONS.bin` entry `xxyy`, do nothing with it, and free it again.
* 0x10: Set player model index to `xx` (0=Krystal 1=Fox 2=SharpClaw)
* 0x11: Related to Tricky
    * Sets [GameBit](GameBits) 0x4E3 to `xxyy`. When this bit is less than 0xFF, Tricky will want to talk to you.
* 0x12: Change a GameBit:
    * xxyy & 0x3FFF: which bit
    * xxyy >> 14: what to do:
        * 0: Set to 0
        * 1: Set to maximum value
        * 2: Invert
        * 3: Do nothing
* 0x13: Set bit `xxyy` of the map flags of `obj->mapId`
* 0x14: Clear bit `xxyy` of the map flags of `obj->mapId`
* 0x15: Load(?) the texture ID given by entry `xxyy` of `TABLES.BIN`
    * Appears to just crash deliberately if the texture isn't already loaded - `crash(0x32, 3, 0, texId, 0, 0, 0, 0)`
* 0x16: Free texture ID given by entry `xxyy` of `TABLES.BIN`
* 0x18: Set the "act number/state" of map `obj->mapId` to yy
* 0x1A: Set bit `xx` of map `yy`
* 0x1B: Ckear bit `xx` of map `yy`
* 0x1C: Subcommand `xx`:
    * 0x00: mainSetBits(0x3AB, countLeadingZeros(yy) >> 5)
    * 0x01: mainSetBits(0x3AC, countLeadingZeros(yy) >> 5)
    * 0x02: mainSetBits(0x3AF, countLeadingZeros(yy) >> 5)
    * else: something with envfxact and player object and bit 0x3B0
* 0x1D: Set bits 0x0966, 0x0967, 0x0968 to `!xx`
    * 0x0967: setting to 1 prevents using the Firefly Lantern
    * One of these also prevents feeding Tricky
* 0x1E: Set map `yy` act number to `xx`
* 0x1F: Save or restore current character position:
    * xx: unused
    * yy: flags for SaveGame:setData
        * 0x01: backup/restore
        * 0x02: set flag 0x22 after save
        * 0x04: set flag 0x22 before save
* 0x20: Change map layer (xx: 0=next, else=prev)
* 0x21: Toggle a GameBit flag
    * xxyy & 0x1FFF: which GameBit
    * xxyy >> 13: bitIdx
    * `GameBit[which] ^= (1 << bitIdx)`
* 0x22: Toggle map flag `xxyy`
* 0x23: Subcommand xx:
    * 0x00: Save player position
    * 0x01: Free savegame
    * 0x02: Backup savegame and load map
    * 0x03: Save player position with one less health
        * health will be increased by 1 on load, so not sure what the point is
* 0x26: Do something with Tricky and bit 0x0D00 (subcommand xx)
    * 0x01: delete Tricky (he respawns immediately)
    * 0x03: clear bit 0x0D00
    * 0x04: set bit 0x0D00
* 0x27: Load assets for map `xxyy`
* 0x28: Unload assets for map `xxyy`
* 0x2A: Lock level `xx` bucket `yy` (XXX what does this mean?)
* 0x2B: Unlock level `xx` bucket `yy`
* 0x2C: `obj2->anim->field_0x00 = 0.1 * xxyy`
* 0x2D: Show GameText `xxyy`
* 0x2E: `restructForMovie(0)` (texture refresh)
* 0x2F: Do something with game timer (xx:unused, yy:seconds)
    *  Does not appear to start a timer
