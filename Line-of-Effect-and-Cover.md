# Line of Effect and Cover

These answer the questions Draw Steel asks constantly: can this creature see that one, does the target have cover, is that square concealed. They use Foundry's own sight walls, then add the things Foundry doesn't know about: height, creatures that block line of effect, low cover walls and objects, burrowing, and concealing areas.

To target a creature or object you need line of effect to it, and any solid object that completely blocks it takes that away (*Heroes* p. 76). A target has cover when at least half its form is blocked from you (*Heroes* p. 276).

## How a check is made

A creature looks from the centre of its space by default. With the `trueDrawSteelLos` config on, it looks from each corner of its space instead, and the best result counts.

It looks at points in the target's space: the centre and four corners of each square the target covers (only the corners, with `trueDrawSteelLos` on). The `loeCornerMode` config moves those corner points: `'restrictive'` pulls them 10% of a square inward, `'normal'` leaves them on the corners, and `'generous'` pushes them 10% outward. In `'normal'` and `'generous'`, a corner point is pulled back to the `'restrictive'` position when a sight wall lies between the centre of its square and a point just past the corner, so it never looks through the wall it sits against. When cover is judged in height, low cover walls pull corners back the same way.

### Height

With the `lineOfEffect3d` config on, which is the default, every line also runs at two heights: from the bottom and the top of the viewer's space to the bottom and the top of the target's space. The line is clear when any of those pairs is clear. A creature's space is as many squares tall as its size, at least 1, or as its token's depth when that is more.

`loeCornerMode` moves the bottom and top the same way it moves corners. In `'normal'` and `'generous'`, when the point just past the bottom or top is inside the ground, a floor or solid terrain, that height is pulled back 10% inside the space, so a creature standing on a floor looks from just above it.

In height, a line is blocked by:

- A wall that blocks sight, between its bottom and its top only. See [Grid and Walls](Grid-and-Walls#wall-heights) for where wall heights come from; a wall with no height reaches endlessly up and down.
- A Foundry floor that restricts sight, such as a **Define Surface** region with **Restricts Sight** on.
- A solid block from the [Terrain](Terrain) region behavior.

A wall with the Draw Steel system's **Blocks Line of Effect** option unticked never blocks a line. A line passes one limited sight wall, as in Foundry, and a second one on the same line blocks it. Creatures that block line of effect block at any height.

With `lineOfEffect3d` off, the checks are flat: sight walls block at every height, and floors and terrain are ignored.

### The system's own check

CTLib replaces the Draw Steel system's line of effect check with `hasSightToToken`, so the system's flanking and Taunted checks use it too.

Flanking needs allies adjacent to the same enemy and on opposite sides or corners of its space (*Heroes*, Flanking). With the `flanking3d` config on as well, CTLib answers both in height: a flier high above an enemy is not adjacent to it and doesn't flank it, while creatures above and below a flier are on opposite sides of it and do.

## Tokens

| Function | Returns |
|---|---|
| `hasSightToToken(from, to, { shift })` | `true` when any line from `from` reaches any point of `to` past walls, floors, solid terrain and blocking creatures, and burrowing or a range cap doesn't stop it. `shift` `{ x, y }` moves the viewer's origin, for asking "what if it stood there". |
| `hasCover(from, to, { origin })` | `true` when `to` has cover from `from`: at least half of the squares it fills are at least half hidden, by walls, blocking creatures, low cover walls or cover giving objects. `false` when `from` has no line of effect to `to`. |
| `visibleTargetCorners(from, to)` | How many corners of `to`'s space `from` can see, 0 to 4. |
| `sightLinesToToken(from, to, { all, shift })` | The lines themselves, for drawing: one per target point, the first clear line if there is one, else the first blocked one. With `all: true`, every origin to every point. |

In height, `hasCover` checks each corner of each square at the top and bottom of the target's space, and a low cover wall hides only what is below its cover height (see `coverWallHeight` in [Grid and Walls](Grid-and-Walls#wall-heights)).

`origin` is a square `{ x, y, z }` in grid squares, with `z` the height of its bottom. `hasCover` then judges cover from that square instead of from `from`'s space, for an area that starts there, and skips the line of effect and range cap checks between `from` and `to`. `from` is still the creature whose allies and enemies decide who blocks.

`visibleTargetCorners` and `sightLinesToToken` are flat: they don't count height.

Each line from `sightLinesToToken` is `{ from, to, blocked, hit, cell, sample }`, where `hit` is `{ t, x, y }`, the point where it stopped. A blocked line may also carry `blockedBy` (the blocking creature's name), `capped` (stopped by a range cap) or `burrowed` (stopped by the ground).

## Who can be targeted

`getValidTargets(caster, targetType, range, options)` lists the tokens on the canvas an ability from `caster` could target.

| Argument | What it means |
|---|---|
| `targetType` | Draw Steel's target type: `'creature'`, `'ally'`, `'enemy'`, `'object'`, `'creatureObject'`, `'enemyObject'`, `'selfOrAlly'`, `'selfOrCreature'` or `'selfAlly'`. Allies and enemies are told apart by token disposition, and objects are the defeated. |
| `range` | In squares, measured the Draw Steel way between the two spaces, counting the height between them (see `tokFootprintDist` in [Grid and Walls](Grid-and-Walls)). `0` means no limit. |
| `excludeSelf` | Leave the caster out. |
| `checkLOS` | Only tokens the caster has line of effect to. |
| `opening` | With `checkLOS`, also keep a token the caster has no line of effect to when `openingPath` finds a way to it. |
| `respectHidden` | Leave out tokens hidden from the caster. |
| `shift` | `{ x, y }` in pixels, to check from a position the caster is not in yet. |

Burrowing is always checked, so a creature buried out of reach is never a valid target. Whether a token is hidden comes from whichever module runs stealth, through the `isHiddenFrom` service (see [Config and Services](Config-and-Services)). With no such module, nobody is hidden.

`openingPath(caster, target, range)` finds a way for an effect to reach `target` through openings as narrow as one square: a path of squares from the caster's square to the target's space, stepping to any of the eight neighbours that no movement wall separates, at most `range` steps (10 when `range` is 0). It returns the squares as `{ i, j }` grid offsets, row then column, or `null` when there is no such path. [Pickers](Pickers) can draw it with `setPickerPath`.

## Squares

For checks against an empty place rather than a creature, such as where someone could hide. Grid coordinates are squares, not pixels; see [Grid and Walls](Grid-and-Walls). These are flat.

| Function | Returns |
|---|---|
| `hasSightToSquare(from, gx, gy)` | `true` when `from` can see any corner of the square. |
| `visibleSquareCorners(from, gx, gy, w = 1, h = 1)` | How many corners of the area `from` can see. |
| `footprintCoverCells(from, gx, gy, w = 1, h = 1)` | `{ blocked, total }`: how many squares of the area are at least half hidden. |
| `coveredInSquare(from, gx, gy, w, h, regions)` | `true` when a creature of that size there would have cover or concealment from `from`. |
| `seenPlainlyInSquare(from, gx, gy, w, h, regions)` | The opposite: in view with neither. |
| `atLeastHalfBlocked(visible, total)` | The rule both use: `visible * 2 <= total`. |

## Concealment

| Function | Returns |
|---|---|
| `concealingRegions()` | Scene regions that conceal: visible, with an enabled Combat Tools status effect behaviour that applies magical or mundane concealment, or invisibility. |
| `squareIsConcealed(gx, gy, regions)` | Whether the square's centre lies in one. Pass `regions` from `concealingRegions()` when checking many squares. |

## Burrowing

A creature is burrowing when it has the `burrow` status. How deep it is comes from the ground height under it, which is 0 unless Terrain Designer is active and has raised that square.

| Function | Returns |
|---|---|
| `isBurrowing(token)` | Has the `burrow` status. |
| `groundElevation(token)` | The ground height under the token. |
| `burrowDepth(token)` | How far below the ground it is, 0 when not burrowing. |
| `isCompletelyBeneath(token)` | Burrowing at least as deep as it is tall. |
| `touchesGround(token)` | Burrowing, but no deeper than it is tall. |
| `isOnGround(token)` | Standing exactly at ground height. |
| `burrowAdjacent(a, b)` | Within one square of each other and within 1 of each other's elevation. |
| `burrowBlocksLineOfEffect(from, to)` | Whether the ground between them blocks line of effect. Always `false` when the `stealthSystemEnabled` config is off. |

## What creatures and walls carry

Creatures and walls change these checks through flags under CTLib's own scope, `draw-steel-ctlib` (exported as `CTLIB_SCOPE`). Combat Tools writes them from its sheet and wall options, and an Active Effect can set the actor ones with a change key such as `flags.draw-steel-ctlib.loe.rangeCap`.

Older content kept them under Combat Tools' scope, `draw-steel-combat-tools`. CTLib still reads those when its own are missing, so effects in compendiums built before the change keep working. `ctlibFlag(doc, key)` reads a flag the same way, CTLib's scope first.

| Flag on the Actor | Read by | Meaning |
|---|---|---|
| `loe.blocksForEnemies` | `loeBlockersFor(from, to)` | The creature blocks line of effect for creatures of another disposition. |
| `loe.rangeCap` | `loeRangeCap(token)`, `loeRangeBlocked(from, to)` | This creature only sees creatures closer than that many squares. |
| `loe.grantsCoverBehind` | `grantsCoverBehind(token)` | Creatures behind it have cover. |
| `loe.coverGrantsImmunity` | `grantsCoverImmunity(token)` | Allies it gives cover to gain damage immunity, see below. |
| `cover` | `tokenCoverMode(token)` | `'none'`, `'low'` or `'full'`. Unset, objects count as `'low'` and everything else as `'none'`. `'full'` blocks line of effect like a wall. |

| Flag on the Wall | Read by | Meaning |
|---|---|---|
| `lowCover` | `wallGrantsCover(wall)` | The wall gives cover without blocking sight. In height, it covers up to half a square below its top. |

`coverObstaclesFor(from, to)` gathers the low cover walls and cover giving creatures for a check, and `segmentBlockedByCover(a, b, obstacles)` tests one line against them. `fullCoverBlockersFor(from, to)` lists the creatures in full cover mode. `LOE_KEY` and `COVER_KEY` hold the flag names.

### Cover that grants immunity

| Function | What it does |
|---|---|
| `coverImmunityGrantor(source, target)` | The creature giving `target` cover from `source` that grants immunity, or `null`. |
| `armCoverImmunity(actor, source)` | Gives `actor` an effect with damage immunity equal to that creature's highest characteristic, or switches the effect off when there's no such cover. |
| `disarmCoverImmunity(actor)` | Switches the effect off. |
| `highestCharacteristic(actor)` | The actor's highest characteristic score. |

## Walls and sight, underneath

| Function | Returns |
|---|---|
| `segmentBlocksSight(from, to)` | Whether a sight wall crosses the line between two canvas points, at any height. |
| `sightBlockPoint(from, to)` | Where the first sight wall crosses it, `{ t, x, y }`, or `null`. |
| `loePullBlocked(from, to)` | Whether a sight wall or a low cover wall crosses it: the test that pulls corner points back. |
| `sightSamplePoints(token)` | Every point the checks look at in a token's space. |
| `sightOriginPoints(token, { shift })` | The points a token looks from. |
| `refreshLoeCornerMode()` | Re-reads `loeCornerMode`. Call it when you change that setting mid-session. |

## Height, underneath

The pieces the height checks are built from. Points `a` and `b` are canvas positions in pixels; `za` and `zb` are heights in squares. Functions that say how far along a line it stops give a fraction from 0 at `a` to 1 at `b`.

| Function | Returns |
|---|---|
| `tokenColumn(token)` | `{ z, d, heights, level }`: the bottom of the token's space and its height, in squares, the two heights its lines run from, and its Foundry level. |
| `lineBlocked3d(a, b, from, to)` | Whether every pair of heights between `a` and `b` is blocked. `from` and `to` are columns from `tokenColumn`, or any `{ heights, level }`. |
| `firstBlock3d(a, b, za, zb, { level, hits })` | How far along the line from height `za` to `zb` the first wall, floor or solid block stops it, or `null`. Pass `hits` from `lineHits(a, b)` when testing one line at several heights. |
| `lineHits(a, b)` | The sight walls the line crosses, in order, as `{ t, wall, limited }`, leaving out walls with **Blocks Line of Effect** unticked. |
| `segmentBlocked3d(a, b)` | Whether a line between two points `{ x, y, elevation, level }` is blocked, with `elevation` in the scene's units. |
| `segmentHit3d(a, b)` | The same, as how far along it stops, or `null`. |
| `coverWallHit3d(a, b, za, zb, walls)` | How far along the line first passes one of `walls` below its cover height, or `null`. |
| `segmentCoverHit3d(a, b)` | The same against every low cover wall in the scene, for points with `elevation`. |
| `adjacent3d(a, b)` | Whether two tokens' spaces touch, by a face, an edge or a corner, without overlapping. |
| `opposite3d(a, target, b)` | Whether the line between the centres of `a`'s and `b`'s spaces passes through opposite sides or corners of `target`'s space. |
| `resetLineOfEffect3d()` | Drops the cached wall heights and terrain. CTLib calls it whenever walls, regions, levels or the scene change. |

`LOE_CORNER` is `0.05`, how far inside a square's bottom and top an `origin` square's heights sit in `hasCover`.

## Related Pages

- [Terrain](Terrain)
- [Grid and Walls](Grid-and-Walls)
- [Config and Services](Config-and-Services)
