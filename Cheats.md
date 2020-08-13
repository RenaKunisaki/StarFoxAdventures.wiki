# Note
Most AR codes beginning with 00, 02, or 04 will also work as Gecko codes and vice-versa.
Codes are for v1.00 unless otherwise noted.

# AR codes
## From random sites

### All Staff Upgrades
```
003A33AB 000000FF
003A33AC 000000FF
```

### Hold B for Moon Jump
```
4A3398B2 00000200
423428F8 00143FFF
```

### High Quality Models (ASM)
```
040415DC 48000028
04041610 48000020
040416C8 4800003C
04041738 60000000
04041744 60000000
```
(this code is for V1.01; it makes the fur effect always active. probably lags on real hardware)

### Player Wags Tail
```
04295AB0 38000003
```

### Infinite Staff Power
```
0429B28C A8040006
```

### Unlock All Cheats
```
043A31D4 FFFFFFFF
```

## From me

### Debug Print
```
04137948 4BF45D94
04148B78 4BF34B64
042510CC 4BE2C610
04246E04 4BE368D8
0428F7DC 4BDEDF00
```
(this doesn't include Tricky debug print because there's a lot of that)

### Tricky Debug Print
```
04148BC8 4BF34B14
```

### Enable Other Controllers
```
00014E73 00000004
```
(this lets the game read controllers 2-4. the only known use is that pressing A/B on controller 3 triggers some debug messages.)

### Enable Debug Text
```
003DDA28 00000001
```
(this does the same thing as the button code)

### Bypass Save File Checksum
```
0407EEF4 60000000
```
(this lets you load a hacked save file)

# Gecko codes
## From random sites

### Warp to Red Eye King
```
48000000 80343558
de000000 80008180
1200000c 0000c61e
e2000001 80008000
48000000 80343558
de000000 80008180
1200000e 00006a56
e2000001 80008000
48000000 80343558
de000000 80008180
12000010 00003d75
e2000001 80008000
48000000 80343558
de000000 80008180
12000012 0000c290
e2000001 80008000
48000000 80343558
de000000 80008180
12000014 0000c649
e2000001 80008000
48000000 80343558
de000000 80008180
12000016 00006675
e2000001 80008000
```
(this might be for a different version; it's meant to work instantly)
(or, it might be an AR code instead)

### staff
```
009F4C2D 00000000
011F1DA6 00000020
```
(unsure what this is meant to do)

### Cutscene Fur Effect Always On
```
040414E4 48000028
04041518 48000020
040415D0 4800003C
04041640 60000000
0404164C 60000000
```
by retroben

### Increase LoD Range
```
423428F8 00544330
```
by retroben

Makes lighting stronger in good and bad ways while preventing loss of fur effects so easily such as when at a large distance in a semi-cutscene moment in which the effect isn't being used normally.

(XXX this code is wrong. 42 isn't a code type that does anything on its own as either Gecko or Action Replay code. 803428F8 is the pointer to the player object.)

### Ice Mountain Bike Tricky
```
054F68BC 00000003
054F68C4 40000000
```
by retroben

Somehow looks great with the adjusted Y axis for correct looking visual representation.



## By me

### Unlock All Cheats
```
043a31d4 ffffffff
```

### Press Z for Level Select
```
04119d90 60000000
```
This shortens the normal button code to enable the level select feature. Just press Z before selecting Play Game on the title screen.

### No Save Confirmation
```
0412a97c 4bfbdd55
```
Selecting "Save" from the pause menu will save the game without asking if you're sure.

### Save Confirmation is Yes by Default
```
0012a983 00000000
```
When choosing Save, the cursor will be at Yes when the confirmation appears.

### Disable Pause Menu Voices
```
0412a904 60000000
0412a8c4 60000000
0412a95c 60000000
0412ba94 60000000
0412b8dc 60000000
0412b88c 60000000
0412b8b4 60000000
0412bd78 60000000
```

other places that call streamPlay from pause menu:
```
8012baa8
8012bad4
8012bb3c
8012bc54
8012bd50
8012bdcc
```

### D-Up to Change Game Speed
```
283398d2 00000008
82200000 803dea9c
86000000 01000000
86300000 fbffffff
84200000 803dea9c
e2000002 00000000
```
(cycles between 1x, 4x, 1/16x, 1/4x)

### Increase Climbing Speeds
```
023E8000 00003D4B
023E7F84 00003CC4
022A26A6 00001A84
```
First line controls speed for climbing walls. Second for climbing ladders. Third makes climbing down ladders the same speed as climbing up, since by default it uses a variable that's shared with many other animations and shouldn't be changed. You can adjust the values of the first two lines for different speeds; 3F00 will make them very fast.

### Debug Print on-screen
```
c6148b78 80137948
c62510cc 80137948
c6246e04 80137948
c61378a8 80137948
c213798c 0000000d
91410024 7d6802a6
91610068 3c60803e
8063bc14 80810008
80a1000c 80c10010
80e10014 81010018
8121001c 81410020
81610024 3c008028
6000f688 7c0803a6
4e800021 3c80803e
80a4bc14 7ca51a14
38a50001 90a4bc14
80a10068 7ca803a6
60000000 00000000
```
(re-enables a debug message display function. not compatible with other Debug Print code above)

#### Include Tricky debug print
```
c6148bc8 80137948
```
(use with above code. displays a lot of text.)

#### Include all OSReport messages
```
c607d6dc 80137948
```
(many of these aren't intended to show on screen so may be hard to read)

#### Show Loading Messages for All Objects
```
040559c8 60000000
```
(prints to OSReport console reason for loading/not loading each object)

### Set FOV
```
0400FC4C 60000000
043DC8A4 xxxxxxxx
```
default is 0x42700000, meaning 60.0

### Immortality
```
042AAA80 4E800020
```
(When your health reaches 0, it returns to 1.)

### Replace "Call Tricky" with "Decoy"
```
0231B57C 00000002
```
(doesn't change the text or icon. Does nothing, but plays unused voice clip.)

### Change Language
```
043DC9E4 0000000x
```
(0=English, 1=French, 2=German, 3=Italian, 4=Japanese, 5=Spanish)

### Force Japanese
```
04242F20 38600001
04242F24 4E800020
```
(changes language and Nintendo logo color; makes game reject non-Japanese memory cards. Middle option is "continue without using memory card".)

### Bypass "Not Same Memory Card"
```
0407EF5C 3B200000
0407F15C 3B200000
```
(allows to save after loading a save state)

### Unused Teleport Animation
```
283398D2 00000004
48000000 803428F8
58010000 000000B8
80000000 00000001
94010000 000008CA
E2000001 80000000
```
(press B to activate)

### Hide Items from Inventory
```
0231B1C0 00000096 water spellstone 1
0231B1D0 00000096 spellstone ?
0231B1E0 00000096 spellstone ?
0231B1F0 00000096 spellstone ?
0231B360 00000096 fire spellstone 1
0231B370 00000096 spellstone ?
0231B380 00000096 fire spellstone 2
0231B390 00000096 water spellstone 2
0231B3E0 00000096 fuel cells
0231B440 00000096 give scarabs
0231B450 00000096 cheat token 0
0231B460 00000096 cheat token 3
0231B470 00000096 cheat token 2
0231B480 00000096 cheat token 6
0231B490 00000096 cheat token 4
0231B4A0 00000096 cheat token 7
0231B4B0 00000096 cheat token 1
0231B4C0 00000096 cheat token 5
0231B530 00000096 Open Portal spell
0231B540 00000096 Staff Booster spell
```

### Fireproof
```
48000000 803428F8
DE000000 80008180
58010000 000000B8
DE000000 80008180
80000000 00000000
94210000 0000079C
E2000002 80000000
```
(touching fire still hurts, but you don't get set on fire)

### Always On Fire
```
48000000 803428F8
DE000000 80008180
58010000 000000B8
DE000000 80008180
80000000 42000000
94210000 0000079C
E2000002 80000000
```

### Walk Underwater
```
042AE8A8 60000000
```

### Faster Snow Bikes
```
043E5BE0 3F800000
043E5BE4 417D70A4
```
(Increases top speed and turning. Applies to Ice Mountain, player and opponents. Increase `41` up to `4F` for more speed, but may be unplayable. Falling out of bounds will crash the game.)


### Silly things
#### Scream Fox Adventures
```
0400BEA8 38600026
```
(last 4 digits are a [Sound Effect ID](Audio#Sound Effect IDs))

#### Character Blink Frequency
```
0403B43C 2C03xxxx
```
(default: 0x3DE; max: 0x3E7; lower values = more frequent blinks)

#### Eyes Roll Forever
```
04039784 38607FFF
```

#### Eyes Always Closed
```
042B097C 2C007FFF
```

#### Crazy Textures
```
04051348 4E800020
```

#### Nuclear Fireballs
```
043E3350 42666666
```
(only a visual change)

#### Chaos Mode
```
0401FFB4 48272E0C
```
(makes GameBits read random values)

#### Disable Tricky
```
04171BAC 4E800020
```
(Tricky will never spawn. No effect if he's already present. Makes the game impossible to complete, since he's needed in some places.)
