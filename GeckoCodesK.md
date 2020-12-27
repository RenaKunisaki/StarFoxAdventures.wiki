# Gecko Codes for Kiosk Demo Version

## Useful Things
### Disable Time Limit
(by Rena)
```
04022630 60000000
```
Normally the game resets after 45 minutes. This code prevents that.

### Bypass Ice Mountain Reset
(by Rena)
```
041a46d8 38000000
```
Prevents forced game reset at end of Ice Mountain.

### Bypass Forced Resets
(by Rena)
```
0411A50C 4E800020
041a46d8 38000000
0420d184 38600002
0420d18c 38600002
0420d20c 38600002
0422ee24 3800003A
0422ef7c 42800228
0422fe1c 4280072C
04293fd8 38000001
042a8c1c 38000001
042ab26c 38000001
042acbb4 38000001
042ac8e4 38000001
042acce8 38000001
042ace28 38000001
042ae780 428001AC
042b080c 38000000
```
(experimental; may prevent some intended resets/warps; includes Ice Mountain)

### Fix WarpStone
(by Rena)
```
0420d208 60000000
0420d20c 38600002
```
Makes him warp to Ice Mountain instead of title screen.

old version:
0420d418 38600002
Makes him warp you to Ice Mountain instead of back to ThornTail Hollow. Might interfere with cases where you're actually supposed to go to the hollow.


### Double Game Speed
(by Rena)
```
043c8674 42f00000
```

### Hold X on Controller 3 to Speed Up Game
(by Rena)
```
043c8674 42700000
2832890A 00000400
043c8674 43340000
E2000001 00000000
```

### Hold Y on Controller 3 to Levitate
(by Rena)
```
2832890A 00000800
48000000 8032f690
14000028 40000000
E2000001 00000000
```


## Cheats
### Infinite Money
(by Rena)
```
0038cec4 0000007f
```

## Debug
### Debug Print
(by Rena)
```
c6142428 8007ce08
c2132d8c 0000000d
91410024 7d6802a6
91610068 3c60803c
80635614 80810008
80a1000c 80c10010
80e10014 81010018
8121001c 81410020
81610024 3c008028
6000d158 7c0903a6
4e800421 3c80803c
80a45614 7ca51a14
38a50001 90a45614
80a10068 7ca803a6
60000000 00000000
```

#### Remove date code
(by Rena)
```
04022678 60000000
```
(removes the "dino_np_internalUTD_090502_1900" displayed when debug print is on)

### Map Debug
(by Rena)
```
0405954c 38000001
```
Displays map cell coordinates. Possibly also renders debug geometry.

### Enable All Controllers
(by Rena)
```
040147CC 2C030003
```
Enables some debug functions using controller 3.


## Unused Things
### New Game Start in Animtest
(by Rena)
```
062b3718 0000000c
c6146000 c2fe7511
c694a200 00000000
```
New game will start in a test map.
