# Audio files
These are all found under `/audio`. This does not include [/streams](AudioStreams).

* midi.wad
* starfox.h.bak - old list of SFX IDs (don't match final)
* starfoxm.poo, starfoxs.poo - pool file
* starfoxm.pro, starfoxs.pro - project file
* starfoxm.sam, starfoxs.sam - sample file (the actual audio data)
* starfoxm.sdi, starfoxs.sdi - sample directory

Presumably m=music, s=sfx

https://github.com/axiodl/amuse is able to parse the audio data.
Of course, it does not build, and has some utterly insane dependencies (why the shit does an audio decoder want a 3D graphics library!?)

* .proj: project structure, what belongs to which group
* .pool: all data except samples
* .sdir: locations of samples needed by groups
* .samp: sample data

/audio/data:
* EmptyN .bin 256K where N is 0..7
* Music  .bin   2.5K
* Sfx    .bin  38K
* Streams.bin  20K


# Sound effects

XXX where is this struct used?

Offset|Type  |Name       |Description
------|------|-----------|-----------
000000|ushort|id         |used to look up entry
000002|ushort|?          |flags? if FFFF, don't play
000004|byte  |?          |		
000005|byte  |?          |		
000006|byte  |?          |		
000007|byte  |?          |		
000008|u32   |offset     |high byte: index into something 8 bytes; low 3 bytes: offset
00000c|u16   |rate	     |higher = lower pitch
00000e|u16   |pitch	     |higher = higher pitch - #samples?
000010|int	 |length     |high byte = flags?
000014|u32   |repeatStart|repeat from this point...
000018|u32   |repeatEnd  |...to this one (if this isn't 0)
00001c|u32   |variation  |distorts in various random ways

## SFX.bin entry
Offset|Type  |Name       |Description
------|------|-----------|-----------
000000|u16   |id         |
000002|u8    |baseVolume |
000003|u8    |volumeRand |volume = rand(baseVolume - volumeRand, baseVolume + volumeRand)
000004|u8    |basePan    |127=center
000005|u8    |panRand    |never used
000006|u16	 |?          |
000008|u16   |range      |how far from source object to silence
00000a|u16[6]|fxIds      |actual sound to play (not same as id)
000016|u8[6] |fxChance   |chance to pick each sound
00001c|ushort|randMax    |sum of fxChance
00001e|u8    |?          |maybe queue slot? high 4bits are idx into sfxTable_803db248
00001f|u8    |idxs       |two 4-bit values: numIdxs (# items in fxIds), prevIdx (previously played index)

Pseudocode to play a sound effect:
```
if id == 0xAB:
    //no idea what this is, just some kind of whoosh or creak.
    //it alternates between two different sounds every time it's played.
    //this check seems unnecessary though since the normal random
    //selection avoids repeats and so would have the same effect.
    entry->prevIdx ^= 1
    idx = entry->prevIdx
else:
    n = random between 1 and entry->randMax
    idx = the index of value n in entry->fxIds
        //eg if randVals = [10, 20, 30] and n = 22,
        //then idx = 2, since randVals[2] >= n

    //avoid playing the same sound twice in a row.
    //if we chose the same one as last time, use the next one.
    if entry->prevIdx == idx:
        idx += 1
        if idx > entry->numIdxs: idx = 0

entry->prevIdx = idx
outId = entry->randVals[idx]
if outId is 0, don't play

//compute the volume:
	if entry->volumeRand == 0:
		outVolume = entry->baseVolume
	else: outVolume = rand(
		entry->baseVolume - entry->volumeRand,
		entry->baseVolume + entry->volumeRand)

    //same calculation here, but result is cast to float.
    //panRand is 0 in every sound effect though
	if entry->panRand == 0:
		outPan = (float)entry->basePan
	else: outPan = rand(
		entry->basePan - entry->panRand,
		entry->basePan + entry->panRand)

u8 sfxTable_803db248[8] = {0x01, 0x02, 0x04, 0x08, 0x10, 0x20, 0x40, 0};

outField6  = (float)unk06
outRange   = (float)range
outTable1E = sfxTable_803db248[unk1E >> 4]
out1ELow   = unk1E & 1
out1EHigh  = (unk1E >> 3) & 1

```
