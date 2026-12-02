# Building the World

## The first map

The game started as one big script that built the whole map only when you pressed Play. So there was almost nothing to look at while editing.

- We split the scenery into its own scripts that run in order.
- Now the map can change without touching the fishing code.

> [!CAUTION]
> The first new map was built without showing a design. The creator didn't like it, and all that work was wasted.

The fix was simple: draw it first. The new idea was a **moonlit cove seen from inside a sea cave**, and the creator loved it.

## The cave

The cave was the hardest part to get right.

| Try | What happened |
|---|---|
| Big balls of rock | Lumpy, like a pile of potatoes |
| Strong purple and blue lights | Split the walls in two colours |
| Rock with moss | Looked like camouflage |
| One smooth, curved shape | Finally looked like a cave |

- We made an **original rock texture** with code: one image for colour, one for bumps, one for roughness.
- Leafy grass turned into **brown dirt** on steep walls, so we used rock there. All 1,382 wall spots checked.

> [!NOTE]
> Claude had only checked the view looking out to sea. The back wall looked much worse. Now every side gets checked.

## Lights and decorations

Moonlight, vines, seven glowing fish lanterns, an anglerfish sign, a weathered dock, buoys, mist, jumping fish and splashes.

| Problem | Fix |
|---|---|
| Decorations sunk into the sand | Measured the ground and lifted them |
| The dock flickered near the water | Thicker planks |
| The entrance sign looked blank | Swapped for the anglerfish sign |
| Tall mist looked wrong | Low mist, mountains easy to see |

## The ocean

The ocean took the most tries of anything.

1. **Bright lights:** washed out the colours and turned the dock blue.
2. **Glowing smoke:** you could see its straight edges from above.
3. **Glowing lines:** looked fake.
4. **A moving light pattern:** the creator liked it. Kept.
5. **See-through water:** wrong. The creator wanted dark, shiny water.

The shiny photo turned out to be on Studio's **highest** graphics, while our tests used Automatic. Same water, different settings.

> [!WARNING]
> We slowed the moving water down to lower the seizure risk, and **Less Motion** calms it more. It hasn't been medically tested, so we can't promise it's safe for everyone.

## The spawn

A big starfish spawn with wide wooden paths, rope, shells and three leaderboards.

- **Too busy?** Removed 80 small pieces.
- **Paths too narrow?** Made them much wider.
- **Too plain?** Added broken wood, paint, stakes and rope.
- **Starfish face looked off?** Gave it big shiny eyes, rosy cheeks and a small smile.

## The new dock

On 2 December the dock became **straight, with a round deck**. Octopuses, warm dark wood, gold glowing orbs and tan rope.

Then came buoys with anchor spikes, a seaweed net and a straighter beach.

## Making it run fast

> [!CAUTION]
> The seabed had almost **7,000** tiny pieces. Studio ran at just **16 FPS**.

| | Before | After |
|---|:---:|:---:|
| Seabed pieces | 7,000 | 500 |
| Frame rate | 16 FPS | **47 FPS** |

We merged the small pieces into bigger ones. But then the merged pieces **blocked casting**, because the fishing line hit them. The fix was to make them ignore the line.

> [!TIP]
> Any merged piece in the water now needs to ignore the fishing line.
