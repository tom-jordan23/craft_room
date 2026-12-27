# As-Built Observations

Drawn from the seven photos in [`photos/`](photos/INDEX.md), taken 2026-12-26 and 2026-12-27. The photos are 640 x 480 with no scale reference, so this records the room's shape and features. No dimension in `parametric/data/parameters.json` has been changed from them.

Compass directions assume the alcove is on the north wall, as the model does.

## What the room looks like

```
                 alcove                    sliding-door nook
              +----------+                 +---[slider]---+
              |  Yukon   |                 |              |
  +-----------+          +-----------------+              +---+
  | shelf  bench          bench  US Gen                       |
  |                                 cart     outside corner   = doorway
  |  (W)              main room                     east end  |  (E)
  |                                                           |
  +------+         +--------------------------+--[ ]--[ ]-----+
         |  south  |       solid wall          rough openings
         |   leg   |
         | hutch   |
```

Not to scale. Proportions are guesses.

### Seen directly

- **Alcove.** A recess in the north wall with a header across its opening. It holds the Yukon cabinet. Its walls are beige; the rest of the room is yellow.
- **Wall east of the alcove.** A flat wall section with a workbench and the US General cart. It ends at an outside corner.
- **East end.** The room continues past that corner. The end wall has a trimmed doorway to another room, with a refrigerator beside it. This stretch must be kept clear (user, 2026-12-27). The south wall here has two rough-framed openings that will become doors: the first to a bathroom, the second to Melissa's plant room.
- **Sliding-door nook.** North of the east end, a nook with shelves and a sliding glass door that leads out to the pool. Per the user (2026-12-27) it is not part of the craft room.
- **South wall.** A solid painted wall along the length visible in IMG_0230. It will stay a solid wall; the open south edge in the design docs is out of date (user, 2026-12-27).
- **South leg.** At the west end, a narrower leg runs south from the main room, with a lower ceiling. It is part of the craft room (user, 2026-12-27).
- **Ceiling.** Textured, with recessed lights and round supply registers. Several boxes are open with wires hanging. A boxed soffit drops at the east end on the south side.
- **Floor.** Grey, with protection paper taped down. A dark patch sits where the south leg meets the main room.
- **Outlets.** Three or four plates in the alcove, two plus one low on the outside corner, one near the green shelf, one in the nook.
- **Work in progress.** A drywall lift and sawhorses are in the room.

### Inferred, not confirmed

- **Alcove width is somewhere around 8 to 10.5 ft.** The 46 in. cabinet spans a little under half the back wall in IMG_0226, but it stands in front of that wall, so it looks larger than it is against it. The photo cannot separate the 96 in. in `parameters.json` from the 126 in. in `parametric/CLAUDE.md`.
- **The grey floor is painted or sealed concrete.**
- **The slider is on an exterior wall,** which agrees with the model's north exterior wall.

## Where the model disagrees with the photos

| Topic | Model says | Photos show | Effect |
|---|---|---|---|
| Alcove position | Bump-out at the east end of the north wall, x 264 to 360, flush with the east wall | A wall section, an outside corner and more room lie east of the alcove | Back-wall cabinet run, dust collector position and the east zones are placed against the wrong geometry |
| South side | `open_wall: south`, open for 30 ft | A solid wall, with a leg opening at the west end and two rough openings at the east end | Receiving, pack/ship and make-up air all assume an open south edge |
| Room outline | A 30 x 15 ft rectangle plus the bump-out | At least three more connected spaces: the south leg, the east end past the corner, and the slider nook | Total area and the kayak lane length are probably different |
| Ceiling | Uniform 96 in. (assumed) | A soffit at the east end and a lower ceiling in the south leg | Clearance for tall storage and sheet handling |
| Alcove use | Was the fume and finishing zone with exhaust through the north wall | Printer cabinet is there; no volatile work (decided 2026-12-25) | Rule and zone rewritten 2026-12-27. Finishing stations are unplaced, and the flow render still routes fumes through the bump-out |
| Exterior access | None modeled | A sliding glass door to the pool, in a nook next to the craft room | The nook is not part of the craft room; whether it can be used to bring materials in is not decided |

## Printer clearance in the alcove

A black unit hangs from the alcove ceiling above the left end of the Yukon in IMG_0226. Per the user (2026-12-27) it is a drywall lift and is not staying, so it does not limit the printer once removed. Until then, the gap under it is close to the 37.4 in. the printer needs.

## To measure

1. Alcove: width, depth, ceiling height, and height of the header.
2. Main room: length of the north wall west of the alcove, length of the wall section east of it, and room depth north to south.
3. East end: how far the room runs past the outside corner, and its width.
5. South leg: width, length and ceiling height.
6. Ceiling height in the main room, and the soffit's drop and footprint.
7. Rough openings and the east doorway: width and height of each.
8. Position of every outlet and switch, and which circuit each is on.

## Decided (user, 2026-12-27)

- **In the craft room:** the main room, the alcove and the south leg.
- **Keep clear:** the east end past the outside corner, where the refrigerator and the doorways are.
- **Not in the craft room:** the sliding-door nook to the pool.
- **South wall:** stays solid. Receiving, pack/ship and make-up air need a new plan, since all three assumed an open south edge.
- **Rough openings:** become doors to a bathroom (first) and Melissa's plant room (second). Which opening is "first" has not been pinned to the photo.

## Open questions

- How do sheet goods and long stock get into the room now that the south side is a wall?
