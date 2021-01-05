Although most object behaviours are hardcoded, this game employs an intricate scripting system. While mainly used for animation, it's capable of manipulating game state, warping the player to other maps, etc.

Reverse engineering this system is complicated by its code being spread across many different functions, and the existence of at least six different instruction sets. Much of this information is inaccurate/incomplete.

# Starting a Sequence
The game code - usually an object's DLL - passes three parameters to function `0x80080de8` (`ObjSeq_start`; function 0x12 of DLL 0x02):
* The object itself (`ObjInstance*`)
* A sequence number
* A set of flags (XXX what are these for?)

(often, but not always, this sequence number comes from field 0x18 (s16) of the ObjDef.)

Each object's `ObjectFileStruct` (its entry in `OBJECTS.bin`) has an array of sequence IDs (s16), whose offset is given by field 0x1C and whose count is in field 0x5E. This array is indexed with the given sequence number to obtain the sequence ID.

The sequence ID is used in at least three ways:

1. Used to look up a GameText (passed to `0x8001bbd8 gameTextLoadTaskText`)
2. Used to look up a curve in ANIMCURV
3. Used to look up a sequence in OBJSEQ


# ANIMCURV
This system is primarily used to control animations using sets of curves.

The sequence ID from the `ObjectFileStruct` is used to look up a curve:
- If the ID is negative, its absolute value is the curve ID
- Otherwise, it's used as an index into `OBJSEQ2C.tab` ("Object Sequence to Curve") to look up the curve ID.

The curve ID is then used as an index into `ANIMCURV.tab` to obtain the offset of an entry in `ANIMCURV.bin`. These entries begin with a header:

* char[4] signature; //always "SEQA" or "SEQB" - difference unknown
* s16 size; //in bytes
* s16 nActions;

Following this header is the sequence actions, each of which are:
* u8 command;
* u8 time; //duration?
* s16 param;

After the actions is an array of control points in the format:
* float point;  //Y coordinate
* u8 flags;     //XXX elaborate
* u8 field;
* s16 position; //X coordinate

The low two bits of the `flags` field define the curve type:
* 0: bezier
* 1: linear
* 2: single point (no interpolation)
* 3: invalid? (seems to be treated same as 2)

The game outputs the message `<objLoadAnimdata>  Warning ACRomTab is NULL` if nActions = 0 or if the sequence doesn't begin with `SEQA` or `SEQB`; ACRomTab is presumed to stand for Animation Curve ROM Table.

## Curves
Each curve controls one attribute of an object.

The `field` field of points is a bitmask:
* field & 0x1F: field ID
* field & 0xE0: unknown

The field ID is used to assign each curve to an attribute: (pseuducode)
```
    fieldId = 0
    pointId = 0
    while(fieldId < number of attributes) {
        startPoint = pointId
        while(points[pointId].field == fieldId) {
            pointId = pointId + 1
            if(pointId >= number of points) abort
        }
        attribute[fieldId].firstPoint = startPoint
        attribute[fieldId].lastPoint  = pointId - 1
        fieldId = fieldId + 1
    }
```
This means the attributes' points must be ordered - first the points for attribute 0, then for attribute 1, and so on.
* 0x00: unknown rotation, Z axis (possibly camera?)
* 0x01: unknown rotation, X axis
* 0x02: unknown rotation, Y axis
* 0x03: Opacity
* 0x04: Time of day (unused)[^1]
* 0x05: Scale
* 0x06: Object's rotation, Z axis
* 0x07: Object's rotation, X axis
* 0x08: Object's rotation, Y axis
* 0x09: Object's animation timer (how far along in its current animation)
* 0x0A: pointSound (XXX what?)
* 0x0B: Object's position, Z axis
* 0x0C: Object's position, Y axis (XXX X/Y swapped?)
* 0x0D: Object's position, X axis
* 0x0E: Unknown
* 0x0F: Eye X rotation (left/right)
* 0x10: Eye Y rotation (up/down)
* 0x11: Unknown rotation, X axis
* 0x12: Unknown sound-related variable

[^1]: This curve's value is passed to a function which normally receives the in-game time of day, but does nothing.


## Actions
The sequence actions list is a script used to control the curve animation further and trigger events at certain points along the curve.

Commands:
* 0x00: Set curve time position to `param`.
    * Since actions are tied to time, this effectively acts as a jump/stop command.
* 0x01: Relates to camera animation.
* 0x02: Play animation. (Affects object currently running the sequence.)
    * `param & 0xFFF`: anim ID.
    * `param >> 12`: anim duration (multiplied by 16).
    * If object defNo is 1 (XXX what is this?) and anim ID is < 4, add 0x531 to anim ID.
* 0x03: Relates to animations, moving mouth (probably to start an animation that will loop while text is displayed)
* 0x04: Relates to models.
* 0x06: Play sound `param`, emanating from current object.
* 0x07: Toggle whether the Y coordinate is animated.
* 0x09: Set the curve time position to `param` after this script finishes.
    * some routines seem to expect this to come immediately after command 0x0B,
      and mask off the two high bits of the command.
* 0x0B: Enqueue some background commands (param=number of commands).
    * These commands are run in the background from the game's main loop.
* 0x0D: Enqueue a different background command. High 4 bits of `param` are command, low 12 are parameter:
    * 0x0: Play song `param` (maybe only certain songs?)
    * 0x2: Passes `param` to `getEnvFxAct`
    * 0x3: Do a particle effect.
    * 0x4: Do nothing. (XXX is this used?)
    * 0x5: Load DLL `param+0xAB`, call a function in it, and unload it.
    * 0x6: Warp to map `param`, plus play sound `param`?
        * High 4 bits of `param` means something for the sound
    * 0x7: Do nothing
        * Possibly a removed debug command, as this does appear in sequences with various parameters.
    * 0x8: Set current object's eye and eyelid state.
    * 0xB: Set a GameBit.
    * 0xC: Clear a GameBit.
    * 0xD: Set input override.
    * 0xE: Set current object's eye state. (texture 5)
    * 0xF: Set current object's eyelid state. (texture 4)
    * For 0xB, 0xC, the command is longer. The parameter is taken from the *next* command. This allows the parameter to be > 0xFFF (even though there's no need for it).
* 0x0E: Show NPC dialogue (GameText `param`) and wait for the player to advance through it.
    * Each 'phrase' of the GameText is one line, which stays visible until the player presses A. Long lines will wrap around, but only one line fits on the screen, so this isn't useful.
* 0x0F: Queue or stop sound `param & 0x0FFF`. (XXX which is it?)
    * This command's `time` field is ignored.
    * `param >> 12` has some meaning
* 0xFF: Set the maximum time of the attribute curves. Default is 1000. This must be one of the first two commands in the sequence to have any effect.

field_58 seems to be "current action" and field_68 is "stop at this action".

There is some additional conditional execution; if changing commands in memory, some will not function at certain times. XXX figure this out

### Variables
Some commands can set and test variables. These are:
* seqGlobal1 (s16), seqGlobal2 (s16)
* seqGlobal3 (byte, or bool?)
* objSeqBool (one per sequence)

All variables are reset to 0 when a map is loaded. For permanent variables, use GameBits.

### Eye States
Eye states depend on the object; for player characters, they are:

State|Fox        |Krystal
-----|-----------|-------
00   |Normal     |Normal
01   |Half closed|Half closed
02   |Closed     |Closed
03   |3/4 closed |3/4 closed
04   |Wide open  |N/A
05   |Confused   |N/A
06   |Annoyed    |N/A

(Amethyst mod adds the missing eye states for Krystal)

### Background Commands (Subcommand 0x0B)
interpreter: 0x80083710 seqDoSubCmd0B

* s16 param
* s16 index (high 10 bits) and op (low 6 bits)
* param is signed for ops 2 and 3, else unsigned
* max 20 commands

* 0x01: set curve time to `param` and end script (but not always?)
    * possibly only if the script has looped?
    * the game uses 0x0A `if(true)` to loop so this probably isn't simply `goto`
* 0x02: Subcommand using `index` as command:
    * 0x00: Enqueue a command on this object (see Player Commands)
        * state.field_80 = param
        * state.field_81[state.nCurveIds++] = param
        * max 10 commands (hmmmm, max 10 events, too...)
        * interpreter: playerObjScriptFn_802b2da4
    * 0x01: `state->field_60 = param`
    * 0x02: do nothing?
    * 0x03: `seqGlobal1 = param`
    * 0x04: `seqGlobal2 = param`
    * 0x05: `objSeqBool[state->seqIdx] = param`
    * 0x06: set a GameBit (specified somewhere else; `state->field_6A`) to `param != 0`
* 0x03: `if(index == 0) state->field_60 += param`
* 0x04: while loop?
    * reset curve time to where it was at the beginning of this script
    * ???
    * end script
    * Function `80084ce4` scans for this command, uses its param as a condition,
      and returns `max(0, offset-10)` of the command
    * `index` is set as a condition code to be evaluated later
* 0x05: end script?
* 0x06: Subcommand 6 (see below)
    * index = opcode, param = param (truncated to u8)
* 0x07: some sort of inter-object communication
    * `index` is used as an index into a constant table:
        * 0, 0, 0, 0,  0, 0, 0, 0,
        * 0, 0, 2, 2,  0, 0, 0, 1,
        * 1, 1, 1, 1,  1, 0, 0, 0,
    * 0: related to "got new item" animation
    * 1: related to finding an object
    * 2: related to finding a nearby object
    * all three functions can produce the message `objmsg (%x): overflow in object%d defno=%d FROM: defno %d`
* 0x08: set event type `index` to jump to label `param`
    * Event types:
    * 0x12: A pressed
    * 0x13: B pressed
    * 0x1A: Talking to NPC
    * else: `state->testEvent(target, this) != 0`
        * or only 0x1B?
    * executing an event will jump to the label assigned to it and clear all event labels.
* 0x09: define label `param`
* 0x0A: evaluate condition `index`; if true, goto label `param`

#### Example

Script for talking to an NPC:
(XXX these times are all wrong)

Time|Command|Remark
----|-------|------
0000|00 SetCurvePos  0000 | start position
0000|FF SetCurveLen  0109 | end position
0028|03 AnimCmd03    0000 | animate the NPC
000A|0B QueueActions 0001: 02 EnqueuePlayerCmd 00 001A | Make player look at NPC
0001|0B QueueActions 0001: 09 Label 0000 | Define label 0000
0059|0B QueueActions 0001: 08 SetEvent(Talking to NPC) 1A 0001 | When finished talking, jump to label 0001
006E|0B QueueActions 0001: 0A If(True) Goto 0000 | Jump to label 0000 - wait until finished talking
0005|0B QueueActions 0001: 09 Label 0001 | Define label 0001 - jump here when finished talking
000A|0B QueueActions 0001: 02 EnqueuePlayerCmd 00 0001 | Put player back to normal
0000|0B QueueActions 0001: 06 End


#### Condition codes
* interpreter: (80083bf0 seqEvalCondition)
* 0x00: always true (same for all other commands, but game uses this one)
* 0x01: state->field_60 < 1
* 0x02: state->field_60 > 0
* 0x03: it's daytime
* 0x04: it's nighttime
* 0x05: objSeqBool[state->seqIdx] == 0
* 0x06: objSeqBool[state->seqIdx] == 1
* 0x07: objSeqVar1[state->seqIdx] == 0
* 0x08: objSeqVar1[state->seqIdx] != 0
* 0x09: seqGlobal1 < 1
* 0x0A: seqGlobal1 > 0
* 0x0B: seqGlobal2 < 1
* 0x0C: seqGlobal2 > 0
* 0x0D: game timer is disabled
* 0x0E: game timer is enabled
* 0x0F: always true
* 0x10: seqGlobal3 != 0
* 0x11: seqGlobal3 == 0
* if result is false, skip next command


#### Player Commands
* interpreter: playerObjScriptFn_802b2da4
    - set as field_0xFC of the player object when it's created. called when talking to NPCs, beginning of ship battle
* these commands are set by Subcommand 0x0B of a curve action
* maximum 10 commands enqueued per object
* each command is one byte, no params

* 0x01: related to using items
* 0x02: change camera focus, play music
* 0x03: Start riding an object
* 0x04: related to riding objects
* 0x06: set player state to 0x17 (unknown)
* 0x07: set player state to 0x3E (does nothing)
* 0x08: set player state to 0x01 (idle)
* 0x0A: pull out staff
* 0x0B: related to riding objects
* 0x0D: start a sequence
* 0x0F: something with hit detection
* 0x10: do hit detection with an object within 400 units of the player
* 0x12: set player state flags_360 | 0x00008000
* 0x13: load UI DLL 0x16
* 0x14: set player state flags_360 | 0x00040000
* 0x15: clear player state flags_360 | 0x00040000
* 0x16: set player state flags_360 | 0x00020000
* 0x17: make player jump or throw or something
* 0x18: put away staff
* 0x19: gplayGotoRestartPoint
* 0x1A: show some NPC dialogue and/or look at the speaking NPC
* 0x1C: toggle staff (put away/take out)
* 0x1D: set player state to 0x01 (idle) and throw held object
* 0x1E: set player state to 0x1A (unknown)
* 0x1F: something with player
* 0x20: something with player
* 0x21: make player's tail start flicking
* 0x22: reset player's tail to normal behaviour
* 0x25: toggle bit player state_8D8 | 1
* 0x26: toggle bit player state_8D8 | 2
* 0x27: do something to the HUD
* 0x28: do something with the map cell of an object
* 0x29: do something to the HUD (opposite of 0x27)
* 0x2A: do something with envfxact depending if warlock act number is 7 or not
* 0x2B: clear flag 4 of object's shadow
* 0x2C: set flag 4 of object's shadow
* 0x2D: enable spirit vision filter
* 0x2E: disable spirit vision filter
* 0x31: set viewfinder zoom to 50
* 0x32: reset viewfinder zoom


#### Subcommand 6
* interpreter: objSeqActionFn_80082e7c
    * low byte: op, high byte: param

* 0x00: End script
* 0x02: Get Curve
    * find curve of type 0x19 or 0x15 nearest this object with action `param`
* 0x03: ?
* 0x07: Earthquake
* 0x09: set state flag 7F bit 1
* 0x0A: Start a timer counting up (param=seconds, but not used?)
* 0x0B: Start a timer counting down (param=seconds)
* 0x0C: Set the timer to count up (and start it?)
* 0x0D: something relating to sound
* 0x0E: Fade from black, as if you just used a warp
* 0x0F: Fade from black, in some way supposedly different from 0x0E
* 0x10: set state.field_7D to param
* 0x12: ?
* 0x13: clear `seqFlags_80399e50[curSeq]` bitmask 0x10
* 0x14: Set camera mode for Test of Strength
    * param & 0x7F is something
* 0x15: Set camera mode Static
    * param & 0x7F is something
* 0x17: Change current object's model index to `param`
    * Model index is given in `ObjectFileStruct`, not a model ID
    * this specifically checks if trying to change player to Krystal and changes to Fox instead
* 0x18: Pull out staff (does nothing if not player object)
* 0x19: Put away staff (does nothing if not player object)
* 0x1A: Set camera mode Normal
* 0x1B: gplaySetObjGroupStatus (group `param` value 1)
* 0x1C: gplaySetObjGroupStatus (group `param` value 0)
* 0x1D: set act number of target object's map ID to `param`
* 0x1E: set `seqFlags_80399e50[curSeq]` bitmask 0x10
* 0x1F: gplayClearRestartPoint
* 0x20: gplayGotoRestartPoint (reset back to where you spawned)
* 0x21: Set state.flag_6E bitmask 0x0400; set state.field_136 high 4 bits to param
* 0x22: Clear state.flag_6E bitmask 0x0400; clear state.field_136 high 4 bits
* 0x23: Set state.field_136 flag IsSavePoint
* 0x24: SaveGame_gplaySavePoint (but don't actually save pos)
* 0x25: Stop and disable the timer
* 0x26: Lock the player (disable control)
* 0x27: Play voice (stream ID specified elsewhere)
* 0x28: Play streaming audio (param is an index into some stream ID list)
* 0x2C: Enable motion blur filter (param = intensity)
* 0x2D: Disable motion blur filter
* 0x2E: Enable monochrome filter
* 0x2F: Disable monochrome filter
* 0x30, 0x31, 0x32: do something with envfx and player
* 0x33: set some camera variable to param
* 0x41: ?


# OBJSEQ
This system defines which objects each sequence will act on.

The file `OBJSEQ.tab` contains one u16 per sequence number. This value times 8 gives the offset of this sequence in `OBJSEQ.bin`.

`OBJSEQ.bin` contains the object lists. These are a series of 8-byte entries:

* u32 uniqueID;
* u16 flags;
* u16 objDef;

`uniqueID`, if not zero, specifies a particular object to affect. If it is zero, `objDef` specifies an object type to create. (As usual, this ID is subject to translation by `OBJINDEX.bin` if it's positive.)

These sequences tend to be very short; eg the sequence for buying Tricky's ball is only three entries:

UniqueID|Flags|ObjDef|ObjType
--------|-----|------|-----------
00000000|0001 |FFFF  |Override
00000000|8010 |FFFE  |AnimCamera
00000000|C010 |0443  |VariableObj

* `Override` is an invisible control object used as the "host" for the sequence.
* `AnimCamera` is the cutscene camera; deleting this object returns the camera to normal.
* `VariableObj` is a placeholder for an object set by function `ObjSeq_SetObjs` (function 0x21 of ObjSeq DLL). It does, however, have an entry in `OBJECTS.bin`.
* When `ObjDef` is 0xFFFF, an `Override` is used; when 0xFFFE, `AnimCamera` is used.

In this case, three objects are spawned: Override (controlling player), AnimCamera, and Override (controlling ball). Parameter 0x18 (s16) of the ObJDef for the Override holds the sequence ID, which will eventually be passed to `ObjSeq_start`.

Flags:
* 0x1000: Sets a flag on player object
* 0x4000: Force the use of `Override` instead of `ObjDef`
    * There's a special case when `ObjDef` is `VariableObj`
    * This probably means "use the object previously set by something else"
* 0x8000: Sets bytes 0x20, 0x21 of ObjDef struct of newly created object
* Most others are copied to various parts of the object's animstate
* The high 4 bits are also involved in camera mode

eg for Fox, the sequence list is:
```
023E 03AA 032E 0318  031C 032A 031D 023F
009F 0017 03AC 040E  0472 0479 03A3 047E
04DF 0471 0476 0478
```

Entry 0x23E in `OBJSEQ.tab` is 0x63A, and next entry is 0x63D, meaning three 8-byte entries at 0x31D0 of `OBJSEQ.bin`, which are listed in the table above. When buying the ball (or presumably getting any new item), the game executes sequence 0 of the player object (entry 0x23E). Probably it also executes sequences on other objects to specify the item and description text?


# Romlist
Some objects have a script beginning at field 0x18 of their [Romlist entry](Romlist) (aka ObjDef). (XXX which?)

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
* 0x06: Trigger camera action `xx` param `yy` (`0x80102aa0 Camera_triggerAction(xx, yy, 0)`)
* 0x08: Subcommand xx (XXX commands)
* 0x0A: Trigger environmental effect #`xxxx`
    * 0x0000, 0x0005, 0x0008: Remove fog
    * 0x0001: Snow
    * 0x0004: Fade everything to red
    * 0x0007: Rain
    * ...
* 0x0B: Subcommand `xx`:
    * 0x00: Start sequence `yy` on some nearby object (flags=0xFFFFFFFF)
    * 0x01: `ObjSeqBool[yy] = 1` (0 <= xx <= 0x54)
    * 0x02: `ObjSeqBool[yy] = 0` (0 <= xx <= 0x54)
    * Seems to trigger the execution of other scripts. (maybe these are "sequence is running"?)
* 0x0C: Recurse
    * looks for an object whose defNo is 0x54 (TrigBits), 0x230 (TrigCyl), or in range 0x4B..0x50 (TrigPnt, TrigPln, TrigArea, TrigTime, TrigButt, TrigSetp)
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
* 0x13: gplaySetObjGroupStatus (map `curObj.mapId` group `xx` value 1)
* 0x14: gplaySetObjGroupStatus (map `curObj.mapId` group `xx` value 0)
* 0x15: Load(?) the texture ID given by entry `xxyy` of `TABLES.BIN`
    * Appears to just crash deliberately if the texture isn't already loaded - `crash(0x32, 3, 0, texId, 0, 0, 0, 0)`
* 0x16: Free texture ID given by entry `xxyy` of `TABLES.BIN`
* 0x18: Set the act number of map `curObj.mapId` to `yy`
* 0x1A: gplaySetObjGroupStatus (map `yy` group `xx` value 1)
* 0x1B: gplaySetObjGroupStatus (map `yy` group `xx` value 0)
* 0x1C: Subcommand `xx` (envfx related):
    * 0x00: mainSetBits(0x3AB, yy != 0)
    * 0x01: mainSetBits(0x3AC, yy != 0)
    * 0x02: mainSetBits(0x3AF, yy != 0)
    * else: something with envfxact and player object and bit 0x3B0
* 0x1D: Set bits 0x0966, 0x0967, 0x0968 to `!xx`
    * 0x0967: setting to 1 prevents using the Firefly Lantern
    * One of these also prevents feeding Tricky
* 0x1E: Set map `yy` act number to `xx`
* 0x1F: Save or restore current character position:
    * xx: unused
    * yy: flags for `gplaySavePoint`
        * 0x01: backup/restore
        * 0x02: set flag 0x22 after save
        * 0x04: set flag 0x22 before save
* 0x20: Change map layer (xx: 0=next (ie +1), else=prev (ie -1))
* 0x21: Toggle a GameBit flag
    * xxyy & 0x1FFF: which GameBit
    * xxyy >> 13: bitIdx
    * `GameBit[which] ^= (1 << bitIdx)`
* 0x22: Toggle objgroup `xx` on `curObj.mapId`
* 0x23: Subcommand xx:
    * 0x00: gplayRestartPoint (Save player position)
    * 0x01: gplayClearRestartPoint (Clear saved position)
    * 0x02: gplayGotoRestartPoint (Reset to spawn point)
    * 0x03: gplayRestartPoint (Save player position)
        * Sets a flag intended to be used for the CloudRunner Dungeon which:
            * Removes 1 HP from player
            * Saves their position
            * Re-adds 1 HP
            * Triggers a "climbing up from ground" animation when they respawn here
* 0x26: Do something with Tricky and bit 0x0D00 (subcommand xx)
    * 0x01: delete Tricky (he respawns immediately)
    * 0x03: clear bit 0x0D00
    * 0x04: set bit 0x0D00
* 0x27: Load assets for map `xxyy`
* 0x28: Unload assets for map `xxyy`
* 0x2A: Lock level `xx` bucket `yy` (XXX what does this mean?)
* 0x2B: Unlock level `xx` bucket `yy`
* 0x2C: `obj2->state->field_0x00 = 0.1 * xxyy`
* 0x2D: Show NPC dialogue (GameText `xxyy`)
* 0x2E: `restructForMovie(0)` (texture refresh)
* 0x2F: Do something with game timer (xx:unused, yy:seconds) if a certain object is nearby
    *  Does not appear to start a timer
