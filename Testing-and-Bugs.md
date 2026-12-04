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

## The second test marathon (4 December)

The second big round. Same rule as before: find bugs first, fix them after, then test again.

> [!NOTE]
> Most of this was still scripted in Studio. Things that need a real person, a real phone or a real controller are marked **not tested**.

### What we checked

| Area | What we did | Result |
|---|---|:---:|
| Reading the code | Every server script and the main player scripts, line by line | No game-breaking bugs |
| Every rarity | A full catch of each one, from Plain up to Fabled | All caught |
| Every rod | A full catch with each of the 4 rods | All caught |
| The dock | Casting from every side, both ladders, the beach | All work |
| 25 catches in a row | Watching for leftover junk and memory creeping up | Nothing grew |
| Dying | 3 respawns in a row | Rod and Fish Book come back every time |
| Speed cheating | A fake speed boost | Pulled straight back |
| Staff tools | 21 broken or silly commands, like banning yourself | All blocked, nothing changed |
| Settings | Junk values, then 300 messages at once | All ignored, no errors |
| Fish Book | 37 fish in the book | Right tabs, nothing cut off |
| Hours board | Waited 6 minutes | Counts every minute, board updates |
| Leaving mid-catch | Kicked out halfway through a fish | Save finished, could rejoin at once |
| Save limits | How often the game reads and writes saves | Safely under Roblox's limit |

### Bugs found and fixed

| # | Bug | Size | Fixed? |
|:---:|---|---|:---:|
| 1 | After the first cast, you held the rod like a spear for the rest of the visit | Medium | Yes |
| 2 | Better rods were not faster: every rod waited about 3 seconds for a bite | Medium | Yes |
| 3 | On very bad internet, almost every fish got away | Medium | Yes |
| 4 | With a controller, there was no easy way to change Fish Book tabs | Medium | Yes |
| 5 | Hiding your name tag didn't always stick | Small | Yes |
| 6 | Buttons sat right at the edge of a TV screen | Small | Yes |
| 7 | Two future rarities would have landed in the wrong Fish Book tab | Small | Yes |

> [!TIP]
> **Rod speed after the fix:** Stick about 3s, Wood 2.2s, Steel 1.8s, Golden 1.1s to get a bite.

### The spear bug

The game remembers what you're doing: casting, reeling or cancelling. After a cast it never went back to "nothing". The normal pose, rod tilted up, only shows when you're doing nothing. So after your first cast, you held the rod straight out for the rest of the visit.

> [!TIP]
> One missing reset. Now the pose comes back after a catch, a lost fish or a cancel.

## The lag test

We faked six kinds of internet, from fiber to terrible.

| Connection | Ping | Fishing | Walking |
|---|---:|---|---|
| Fiber | 27 ms | Fine | Smooth |
| Home Wi-Fi | 73 ms | Fine | Smooth |
| Phone 4G | 124 ms | Fine | Smooth |
| Australia | 237 ms | Fine | Smooth |
| Bad 3G | 382 ms | Fine | Smooth |
| Terrible | ~700 ms | **Almost every fish lost** | Smooth |

**Why the terrible one failed:** when you hit the target, it jumps somewhere new. On a very slow connection you still see the old spot for about half a second. Tapping what you can see counted as a miss, and two misses lose the fish.

**The fix:** a tap on the old spot, right after it moves, isn't a miss anymore. It isn't a hit either, so it doesn't help anyone cheat.

| Terrible internet | Fish caught |
|---|:---:|
| Before the fix | about **0 / 4** |
| After the fix | **4 / 6** |

> [!WARNING]
> **A sneaky one:** the fake Australian lag from an earlier test was still switched on in Studio. So some earlier tests that day ran laggy without us knowing. Now the lag setting gets checked before and after every test.

## The controller test

| Button | Job | Result |
|---|---|---|
| A | Cancel a cast | Works, and doesn't make you jump |
| R2 | Reel the catch bar | Works, no extra cast afterwards |
| D-pad left / right | Change Fish Book tabs | Did nothing before, **now works** |
| R2 | Cast | **Not tested** (Studio can't fake a real controller for this) |

> [!NOTE]
> Studio won't let tests press a real controller button, so some of this needs a real controller.

> [!NOTE]
> **Needs real people:** clicking through the menus, two or more players at once, the AFK rejoin, casting with a real controller, and the frame rate on a real phone. Studio slows to 15 FPS when its window is in the background, so it can't measure that.