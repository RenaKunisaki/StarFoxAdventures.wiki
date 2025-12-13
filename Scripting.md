Although most object behaviours are hardcoded, this game employs an intricate scripting system. While mainly used for animation, it's capable of manipulating game state, warping the player to other maps, etc.

Reverse engineering this system is complicated by its code being spread across many different functions, and the existence of at least six different instruction sets. Much of this information is inaccurate/incomplete.

0x5EC in animtest/ANIMCURV.bin is the player "got new item" sequence (seq 0 on player object)

# What Still Needs Figuring Out
- why is sequence 0x009F (Player_TalkToNpc) not in swaphol?
    - check again now that we rewrote the interpreter
- remaining object-specific commands
- sometimes command 0 (WaitUntil) has a nonzero Time field... why?

# Starting a Sequence
The game code - usually an object's DLL - passes three parameters to function `0x80080de8` (`ObjSeq_start`; function 0x12 of DLL 0x02):
* The object itself (`ObjInstance*`)
* A sequence number
* A set of flags (XXX what are these for?)
    * They control whether each object in the sequence list will be used, but why? Seems like this is always 0xFFFFFFFF anyway.

(often, but not always, this sequence number comes from field 0x18 (s16) of the ObjDef.)

Each object's `ObjectFileStruct` (its entry in `OBJECTS.bin`) has an array of sequence IDs (s16), whose offset is given by field 0x1C and whose count is in field 0x5E. This array is indexed with the given sequence number to obtain the sequence ID. This means that to play a given sequence, it must be used with the correct object; otherwise, nothing happens.

The sequence ID is used in at least four ways:

1. Used to look up a GameText (passed to `0x8001bbd8 gameTextLoadTaskText`)
    * function `0x80015d70` looks up the sequence ID in a table at `0x802c8860`
    * if a text is found, it's displayed while the sequence runs
2. Used to look up a curve in [ANIMCURV](Scripting#animcurv)
3. Used to look up a sequence in [OBJSEQ](Scripting#objseq)
    - The list found here is also used to start additional sequences
4. Used to look up an audio stream

# Overview
![Flow Chart](SFA%20Sequence%20Exec.png)
Or click [here](SFA%20Sequence%20Exec.png) if Github is being too much of a butt to display it.

# ANIMCURV
This system is primarily used to control animations using sets of curves.

The sequence ID from the `ObjectFileStruct` is used to look up a curve:
- If the ID is negative, its absolute value is the curve ID
- Otherwise, it's used as an index into `OBJSEQ2C.tab` ("Object Sequence to Curve") to look up the curve ID as follows:
    - Look up entry `(ID & 0x7FF0) >> 4` in `OBJSEQ2C.tab`
    - Add `ID & 0xF` to the result

The curve ID is then used as an index into `ANIMCURV.tab` to obtain the offset of an entry in `ANIMCURV.bin`. These entries begin with a header:

* char[4] signature; //always "SEQA" or "SEQB" - difference unknown
* s16 size; //total size of this sequence, excluding this header
* s16 nActions; //total size (in 32-bit words) of the actions block

Following this header is the sequence actions, each of which are:
* u8 command;
* u8 time; //wait at least this many frames before executing next cmd
* s16 param;

After the actions is an array of control points in the format:
* float point;  //Y coordinate (ie value)
* u8 typeAndScale;
* u8 field;
* s16 position; //X coordinate (ie time)

The low two bits of the `typeAndScale` field define the point type, which tells how it's interpolated. (Type 3 is invalid, but behaves the same as type 2.) Refer to [AnimCurve.js](https://github.com/RenaKunisaki/StarFoxAdventures/blob/master/data/r/js/AnimCurve.js) for the interpolation algorithm.

The high 6 bits, divided by 16 (ie `(typeAndScale >> 2) / 16`), are used as a scale for type 0, and ignored for other types.

The game outputs the message `<objLoadAnimdata>  Warning ACRomTab is NULL` if nActions = 0 or if the sequence doesn't begin with `SEQA` or `SEQB`; ACRomTab is presumed to stand for Animation Curve ROM Table.

## ANIMCURV.tab
This file is a simple list of offsets at which each sequence begins in ANIMCURV.bin. (Note that indices are not the same as curve IDs; see OBJSEQ2C above.)

The highest bit of the offset tells whether the sequence is actually present in the file. It's probably safe to assume that the next-three-highest bits are reserved, as in other table files.

The length of an entry is determined by subtracting its offset from the next offset.

The file ends with two entries of 0xFFFFFFFF and is then padded with zeros to a multiple of 32 bytes. This padding is necessary since 32 bytes is the minimum size that can be read from a file on disc, and the game reads entries individually. Unlike other table files, this file doesn't contain a checksum.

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
* 0x00: Head rotation, Z axis
* 0x01: Head rotation, X axis
* 0x02: Head rotation, Y axis
* 0x03: Opacity
* 0x04: Time of day (unused)[^1]
* 0x05: Scale
* 0x06: Object's rotation, Z axis
* 0x07: Object's rotation, X axis
* 0x08: Object's rotation, Y axis
* 0x09: Object's animation timer (how far along in its current animation)
* 0x0A: pointSound (XXX what?)
* 0x0B: Object's position, Z axis, relative to where it is when the sequence starts
* 0x0C: Object's position, Y axis (XXX X/Y swapped?)
* 0x0D: Object's position, X axis
* 0x0E: Camera FOV
* 0x0F: Eye X rotation (left/right)
* 0x10: Eye Y rotation (up/down)
* 0x11: Mouth open (X rotation)
* 0x12: Unknown sound-related variable

[^1]: This curve's value is passed to a function which normally receives the in-game time of day, but does nothing.

(XXX what happens for attributes that don't apply? eg FOV on a non-camera, or head rotation on an object with no head?)


## Actions
The sequence actions list is a script used to control the curve animation further and trigger events at certain points along the curve.

Commands:
* 0x00 "SETTIME": Wait until curve time >= `param`.
    * If less than current time, wait until next frame.
    * Most scripts begin with this command with param 0, presumably just to set the start time.
* 0x01 "MOVEMODE": Toggles a flag related to camera animation.
* 0x02 "ANIM": Play animation. (Affects object currently running the sequence.)
    * `param & 0xFFF`: anim ID.
    * `(param >> 12) * 16`: anim duration (or start frame?).
    * If object is a player character, and anim ID is < 4, add 0x531 to anim ID.
* 0x03 "OVERRIDE": Toggle whether the target object is attached to this one.
    * When attached, it will copy this object's transformation matrix every frame.
    * Param 0x1C (s16) of this object's ObjDef specifies the target object:
        * 0: Nothing
        * 1: Player
        * 2: Tricky
        * 3: ?
        * 4: Player
            * Also checks for the target being Krystal (not Fox) so maybe was intended to refer to her specifically.
        * Else: an object specified by its unique ID (XXX where is the ID specified?)
            * If the ID is zero, the target is an object specified somewhere in the table 80396918, indexed by sequence number.
    * This also activates the letterbox mode.
* 0x04 "VTXANIM": Relates to models.
    * Only low byte of param is used.
    * if param < 0xF, a different index is used (2 instead of 0)
    * param - 1 is passed to an animation function as the 'start' or 'end' param (unsure which)
    * seems related to mouth movements
    * `printf(s_VTXANIM:_move=%d_vel=%d_802f3f28,script->param & 0xff,script->param >> 8 & 0xff);`
* 0x05 "SOFTWARE": ?
* 0x06 "SFX": Play sound `param & 0x0FFF`, emanating from current object.
    * `param >> 12 == 0xF` is volume. If 0xF, the sound ID is also saved. probably this means something like "until stopped"
* 0x07 "GROUND_MODE": Toggle whether the Y coordinate is animated.
* 0x08 "TUNE": ?
* 0x09 "ANGLE_MODE": Set the curve time position to `param` after this script finishes. (Possibly outdated name)
* 0x0A "LOOK_AT": ?
* 0x0B: "CONDITION": Run a [condition script](Scripting#condition-scripts-subcommand-0x0b), pausing this sequence until it completes.
    * param + 1 = number of commands.
    * These commands are run in the background from the game's main loop.
* 0x0C "SPEECH": ?
* 0x0D "ENVFX": Enqueue a different [background command](Scripting#subcommand-0x0d). High 4 bits of `param` are command, low 12 are parameter.
* 0x0E "STORYBOARD": Show NPC dialogue (GameText `param`) and wait for the player to advance through it.
    * Each 'phrase' of the GameText is one line, which stays visible until the player presses A. Long lines will wrap around, but only one line fits on the screen, so this isn't useful.
    * Passes params 0x14, 0x8C to `gameTextShowNpcDialogue` which ignores them.
* 0x0F "SFX_WITH_DURATION": Do some weird shit with sounds.
    * This command's `time` field is ignored.
    * `param >> 12` has some meaning, including where to copy the param to
    * This command is self-modifying. When executed, it:
        * Stops some previously played sound
        * Copies the next command's `time` field to its own
        * Changes the next command to 0x63 (which seems to do nothing)
        * Copies the next command's parameter to `state.field_30`
        * Copies `param` to somewhere in the state
        * Queues sound `param`
    * This command seems to be normally followed by 0x7F.
* 0x7F: Do nothing. Used for command 0x0D subcommands 0x0B, 0x0C.
* 0xFF: Set the maximum time of the attribute curves. Default is 1000. This must be one of the first two commands in the sequence to have any effect.

There is some additional conditional execution; if changing commands in memory, some will not function at certain times. XXX figure this out
- it might just be that their effect is immediately overridden. logs suggest they are being executed.
- or they're object-specific commands and not doing what you expect

### Variables
Some commands can set and test variables. These are:
* seqGlobal1 (s16), seqGlobal2 (s16)
* seqGlobal3 (byte, or bool?)
* objSeqBool (one per sequence)

All variables are reset to 0 when a map is loaded. For permanent variables, use GameBits.

XXX more info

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

### Condition Scripts (Subcommand 0x0B)
interpreter: 0x80083710 seqDoSubCmd0B

A sequence can define up to 20 condition commands and wait for them to complete. These run in the background and are used for things like prompting "press A to accept or B to cancel".

The sequence specifies a time-index to resume from once the script finishes, but the script can also jump to arbitrary times.

* s16 param
* s16 index (high 10 bits) and op (low 6 bits)
* param is signed for ops 2 and 3, else unsigned
* names extracted from default.dol

* 0x01 "JUMPTOTIME": set curve time to `param` and end script
    * only executes if we haven't already encountered a jump command (0x01, 0x04, 0x0A)
    * probably "set resume position and wait for next frame/trigger"
* 0x02: Subcommand using `index` as command:
    * 0x00 "MESSAGE_SET": Enqueue an object-specific command on this object.
        * state.field_80 = param
        * state.field_81[state.nCurveIds++] = param
        * max 10 commands (hmmmm, max 10 events, too...)
        * each command is one byte, no params
        * It appears there are two default commands for objects that don't implement their own:
            * 0x0A: add staff to object (presumably for AnimKrystal)
            * 0x0B: Remove child 0 (ie the staff)
    * 0x01 "COUNTER_SET": `state->field_60 = param`
        * this field seems to only be used for test/set commands
    * 0x02 (no name): do nothing?
    * 0x03 "ANIMCOUNT1_SET": `seqGlobal1 = param`
    * 0x04 "ANIMCOUNT2_SET": `seqGlobal2 = param`
    * 0x05 "FLAGS_SET": `objSeqBool[state->seqIdx] = param`
    * 0x06 (no name): set a GameBit (specified somewhere else; `state->field_6A`) to `param != 0`
* 0x03 "COUNTER_ADD": `if(index == 0) state->field_60 += param`
* 0x04 "PAUSE": pause the script until condition `index` is false
    * reset curve time to where it was at the beginning of this script
    * end script
    * Function `80084ce4` scans for this command, uses its param as a condition,
      and returns `max(0, time-10)` of the command
    * executes even if we previously encountered a jump command
* 0x05 "CONTINUE": end the condition script and resume the sequence.
* 0x06 (no name): Subcommand 6 (see below)
    * index = opcode, param = param (truncated to u8)
* 0x07 "MESSAGE": send a [message](Objects#message-queue) to an object
    * `index` is used as an index into a message table (see below). The message parameter is the object executing the command.
* 0x08 "DECISION": set event type `index` to jump to label `param`
    * Event types:
    * 0x12: A pressed
    * 0x13: B pressed
    * 0x1A: Not Talking to NPC
    * else: `state->testEvent(target, this) != 0`
        * or only 0x1B?
    * executing an event will jump to the label assigned to it and clear all event labels.
    * These values are curious... perhaps they relate to the sequence indices?
* 0x09 "JUMPTARGET": define label `param`
* 0x0A "JUMPTOLABEL": evaluate condition `index`; if true, goto label `param`
    * only executes if we haven't already encountered a jump command


#### Message Table
idx|Target|Message
---|------|--------
 00|one   |00050001 (related to player get item anim)
 01|one   |00050002 (related to player get item anim)
 02|one   |00050003 (related to player get item anim)
 03|one   |00060001
 04|one   |00060002
 05|one   |000A0001 (used by DLL 0x19)
 06|one   |000A0002
 07|one   |000A0003
 08|one   |00000008 (used by CF power things)
 09|one   |00000009 (used by CF power things)
 0A|near  |00030002
 0B|near  |00030003
 0C|one   |000A0004
 0D|one   |000A0005 (related to prison key)
 0E|one   |000A0006
 0F|any   |000F000B
 10|any   |000F000C (related to FEseqobject)
 11|any   |000F000D
 12|any   |000F000E
 13|any   |000F000F
 14|any   |000F0010
 15|one   |00130001 (related to SB_ShipHead)
 16|one   |00130002 (related to SB_ShipHead)

targets:
* one: a single object (XXX which?)
* near: objects within 600 units
* any: all objects able to receive messages


### SubCommand 0x0D (ENVFX)
* 0x0: Play song `param+1` (maybe only certain songs?)
    * the only accepted IDs are 0xD9 (a victory theme) and 0x92 (chanting)
* 0x1: ?
* 0x2: Load environment effect `param`.
* 0x3: Do particle effect `param` from current object.
* 0x4: Do nothing. (XXX is this used?) Calls `0x80008B6C` which just returns -1.
* 0x5: Load DLL `param+0xAB`, call a function in it, and unload it.
* 0x6: Warp to map `param`, plus play sound `param`?
    * High 4 bits of `param` means something for the sound
* 0x7: Do nothing
    * Possibly a removed debug command, as this does appear in sequences with various parameters.
* 0x8: Set current object's eye and eyelid state.
* 0x9: Do a screen transition depending on `param & 0x2F` (not 0x3F or 0x1F).
    * 0x6: effect (param & 0xFC0) >> 4, duration 3, fade out
    * 0x7: effect (param & 0xFC0) >> 4, duration 3, fade in
    * 0x8: effect (param & 0xFC0) >> 4, duration 2, fade out
    * 0x9: effect (param & 0xFC0) >> 4, duration 2, fade in
    * 0xB: effect (param & 0xFC0) >> 4, duration 4, fade out
    * 0xC: effect (param & 0xFC0) >> 4, duration 4, fade in from 20%
    * else: do nothing
* 0xA: ?
* 0xB: Set a GameBit.
* 0xC: Clear a GameBit.
* 0xD: Set input override (weird, unused?)
    * The command (always 0xD) is the button mask to override
    * Param is an index into an array: 0x00000100, 0x00000200, 0x00040000, 0x00080000 0x00020000, 0x00010000, 0xFFFFFFFF
    * If the value in that array is 0xFFFFFFFF, a flag is cleared, otherwise it's set
    * This might be a bug in the original code (cmd/param swapped?) or a decompilation error
* 0xE: Set current object's eye state. (texture 5)
* 0xF: Set current object's eyelid state. (texture 4)
* For 0xB, 0xC, the command is longer. The parameter is taken from the *next* command. This allows the parameter to be > 0xFFF (even though there's no need for it). The next command is normally 0x7F.

### Condition codes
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


### Player Commands
* interpreter: 0x802b2da4 Player::SeqFn (player->state field 0xBC)
* these commands are set by Subcommand 0x0B of a curve action
* maximum 10 commands enqueued per object

* 0x01: related to using items (possibly wait for trigger?)
    * send message 0x7000B to playerState->targetObj_0x684
    * clear playerState->targetObj_0x684
* 0x02: If riding an object, dismount it and enable AnimTimer curve
* 0x03: Start riding an object
* 0x04: Climb onto the ridden object
* 0x05: nothing?
* 0x06: set player state to 0x17 (tied up)
* 0x07: set player state to 0x3E (does nothing)
* 0x08: set player state to 0x01 (idle)
* 0x09: nothing?
* 0x0A: pull out staff
* 0x0B: related to riding objects, trigger a camera action
* 0x0C: nothing?
* 0x0D: start a sequence
    * sets player's parent object as VariableObj and Override (no idea when the player would have a parent object - maybe when riding?)
    * sets a vector relating to the parent
    * executes sequence (current seq + 1?) on player
* 0x0E: nothing?
* 0x0F: stop being "held by" whatever object is holding the player (eg moving platforms)
* 0x10: become held by an object within 400 units of the player of type 6 ("Parent")
* 0x11: nothing?
* 0x12: set player state flags_360 | 0x00008000
* 0x13: load UI DLL 0x16 (main gameplay)
* 0x14: make gold sparkles start appearing from below the player
* 0x15: stop making gold sparkles appear
* 0x16: do a splash effect
* 0x17: throw away currently held object
* 0x18: put away staff
* 0x19: gplayGotoRestartPoint
* 0x1A: show some NPC dialogue
* 0x1B: ?
* 0x1C: toggle staff (put away/take out)
* 0x1D: set player state to 0x1A (on cloudrunner)
* 0x1E: set player state to 0x01 (idle) and throw held object
* 0x1F: set field 0x1A of player's tail
* 0x20: clear field 0x1A of player's tail
* 0x21: make player's tail start flicking
* 0x22: reset player's tail to normal behaviour
* 0x23: nothing?
* 0x24: nothing?
* 0x25: toggle bit player state_8D8 | 1 (related to particle FX)
* 0x26: toggle bit player state_8D8 | 2 (related to particle FX)
* 0x27: do something to the HUD
* 0x28: set player's current and max health depending on the current map
    * used when receiving an extra heart after finishing a mission
* 0x29: do something to the HUD (opposite of 0x27)
* 0x2A: do something with envfxact depending if warlock act number is 7 or not
* 0x2B: clear flag 4 of object's shadow
* 0x2C: set flag 4 of object's shadow
* 0x2D: enable spirit vision filter
* 0x2E: disable spirit vision filter
* 0x2F: nothing?
* 0x30: nothing?
* 0x31: set viewfinder zoom to 50
* 0x32: reset viewfinder zoom


### Subcommand 6
* interpreter: 0x80082e7c objSeqExecCmd06
    * low byte: op, high byte: param

* 0x00: End script
* 0x01: ?
* 0x02: Get Curve
    * find curve of type 0x19 or 0x15 nearest this object with action `param`
* 0x03: ?
* 0x04: ?
* 0x05: ?
* 0x06: ?
* 0x07: Earthquake
* 0x08: ?
* 0x09: set state flag 7F bit 1 (no idea what this does)
* 0x0A: Start a timer counting up (param=seconds, but not used?)
* 0x0B: Start a timer counting down (param=seconds)
* 0x0C: Set the timer to count up (and start it?)
* 0x0D: something relating to sound
* 0x0E: Fade to black (param=duration)
* 0x0F: Fade from black (param=duration)
* 0x10: set state.field_7D to param
* 0x11: ?
* 0x12: toggle letterboxing
* 0x13: enable letterboxing
* 0x14: Set camera mode for Test of Strength
    * param & 0x7F is something
* 0x15: Set camera mode Static
    * param & 0x7F is something
* 0x16: ?
* 0x17: Change current object's model index to `param`
    * Model index is given in `ObjectFileStruct`, not a model ID
    * this specifically checks if trying to change player to Krystal and changes to Fox instead
* 0x18: Pull out staff (does nothing if not player object)
    * param: 0=pull out, 1=appear in hand, 2=appear in hand and extend
* 0x19: Put away staff (does nothing if not player object)
    * param: 0=put away, 1=appear on back, 2=appear on back and shrink
* 0x1A: Set camera mode Normal
* 0x1B: gplaySetObjGroupStatus (group `param` value 1)
* 0x1C: gplaySetObjGroupStatus (group `param` value 0)
* 0x1D: set act number of target object's map ID to `param`
* 0x1E: disable letterboxing
* 0x1F: gplayClearRestartPoint
* 0x20: gplayGotoRestartPoint (reset back to where you spawned)
* 0x21: Set state.flag_6E bitmask 0x0400; set state.field_136 high 4 bits to param
    * This enables something related to rot9E
* 0x22: Clear state.flag_6E bitmask 0x0400; clear state.field_136 high 4 bits
* 0x23: Set state.field_136 flag IsSavePoint
* 0x24: SaveGame_gplaySavePoint (but don't actually save pos)
* 0x25: Stop and disable the timer
* 0x26: Lock/unlock the player (disable control); param: 1=lock 0=unlock
* 0x27: Play voice (stream ID specified elsewhere)
* 0x28: Play streaming audio (param is an index into some stream ID list)
* 0x29: ?
* 0x2A: ?
* 0x2B: ?
* 0x2C: Enable motion blur filter (param = intensity)
* 0x2D: Disable motion blur filter
* 0x2E: Enable monochrome filter
* 0x2F: Disable monochrome filter
* 0x30: Disable rain; Load envfx 0x134, 0x135, 0x142
* 0x31: Disable rain; Load envfx 0x136, 0x137, 0x143
* 0x32: Enable rain; Load envfx 0x134, 0x135, 0x142; and reload weather FX
* 0x33: set camera speed? to param
* 0x41: ?

## Example

Sequence ID 0x0001, used for talking to a particular NPC:

Offs|Time|Len|Raw Data            |Cmd         |Params                            |Remark
----|----|---|--------------------|------------|----------------------------------|------
0000|   0|  0|00 00 0000          |SetCurvePos |0                                 |Start position
0004|   0|  0|FF 00 00EF          |SetCurveLen |239                               |End position
0008|   0|  0|03 00 0000          |ToggleAttach|0                                 |Make player follow Override (look at NPC)
000C|   0| 20|02 14 0000          |PlayAnim    |0x000, duration 0x0               |wait 20 frames before moving on to next command
0010|  20|  0|0B 00 0001 0000 09C6|QueueBgCmds |PlayVoice 0x00                    |
0018|  20|  0|0D 00 7204          |NOP_07      |516                               |does nothing?
001C|  20|211|0E D3 0083          |ShowDialogue|0x0083                            |GameText ID
0020| 231|  2|0B 02 0001 0000 0009|QueueBgCmds |DefineLabel L_0000                |each queues one command, 2 frames apart
0028| 233|  2|0B 02 0001 0001 0688|QueueBgCmds |on(Not Talking to NPC) goto L_0001|
0030| 235|  2|0B 02 0001 0000 000A|QueueBgCmds |if(True) goto L_0000              |Loop until done talking
0038| 237|  2|0B 02 0001 0001 0009|QueueBgCmds |DefineLabel L_0001                |
0040| 239|  0|0B 00 0001 0000 0006|QueueBgCmds |End 0x00                          |Stop here

## Unknown Data
The first 32 entries of all (XXX verify) ANIMCURV.bin files appear to be old, unused data in a different format. The format is the same as SEQA/SEQB, but lacking the header.

The first 31 are all the same sequence:

Hex     |Time|Command|Param
--------|----|-------|-----
00000000|   0|SETTIME|0
FF00FFC4|   0|ENDTIME|-60

This is consistent with most (all?) sequences beginning with SETTIME and ENDTIME, though negative end time is strange.

The last is a different sequence:

Hex     |Time|Command|Param
--------|----|-------|-----
00000119|   0|SETTIME|281
FF00011A|   0|ENDTIME|282
0B000001|   0|BGCMD  |1 (1 background command follows)
00000001|   0|-      |BGCMD: JUMPTOTIME 0 (index 0)

Followed by three points:
Hex              |X coord|Y coord|Type|Scale|Field
-----------------|-------|-------|----|-----|-----
00000000 00070000|      0|  0.000|   0|    0|7: Obj X rotation
429B3AFC 0007009C|    156| 77.615|   0|    0|7: Obj X rotation
43B4E44E 0007011A|    282|361.783|   0|    0|7: Obj X rotation

It's not clear how the game would know where the commands end and the points begin, in the absence of a header. In any case, replacing these 32 entries with zero-length entries doesn't seem to have any effect.

Further supporting the theory that this data is unused, is the fact that their entries in the .tab file do not have the high bit set.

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
* `VariableObj` is a placeholder for an object set by function `ObjSeq_SetObjs` (function 0x21 of ObjSeq DLL). The objdef must be set by game code before calling the sequence.
* ObjDef has some special cases:
    * 0x0000 (Sabre) and 0x001F (Krystal): the player, whichever character they are
    * 0xFFFF: Override
    * 0xFFFE: AnimCamera

In this case, three objects are spawned: Override (controlling player), AnimCamera, and Override (controlling ball). Parameter 0x18 (s16) of the ObJDef for the Override holds the sequence ID, which will eventually be passed to `ObjSeq_start` to start additional sequences.

Flags:
* 0x0001: Don't let the object move
* 0x0002: Don't let the object rotate
* 0x0004: Force the object's X rotation to 0
* 0x0008: Disable animation of one of the curves
* 0x0010: Related to camera
* 0x0020: Enable the use of sound commands in the sequence
    * Setting this doesn't always mean sound commands will work...
    * It looks like you can't play any sound effect while an audio stream is playing. (But you can from the debug menu...)
* 0x0040: Disable the gamepad
* 0x0080: Keep this object stuck to the camera
* 0x0F00: Mask for camera focus index
* 0x1000: Sets a flag on player object
* 0x2000: Take the camera focus
* 0x4000: Enabled? and/or use Override instead of this
* 0x8000: Sets bytes 0x20, 0x21 of ObjDef struct of newly created object (no idea what these do)
    * set at runtime if ObjDef is 0xFFFF

For each item in this list, another sequence is started. This sequence's ID is calculated as:
`ID = ((thisID & 0x07FF) << 4) | 0x8000 | (idx & 0xF)`
where `thisID` is the ID of this sequence, `idx` is the **1-based** index of the list item, and `ID` is the resulting sequence ID.

eg for the sequence 0x180, this formula will produce IDs 0x9801, 0x9802, 0x9803... These are passed to function `ObjSeq_objLoadAnimdata` (0x8008224c) which starts additional sequences. Since the high bits of these IDs are set, they're translated using `OBJSEQ2C` as described in the AnimCurv section. Note that `(0x0180 << 4) | 0x8000 == 0x9800`, so this loads up to 15 curves listed after the initial one. (eg 0x180 maps to cuvre ID 0x60E, so this will load curves 0x60F, 0x610...)


## Example

eg for Fox, the sequence list is:
```
023E 03AA 032E 0318  031C 032A 031D 023F
009F 0017 03AC 040E  0472 0479 03A3 047E
04DF 0471 0476 0478
```

Entry 0x23E in `OBJSEQ.tab` is 0x63A, and next entry is 0x63D, meaning three 8-byte entries at 0x31D0 of `OBJSEQ.bin`, which are listed in the table above. When buying the ball (or presumably getting any new item), the game executes sequence 0 of the player object (entry 0x23E). Probably it also executes sequences on other objects to specify the item and description text?

These values are also stream IDs. It's not known what determines whether a stream should play. (Subcommand 6 has a "play stream" command but some streams play without doing this.)

## VariableObj
ObjDef #0x0443 `VariableObj` is a dummy object that can appear in a sequence object list as a placeholder for an object specified by game code. eg the "got new item" animation uses this to refer to the item itself.

The defNo (s32) is stored at `0x803db72c` (U1.0) by method 0x1F of the ObjSeq DLL.

If spawned, the object appears only if debug objects are visible, as a large gray arrow. It is normally never instantiated.

0x443 = 1091, so an error "can't find object 1091" means no defNo was specified for a sequence (thus it's looking for an actual instance of VariableObj).

## Override
ObjDef #0x4C8 `Override` is an invisible control object used as a "host" for a sequence. It appears, if debug objects are visible, as a blue cube with "OVER RIDE" on it.


# Triggers
Trigger objects have a script beginning at field 0x18 of their [Romlist entry](Romlist) (aka ObjDef). There is a maximum of 8 entries per object.

* u8 flags;
* u8 command;
* u8 param1, param2;

Flags are a bitflag that tell when the command should execute:
* 0x01: When inside the trigger area
* 0x02: When outside the trigger area
* 0x04: "When inside" applies every time you enter, not just the first time
* 0x08: "When outside" applies every time you exit, not just the first time
* 0x10: "When inside/outside" apply on every tick
    * If neither 0x01 or 0x02 are set, executes as long as the trigger is loaded
    * Otherwise, executes as long as the condition is met

For TrigPln, "entering" the area means passing through in one direction, and "exiting" means passing through in the other direction.

Following the command list, they have additional parameters; not all types of triggers use all parameters.

Offs|Type      |Name    |Description
----|----------|--------|-----------
0038|s16       |localId  |Non-unique ID for triggers to activate other triggers.
003A|u8[3]     |size    |Dimensions (x, y, z)
003D|u8[2]     |rot     |Rotation (x, y) (range 0 to 255)
0043|u8        |target  |What object the trigger applies to (and can be activated by?)
0044|GameBit   |activate|When set, the trigger activates (same as player entering)
0046|u16       |delay   |Frame count used by TrigTime
0048|GameBit[4]|bits    |Used by TrigBits
004C|int       |action  |Curve action for TrigCrve (overlaps part of `bits`)

If `localId` is not zero, the trigger can only be activated by commands from other triggers. This does not apply to TrigCrve.

Values for `target`:
* 0: The player, the object they're riding, or the Arwing
* 1: Tricky
* 2: The camera
* 3+: Unknown

When a trigger is activated, it passes a value to `objInterpretSeq` (0x801993b0) that tells how it was activated:
* -2: Player is outside the area
* -1: Player has just left the area
*  1: Player has just entered the area
*  2: Player is inside the area

The value 1 is also used for non-spatial triggers (eg TrigBits).

## Types of Triggers

### TrigArea (defNo 0x004D)
Defines a rectangular region with size `size[0] x size[1] x size[2]`, rotated by quaternion `{rot[0], rot[1], 0}`.

### TrigBits (defNo 0x0054)
Considers the player to be "inside" when all four of the bits specified in the `bits` parameter (ignoring those that are 0xFFFF) aren't zero.

### TrigButt (defNo 0x004F)
Does nothing; presumably responded to buttons in earlier versions.

### TrigCrve (defNo 0x00F4)
Does something involving a curve whose action matches the `action` parameter.

### TrigCyl (defNo 0x0230)
Defines a cylindrical region, with diameter `size[0]` and height `size[2]`. `size[1]` is set but not read.

### TriggSetp (defNo 0x0050)
Considers the player to be "inside" the first tick it's loaded, then disappears. (In default.dol version, does not disappear.)

### TrigPln (defNo 0x004C)
Defines a square plane (on the X/Y axes) with size `size[0] * 6.25 * obj.scale`, rotated by quaternion `{0, (rot[0] & 0x3F) * 4, rot[1]}`. If `bits[0]` is not 0xFFFF, the specified bit must be set for the trigger to activate.

(XXX this isn't entirely correct; some are showing up vertical instead of horizontal...)

### TrigPnt (defNo 0x004B)
Defines a sphere, with diameter `size[0]`. Sets `bits[2]` when player first enters it.

### TrigTime (defNo 0x004E)
Considers the player to be "inside" after `delay` ticks have passed. (Remains this way until unloaded.)

## Commands
xx=param1, yy=param2
default.dol has debug messages explaining a lot of these.

* 0x00: End of script
* 0x01: Player respawn command `xx`: (Function 0x80295918)
    * 0x08: Fade out and respawn (death plane)
    * 0x09: "Dangerous water"
    * 0x0A: ?
    * 0x0B: "Safe water"
    * else: do nothing
* 0x02: Does nothing
* 0x03: Music Action `xx`
    * Does nothing (calls a deleted function, removed entirely from final version)
* 0x04: Play or stop sound effect `xxyy`
    * When entering trigger, play; when leaving, stop.
    * Sound's origin is the object executing the sequence.
* 0x05: Do nothing (explicitly checked for)
    * Probably was a debug command at one time
* 0x06: Trigger camera action (`0x80102aa0 Camera_triggerAction(xx, yy, 0)`)
    * `xx`: mode, `yy`: action
    * modes are:
        * 0: use entry `action-1` from `CAMACTIO.bin`
            * if `action == 0`, prints an error about failing to load the action, and falls back to `action=1`
        * 1: Static camera, interp mode 1, params 1, 0, 8, `action & 0x7F`, `(action & 0x80) ? 0 : 200`
        * 2: Test of Strength camera, params 1, 0, 8, `action & 0x7F`, `(action & 0x80) ? 0 : 200`
        * 3: Normal camera, params 0, 1, 0, NULL, 200, 0xFF
        * 4: Camera mode `yy`, params 1, 0, 0, NULL, 200, 0xFF
* 0x07: Does nothing
* 0x08: Toggle environment effect `xx`
    * `yy`: 0=off, 1=on (except `xx` == 0x09, 0x0A, 0x0B)
    * 0x00: "Track Sky On/Off"
    * 0x01: "Track AntiAlias On/Off"
    * 0x02: "Track SkyObjects On/Off"
    * 0x03: "Track Dome On/Off" (does nothing)
    * 0x04: "Track MrSheen On/Off" (no idea what this does)
        * yy must be either 0 or between 11 and 17
    * 0x05: Set whether footprints are drawn
        * If not, all existing ones are immediately deleted
    * 0x06: "newlightInside 0/1" - hides the moon (and sun?)
    * 0x07: "Set Sun Glare On/Off"
    * 0x08: Set whether to enable the heat wave effect
        * This command and onward aren't in default.dol
    * 0x09: Toggle something relating to the sky
        * Includes whether the moon is visible
    * 0x0A: Disable the thing toggled by 0x09
    * 0x0B: Enable the thing toggled by 0x09
        * `yy` is an unknown scalar parameter for 0x09, 0x0A, 0x0B
* 0x09: Does nothing
* 0x0A: Trigger environmental effect #`xxyy` (ENVFXACT.BIN)
    * 0x0000, 0x0005, 0x0008: Remove fog
    * 0x0001: Snow
    * 0x0004: Fade everything to red
    * 0x0007: Rain
    * ...
* 0x0B: Control sequence #`yy`
    * `xx` is what to do:
    * 0x00: Start sequence `yy` on some nearby object (flags=0xFFFFFFFF)
    * 0x01: `ObjSeq::flags[yy] = 1` (0 <= `xx` <= 0x54) - "Sequence set flag"
    * 0x02: `ObjSeq::flags[yy] = 0` (0 <= `xx` <= 0x54)
    * Seems to trigger the execution of other scripts. (maybe these are "sequence is running"?)
* 0x0C: Recurse (activate other triggers)
    * Looks for other triggers where `localId == xxyy`
    * Recurses calling this script interpreter with that object in place of the current one, other parameters the same
    * Repeat for all matching objects that are currently loaded
* 0x0D: Get `LACTIONS.bin` entry `xxyy`, do nothing with it, and free it again.
    * default.dol calls this Lighting Action
* 0x0E: Does nothing
    * default.dol: Prints "Storyboard disabled, please remove trigger"
    * Refers to a deleted function that would display storyboard images as bonus content
* 0x0F: Does nothing
    * "Setup Point"; `xx`=level, `yy`=setupPoint
    * SetupPoint objects still exist but do nothing; originally they worked as player spawn points
* 0x10: Set player model index to `xx` (0=Krystal 1=Fox 2=SharpClaw)
    * Does not apply an animation; the character may not animate correctly afterward.
    * default.dol calls this "LOD model", so this was probably meant to switch between high-detail and low-detail models rather than different characters. In the final version, there are no low-detail models.
* 0x11: Set Tricky talk sequence
    * Sets [GameBit](GameBits) 0x4E3 to `xxyy`. When this bit is less than 0xFF, Tricky will want to talk to you.
    * "Tricky talk sequence set to %d"
* 0x12: Change a GameBit:
    * `xxyy & 0x3FFF`: which bit
    * `xxyy >> 14`: what to do:
        * 0: Set to 0
        * 1: Set to maximum value
        * 2: Invert
        * 3: Do nothing
* 0x13: Show object group (map `curObj.mapId` group `xx`)
* 0x14: Hide object group (map `curObj.mapId` group `xx`)
* 0x15: Load(?) the texture ID given by entry `xxyy` of `TABLES.BIN`
    * Appears to just crash deliberately if the texture isn't already loaded - `crash(0x32, 3, 0, texId, 0, 0, 0, 0)`
        * `crash()` is just `*(NULL) = 0`
    * default.dol does say "Tex Load"
* 0x16: Free texture ID given by entry `xxyy` of `TABLES.BIN`
* 0x17: Does nothing
* 0x18: Set the act number of map `curObj.mapId` to `yy`
* 0x19: Does nothing
    * Originally "subscript", called a method of a DLL specified somewhere else
* 0x1A: Show object group (map `yy` group `xx`)
* 0x1B: Hide object group (map `yy` group `xx`)
* 0x1C: Subcommand `xx` (envfx related):
    * 0x00: mainSetBits(0x3AB, yy != 0) - these bits have something to do with environment
    * 0x01: mainSetBits(0x3AC, yy != 0)
    * 0x02: mainSetBits(0x3AF, yy != 0)
    * else: Subcommand `yy`:
        * 0x00: Set the environment to outdoor (enable rain, snow, etc) and load envfx 0x134, 0x135, 0x142
        * 0x01: Set the environment to indoor and load envfx 0x134, 0x135, 0x142
        * 0x02: Set the environment to outdoor and load envfx 0x136, 0x137, 0x143
        * else: do nothing
    * In default.dol this sets a different GameBit and prints "kyte flight group change, please remove"
* 0x1D: Enable/Disable the Firefly Lantern, the Dinosaur Horn, and feeding Tricky
    * xx: 0=disable, else=enable
    * In default.dol this sets a GameBit and prints "kyte flight talk sequence set, please remove"
* 0x1E: Set map `yy` act number to `xx`
* 0x1F: Save or restore current character position:
    * `xx`: unused
    * `yy`: flags for `gplaySavePoint`
        * 0x01: 0=goto restart point, 1=set restart point
        * 0x02: set flag bDontReplaceCurrent after save
        * 0x04: clear flag bDontReplaceCurrent before save
* 0x20: Change map layer (`xx`: 0=next (ie +1), else=prev (ie -1))
* 0x21: Toggle a GameBit flag
    * `xxyy` & 0x1FFF: which GameBit
    * `xxyy` >> 13: bitIdx
    * `GameBit[which] ^= (1 << bitIdx)`
* 0x22: Toggle objgroup `xx` on `curObj.mapId`
* 0x23: Subcommand `xx`:
    * 0x00: gplayRestartPoint (Save player position)
    * 0x01: gplayClearRestartPoint (Clear saved position)
    * 0x02: gplayGotoRestartPoint (Reset to spawn point)
    * 0x03: gplayRestartPoint (Save player position)
        * Sets a flag intended to be used for the CloudRunner Dungeon which:
            * Removes 1 HP from player
            * Saves their position
            * Re-adds 1 HP
            * Triggers a "climbing up from ground" animation when they respawn here
        * Called "Restart Set Dazed"
* 0x24: Does nothing
* 0x25: Does nothing
* 0x26: Tricky command `xx`:
    * 0x00: "Auto Heel"
    * 0x01: delete Tricky (he respawns immediately if TrickyWarp object is nearby)
    * 0x02: "find command on object"
    * 0x03: disable playing with the ball
    * 0x04: enable playing with the ball
* 0x27: Load assets for map `xxyy`
* 0x28: Unload assets for map `xxyy`
* 0x29: Does nothing
* 0x2A: Lock level `xx` bucket `yy` (XXX what does this mean?)
    * This and following commands aren't in default.dol
* 0x2B: Unlock level `xx` bucket `yy`
* 0x2C: `target->state->field_0x00 = 0.1 * xxyy`
* 0x2D: Show NPC dialogue (GameText `xxyy`)
* 0x2E: Defrag textures (`restructForMovie(0)`)
* 0x2F: Find a Timer object nearby and add `yy` seconds to it
* 0x30 and onward do nothing
