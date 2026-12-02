# Security and Saving

## Security review

Before adding saved coins and real leaderboards, we read through every active game script.

> [!TIP]
> **Good news:** the server controls coins, prices, fish and rods. Players can't just give themselves coins.

| Found | What we did |
|---|---|
| Some checks trusted the player's device too much | Stronger movement and fishing checks |
| Players could flood the server | Limits on messages |
| Errors or leaving at a bad time caused problems | Better cleanup |
| The main script sat in the wrong folder | Moved to a server-only folder |

In a test, a fake teleport across the map got pulled back, and fake clicks didn't catch any fish.

> [!IMPORTANT]
> No game can block every cheat. The exact checks stay private.

## Saving progress

What saves: **coins, rods, unsold fish and the Catch Book.**

- It saves regularly, and when you leave.
- It stops two servers from changing the same save at once.
- If loading fails, you can still play, but that visit won't save. That protects your old save.

| Test | Result |
|---|---|
| Fake save checks | **11 / 11** passed |
| Rejoining, crashes, outages | Passed with fake storage |
| Real Roblox saves | Not tested yet |

> [!WARNING]
> After a server crash, players may wait up to about two and a half minutes for their save.

## A separate test game

The creator made a private copy of the game just for testing. Its saves are separate, so tests can't touch real players.

> [!NOTE]
> Changes don't copy between the two games, so we always check which one is open before saving.
