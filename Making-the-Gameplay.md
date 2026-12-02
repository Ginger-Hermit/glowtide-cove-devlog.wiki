# Making the Gameplay

## Casting

A rod that fits the hand, casting animations, and a ball that flies into the water.

| Problem | Fix |
|---|---|
| Clicking during a cast cancelled it | Clicking can't cancel anymore |
| No way to cancel | Space on PC, a Cancel button on phones |
| Space to cancel also jumped | Jump comes back after the cancel |
| Extra cancels carried over to the **next** cast | They don't anymore. 30 spam presses: fine. |
| The phone Cancel button covered Jump | Moved it up |
| Cancelling still played the full reel | A quick cancel that starts right away |

> [!CAUTION]
> The creator asked for **3 seconds between throws**. Claude shortened the wait for a bite instead, which starts **after** the throw. Wrong timer!

The fix was a real 3-second wait after each catch, lost fish or cancel.

## The catch bar

Fishing is meant to be relaxing, so the bar **fills by itself**. Clicking helps, and rarer fish take longer.

| Rarity | |
|---|---|
| ![Plain](https://img.shields.io/badge/-Plain-9aa5b1?style=flat-square) | Common |
| ![Shiny](https://img.shields.io/badge/-Shiny-7ef9ff?style=flat-square) | Uncommon |
| ![Glowing](https://img.shields.io/badge/-Glowing-3ddc84?style=flat-square) | Rare |
| ![Dazzling](https://img.shields.io/badge/-Dazzling-c9a7ff?style=flat-square) | Very rare |
| ![Fabled](https://img.shields.io/badge/-Fabled-ffd27e?style=flat-square) | Rarest |

- **Problem:** players could just spam-click.
- We tried a bubble idea. The creator found it annoying.
- **Fix:** click too fast and you see **"Slow down!"**, the bar turns red, and the fish can escape.

> [!TIP]
> On 3 December the bar got a little faster. The creator liked it.

## Settings

A hand-drawn settings menu with three tabs.

| Tab | What's in it |
|---|---|
| **General** | Music, sounds, splashes, skip and pick songs |
| **Appearance** | Menu colours, text size, see-through menus |
| **Accessibility** | Less motion, high contrast, easier font, sound captions |

> [!NOTE]
> Settings wouldn't load in Studio no matter what we tried. A screenshot showed why: Studio's access to saved data was turned off.

## Music

16 shuffled songs from **APM Music** on Roblox. Roblox says they're licensed for Roblox games. They're still copyrighted, so they can't be used anywhere else.

## The talking worms

Four worms live by the spawn. They sway, watch players walk past and fall asleep when no one is near.

**JojoFluffy** can talk, with a teal chat box.

| The creator didn't like | So we made |
|---|---|
| Spotted skin | Cloth-like skin |
| Worms popping in and out | Sandy burrows |
| Roblox's gray button | A custom button |
| A plain chat box | A teal chat box |

## Leaderboards and the store

- Leaderboard tabs for **weekly** and **monthly** scores. Real scores are coming.
- A **wooden plank store**. No items yet.
