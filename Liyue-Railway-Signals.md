# Liyue Railway Signals

## Light Signals

Liyue light signals are used to indicate entry information, and don't carry speed limit information themselves. Along with these light signals are simply speed **recommendations**.

**In fact, this is not used in current GTCS prototype right now.**

This signal plan is proposed by Zhongli. If you know Chinese, you can directly read following GIF images:

![Hauptsignale](https://steambird1.github.io/app/zusatz/ly_haupt.gif)

![Vor- und rangier- signale](https://steambird1.github.io/app/zusatz/ly_vor_und_rangieren.gif)

If you don't know Chinese, I'll use a table to describe this:

### Main Signals

When there are more than two blocks free, the upper green lantern is lit, and the lower two lanterns (green for the left and white for the right) describes how many blocks are free.

| Number of free blocks | Indication |
| :-: | :-: |
| 4 or more | Steady green and steady white |
| 3 | Flashing green |
| 2 | Flashing white |

When there is only one block free, an amber light is lit instead.

When the block is not permitted to enter, a red light is lit, and if proceeding in sight is allowed, an additional amber light is lit.

A block directing to diverging track, when calculating the number of free blocks, will be considered unavailable (red light) block.

To indicate diverging track, in case of more than 1 block free, an additional yellow light is lit. The only exceptions are:

- For one block clear into diverging track (*like double-yellow light in reality*), steady yellow and steady green is used.
- If the diverging track is configured towards another side after turning once (i.e., instead of going back to the main line), a flashing yellow and steady green is used (*like double-green exit signal in reality*).

### Announcement Signals

The announcement signals, as its name, announces what the next main signal is in case of low visibility.

| Announcement aspect | Main aspect |
| :-: | :-: |
| Steady green | Green |
| Flashing green | Red; Red and Yellow |
| Steady yellow | Yellow |
| Flashing yellow | Green and Yellow |

### Shunting Signals

Shunting signals are relatively simple. Their meanings are:

- A red for stop;
- A white for proceed forward;
- A blue for proceed backward;
- Flashing lights for slower.

## Cab Signals

**In GTCS prototype, there are cab signals.**

For cab signal introduction refers to [this](https://www.sh1.org/zhongguo/sc.htm), which I believe is comprehensive enough for understanding this prototype.