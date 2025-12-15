There are 8 Cheat Tokens, none of which unlock actual cheats. Each token, when placed in the well, sets a [GameBit](GameBits) and displays a message.

# Where and What
Collected Bit|Used Bit|Unlocked Bit|Text ID|Unlocks|Location
-------------|--------|------------|-------|-----------|--------
0DDC|0F34|0DE5|0524|Display Credits|ThornTail Shop
0DE2|0F3A|0DEB|0524|Sepia GFX Mode|Cape Claw
0DDE|0F36|0DE7|0524|Music Test|Ice Mountain
0DDD|0F35|0DE6|0571|Dinosaur (see below)|Moon Mountain Pass
0DE0|0F38|0DE9|056E|nothing|LightFoot Village
0DE3|0F3B|0DEC|056F|nothing|Ocean Force Point
0DDF|0F37|0DE8|0570|nothing|Volcano Force Point
0DE1|0F39|0DEA|0572|nothing|SnowHorn Wastes
0DE4|0000|0DED|0000|nothing|Nowhere (unused token)

- Collected Bit: Whether the token has been collected.
- Used Bit: Whether the token has been used. (Removes it from the inventory.)
- Unlocked Bit: Also set when the token is used; never read?
- Text ID: Which text is displayed.
- Unlocks: Which cheat is unlocked.
- Location: Where the token is found.

The "Unlocked" bits seem to be unused, as there's a separate field in the save file used to track which cheats are unlocked. (Offset 0x10 in the global save settings.) This field is one byte with the bits:

- 0x01: Show Credits
- 0x02: Sepia Mode
- 0x04: Music Test
- 0x08: Dino Language
- 0x10: Unused 1
- 0x20: Unused 2

The functions responsible for accessing this field mask the value with 0x3F, implying there were originally 6 cheats.

Since the unlock flags are stored in the global settings (separate from individual save files), unlocking cheats on any file unlocks them for all files. Unlocking them a second time does nothing.

# Texts
The first 3 display the message "Cheat Activated".

The others are:

## 0x56E (LightFoot Village token)
    The Well looks into your future...
    A friend who has left, still cares about you.
    The bond of your friendship still remains.
    He will soon appear before you.
    And you should accept him with all your heart.

## 0x56F (Ocean Force Point token)

    The Well looks into your future...
    There is sorrow ahead.
    A close friend does not have much time left.
    It will be hard to accept but you will grow.

## 0x570 (Volcano Force Point token)
    The Well looks into your future...
    Fox...I can see you have matured into a strong leader.
    I am always there with you.
    Never give up...Trust your instincts...My son...

## 0x572 (SnowHorn Wastes token)
    The Well looks into your future...
    His Life-Force is strong. His existence is like a virus.
    I can hear his breath in every corner of space.
    He will not only use the evil heart of others.
    But can also corrupt those that are good.

## 0x571 (Moon Mountain Pass token)
This token behaves differently depending what language the game is running in. In Japanese, it displays the message:

- 井戸の底から声が聞こえる…
- … … … …
- おぬしはあの娘と出会う運命だったのじゃ。
- お前たちが力を合わせる事によって
- いずれこの宇宙に
- 大いなる平和をもたらすじゃろう……
- 今はピンとこんかもしれんがな…。

Rough translation:

- I hear a voice from the bottom of the well...
- ... ... ...
- You were destined to meet that girl.
- By joining forces,
- you will one day bring great peace to this universe...
- It may not ring a bell right now, but...

In other languages, it unlocks the Dinosaur Language cheat, and displays the "Cheat Activated" text (the ID is overridden). This cheat can't be unlocked when playing in Japanese, probably because it wouldn't do anything for Japanese text.

(TODO: how do the other European languages/the EU releases handle this? There are claims online that some have one and some have the other.)

The corresponding (unused) English text for this ID is:

- The Well looks into your future...
- You are meant to be together. It was your destiny.
- Together as one, you will bring peace.

# Unused Things

The tables for Collected Bit and Unlocked Bit have 9 entries; the tables for Used Bit and Text ID have only 8. A theoretical 9th token would read unrelated data following the table, which happens to be zero in both cases.

