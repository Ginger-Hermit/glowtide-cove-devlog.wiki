# Testing and Bugs

> [!NOTE]
> Most tests used scripts to do the clicking. A scripted pass isn't the same as a real player passing.

## The Australia test

Lots of players are far from Roblox's servers. So we faked a slow connection, like playing from Australia, plus a lag spike.

| Test | Fish caught |
|---|:---:|
| Slow connection | 3 / 3 |
| Plus a lag spike, **before** the fix | **0 / 3** |
| Plus a lag spike, **after** the fix | **3 / 3** |

**Why it failed:** the spike bunched normal clicks together, so they looked like spam.

## The big bug hunt (1 December)

Six rounds, most important first.

| Round | What we tested |
|---|---|
| 1 | Fishing: cast, catch, lose, cancel, every rarity |
| 2 | Coins and saving |
| 3 | Menus and first join |
| 4 | The map: snags, gaps, escaping |
| 5 | Staff tools and cheating |
| 6 | Phones, controllers and slow internet |

### Bugs found

| # | Bug | Size | Fixed? |
|:---:|---|---|:---:|
| 1 | Lag ate some normal clicks | Big | Yes |
| 2 | Staff could use tools on the owner | Big | Yes |
| 3 | Staff could use tools on each other | Medium | Yes |
| 4 | Fish Book buttons tiny on sideways phones | Medium | Yes |
| 5 | Steady fast clicks got wasted | Small | Yes |

### Trying to escape

We walked into every wall at many angles, climbed rocks for 22 seconds and jumped everywhere.

> [!TIP]
> Nobody got out. The highest jump reached a spot once and could never be repeated.

### The "dumb kid" test

198 random actions in 12 seconds: casting, cancelling, tapping, jumping, swapping tools, running off the dock mid-catch, dying three times in a row.

> [!TIP]
> Nothing broke. Fishing still worked right after.

## Phones and consoles

Tested in Studio, not on real devices yet.

| Device | Result |
|---|---|
| iPhone | Buttons fit. Fish Book buttons were too small, now fixed. |
| Galaxy phone | Same fix |
| iPad | Fits |
| Xbox / PS5 | Cast and cancel work. Some text is small on a TV. |
| Slow 3G | Catches work. Casting takes about half a second. |

> [!WARNING]
> The map has a lot of detail. It still needs a real low-end phone test.
