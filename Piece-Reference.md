# 📋 Piece Reference

All the pieces of the build wheel, with their size, where they go, their tiers, class names, costs and health. The data comes from the game files.

- Each cost is for that step only.
- Nails and wire are in italics. They are free by default (`Pieces.FreeMaterials`).
- Bastion costs use the default recipe, blocks (`Pieces.ConcreteRecipeType` set to `0`).
- The id after each name is what `DisabledPieces` uses. The class names are for `CostOverrides`, `types.xml` and admin tools.
- Tiers are listed in upgrade order. When a step has two options, like bastion or reinforced on a door, both are listed.

### 🔗 Groups

- [Foundations and floors](#foundations-and-floors)
- [Walls](#walls)
- [Doors, gates and hatches](#doors-gates-and-hatches)
- [Window covers](#window-covers)
- [Roofs](#roofs)
- [Stairs and ladders](#stairs-and-ladders)
- [Compound](#compound)
- [Fences](#fences)
- [Hangars, helipad and tower](#hangars-helipad-and-tower)
- [Base, territory and signs](#base-territory-and-signs)


---

## Foundations and floors

### Triangular foundation (`FOUND3`)

- **Size:** 4 m triangle
- **Where:** Open ground or the edge of another foundation.

A triangle: 60° corners and towers.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FOUND3_HOLO` | free | 100 |
| frame | `BSBB_FOUND3_FR` | 3 planks, *6 nails* | 500 |
| logs | `BSBB_FOUND3_T1` | 4 logs, 7 planks, *26 nails* | 2500 |
| armored | `BSBB_FOUND3_T2` | 8 metal sheets, *30 nails*, *2 wire rolls* | 5000 |
| bastion | `BSBB_FOUND3_T3` | 3 concrete blocks, 4 cement bags, *2 wire rolls* | 9000 |

### Stilted foundation (`FOUND4`)

- **Size:** 4 × 4 m
- **Where:** Open ground or the edge of another foundation.

The legs reach down to the ground by themselves. Next to another foundation it extends the base, flush.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FOUND4_HOLO` | free | 100 |
| frame | `BSBB_FOUND4_FR` | 3 planks, *6 nails* | 500 |
| logs | `BSBB_FOUND4_T1` | 4 logs, 7 planks, *26 nails* | 2500 |
| armored | `BSBB_FOUND4_T2` | 10 metal sheets, *40 nails*, *2 wire rolls* | 5000 |
| bastion | `BSBB_FOUND4_T3` | 3 concrete blocks, 5 cement bags, *2 wire rolls* | 9000 |

### Triangular floor (`FLOOR3`)

- **Size:** 4 m triangle
- **Where:** The top edge of a wall: it is the floor of the next storey.

Triangular floor, above a triangular foundation.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FLOOR3_HOLO` | free | 100 |
| frame | `BSBB_FLOOR3_FR` | 3 planks, *6 nails* | 500 |
| logs | `BSBB_FLOOR3_T1` | 4 logs, 7 planks, *26 nails* | 2500 |
| armored | `BSBB_FLOOR3_T2` | 4 metal sheets, *16 nails* | 5000 |
| bastion | `BSBB_FLOOR3_T3` | 2 concrete blocks, 2 cement bags | 9000 |

### Floor (`FLOOR4`)

- **Size:** 4 × 4 m
- **Where:** The top edge of a wall: it is the floor of the next storey.

4 × 4 floor on top of the walls: the next storey.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FLOOR4_HOLO` | free | 100 |
| frame | `BSBB_FLOOR4_FR` | 3 planks, *6 nails* | 500 |
| logs | `BSBB_FLOOR4_T1` | 4 logs, 7 planks, *26 nails* | 2500 |
| armored | `BSBB_FLOOR4_T2` | 6 metal sheets, *24 nails* | 5000 |
| bastion | `BSBB_FLOOR4_T3` | 2 concrete blocks, 3 cement bags, *1 wire roll* | 9000 |

### Stairwell floor (`FLOORSTAIR`)

- **Size:** 4 × 4 m with stairwell
- **Where:** The top edge of a wall: it is the floor of the next storey.

The floor with the well for the stairs coming up from below.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FLOORSTAIR_HOLO` | free | 100 |
| frame | `BSBB_FLOORSTAIR_FR` | 3 planks, *6 nails* | 500 |
| logs | `BSBB_FLOORSTAIR_T1` | 4 logs, 7 planks, *26 nails* | 2500 |
| armored | `BSBB_FLOORSTAIR_T2` | 5 metal sheets, *20 nails* | 5000 |
| bastion | `BSBB_FLOORSTAIR_T3` | 2 concrete blocks, 3 cement bags | 9000 |

### Fake Floor (`FAKEFLOOR`)

- **Size:** 4 × 4 m · 1.20 × 1.19 hatch
- **Where:** Where a floor goes: on the wall tops or next to another floor.

A common floor with a hidden hatch. To climb back from the room below you need a ladder.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FAKEFLOOR_HOLO` | free | 100 |
| frame | `BSBB_FAKEFLOOR_FR` | 3 planks, *6 nails* | 500 |
| logs | `BSBB_FAKEFLOOR_T1` | 4 logs, 7 planks, *26 nails*, *1 wire roll* | 2500 |
| armored | `BSBB_FAKEFLOOR_T2` | 6 metal sheets, *24 nails* | 5000 |
| bastion | `BSBB_FAKEFLOOR_T3` | 2 concrete blocks, 3 cement bags, *1 wire roll* | 9000 |

### Floor with hatch (`FLOORHATCH`)

- **Size:** 4 × 4 m with hatch
- **Where:** The top edge of a wall: it is the floor of the next storey.

The same floor with an opening for a hatch with a ladder.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FLOORHATCH_HOLO` | free | 100 |
| frame | `BSBB_FLOORHATCH_FR` | 3 planks, *6 nails* | 500 |
| logs | `BSBB_FLOORHATCH_T1` | 4 logs, 7 planks, *26 nails* | 2500 |
| armored | `BSBB_FLOORHATCH_T2` | 6 metal sheets, *24 nails* | 5000 |
| bastion | `BSBB_FLOORHATCH_T3` | 2 concrete blocks, 3 cement bags, *1 wire roll* | 9000 |

### Triangle floor with hatch (`FLOORHATCH3`)

- **Size:** triangle with hatch
- **Where:** The top edge of a wall: it is the floor of the next storey.

Triangular floor with an opening for the compact hatch.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FLOORHATCH3_HOLO` | free | 100 |
| frame | `BSBB_FLOORHATCH3_FR` | 3 planks, *6 nails* | 500 |
| logs | `BSBB_FLOORHATCH3_T1` | 4 logs, 7 planks, *26 nails* | 2500 |
| armored | `BSBB_FLOORHATCH3_T2` | 4 metal sheets, *18 nails* | 5000 |
| bastion | `BSBB_FLOORHATCH3_T3` | 2 concrete blocks, 2 cement bags | 9000 |

### Short post (`POST15`)

- **Size:** 1.5 m post
- **Where:** Corner of a foundation or floor.

Short post, for a floor at half height.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_POST15_HOLO` | free | 100 |
| frame | `BSBB_POST15_FR` | 2 planks, *3 nails* | 300 |
| logs | `BSBB_POST15_T1` | 2 logs, 3 planks, *13 nails* | 1500 |
| armored | `BSBB_POST15_T2` | 1 metal sheet, *6 nails*, *1 wire roll* | 3000 |
| bastion | `BSBB_POST15_T3` | 1 concrete block, 1 cement bag, *1 wire roll* | 5500 |

### Post (`POST3`)

- **Size:** 3 m post
- **Where:** Corner of a foundation or floor.

Corner post: holds up a floor with no walls under it.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_POST3_HOLO` | free | 100 |
| frame | `BSBB_POST3_FR` | 2 planks, *3 nails* | 500 |
| logs | `BSBB_POST3_T1` | 2 logs, 3 planks, *13 nails* | 2500 |
| armored | `BSBB_POST3_T2` | 2 metal sheets, *8 nails*, *1 wire roll* | 5000 |
| bastion | `BSBB_POST3_T3` | 1 concrete block, 1 cement bag, *1 wire roll* | 9000 |

### Log ramp (`RAMP4`)

- **Size:** 4 × 4 m, rises 1.5 m
- **Where:** Free edge of a foundation.

Climbs 1.5 m between a foundation and a lower one.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_RAMP4_HOLO` | free | 100 |
| frame | `BSBB_RAMP4_FR` | 3 planks, *6 nails* | 500 |
| logs | `BSBB_RAMP4_T1` | 4 logs, 7 planks, *26 nails* | 2500 |
| armored | `BSBB_RAMP4_T2` | 4 metal sheets, *16 nails* | 5000 |
| bastion | `BSBB_RAMP4_T3` | 2 concrete blocks, 2 cement bags | 9000 |


---

## Walls

### Railing (`RAIL4`)

- **Size:** 4 × 1 m
- **Where:** Free edge of a foundation or floor, or on top of a wall.

For the edge of a terrace or a porch.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_RAIL4_HOLO` | free | 100 |
| frame | `BSBB_RAIL4_FR` | 2 planks, *3 nails* | 300 |
| logs | `BSBB_RAIL4_T1` | 2 logs, 3 planks, *13 nails* | 1500 |
| armored | `BSBB_RAIL4_T2` | 4 metal sheets, *15 nails*, *1 wire roll* | 3000 |
| bastion | `BSBB_RAIL4_T3` | 1 cement bag, 4 metal sheets, *1 wire roll* | 5500 |

### Narrow wall (`WALL2`)

- **Size:** 2 × 3 m
- **Where:** Half edge (2 m) of a foundation or floor, or on top of a wall.

2 m, on the half of the edge you look at; the other half stays free.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALL2_HOLO` | free | 100 |
| frame | `BSBB_WALL2_FR` | 2 planks, *3 nails* | 300 |
| planks | `BSBB_WALL2_PLK` | 6 planks, *18 nails*, *1 wire roll* | 900 |
| armored | `BSBB_WALL2_T2` | 4 metal sheets, *15 nails*, *1 wire roll* | 3000 |
| bastion | `BSBB_WALL2_T3` | 2 concrete blocks, 2 cement bags, *1 wire roll* | 5500 |

### Narrow doorway wall (`WALL2DOOR`)

- **Size:** 2 × 3 m · doorway
- **Where:** Half edge (2 m) of a foundation or floor, or on top of a wall.

2 m, on the half of the edge you look at; the door (PTA-1) goes into it later.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALL2DOOR_HOLO` | free | 100 |
| frame | `BSBB_WALL2DOOR_FR` | 2 planks, *3 nails* | 300 |
| planks | `BSBB_WALL2DOOR_PLK` | 6 planks, *18 nails*, *1 wire roll* | 900 |
| armored | `BSBB_WALL2DOOR_T2` | 4 metal sheets, *15 nails*, *1 wire roll* | 3000 |
| bastion | `BSBB_WALL2DOOR_T3` | 2 concrete blocks, 2 cement bags, *1 wire roll* | 5500 |
| reinforced | `BSBB_WALL2DOOR_T3B` | 2 concrete blocks, 2 cement bags, *1 wire roll* | 5500 |

### Narrow window wall (`WALL2WIN`)

- **Size:** 2 × 3 m · window
- **Where:** Half edge (2 m) of a foundation or floor, or on top of a wall.

2 m with a 1.2 × 0.67 m window; flat closures: glass, grille or the loophole plate.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALL2WIN_HOLO` | free | 100 |
| frame | `BSBB_WALL2WIN_FR` | 2 planks, *3 nails* | 300 |
| planks | `BSBB_WALL2WIN_PLK` | 6 planks, *18 nails*, *1 wire roll* | 900 |
| armored | `BSBB_WALL2WIN_T2` | 4 metal sheets, *15 nails*, *1 wire roll* | 3000 |
| bastion | `BSBB_WALL2WIN_T3` | 2 concrete blocks, 2 cement bags, *1 wire roll* | 5500 |

### Wall (`WALL4`)

- **Size:** 4 × 3 m
- **Where:** Free edge of a foundation or floor, or on top of another wall.

Takes the whole edge. It goes up as a frame; Upgrade adds the planks.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALL4_HOLO` | free | 100 |
| frame | `BSBB_WALL4_FR` | 3 planks, *6 nails* | 500 |
| planks | `BSBB_WALL4_PLK` | 13 planks, *36 nails*, *1 wire roll* | 1500 |
| armored | `BSBB_WALL4_T2` | 8 metal sheets, *30 nails*, *2 wire rolls* | 5000 |
| bastion | `BSBB_WALL4_T3` | 3 concrete blocks, 3 cement bags, *2 wire rolls* | 9000 |

### Loophole wall (`WALLSLIT`)

- **Size:** 4 × 3 m · loopholes
- **Where:** Free edge of a foundation or floor, or on top of another wall.

Three narrow loopholes to shoot from inside.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALLSLIT_HOLO` | free | 100 |
| frame | `BSBB_WALLSLIT_FR` | 3 planks, *6 nails* | 500 |
| planks | `BSBB_WALLSLIT_PLK` | 13 planks, *36 nails*, *1 wire roll* | 1500 |
| armored | `BSBB_WALLSLIT_T2` | 8 metal sheets, *30 nails*, *2 wire rolls* | 5000 |
| bastion | `BSBB_WALLSLIT_T3` | 3 concrete blocks, 3 cement bags, *2 wire rolls* | 9000 |

### Gateway wall (`WALLDOUBLE`)

- **Size:** 4 × 3 m · gateway
- **Where:** Free edge of a foundation or floor, or on top of another wall.

3.2 m gateway for a double gate or the roll-up garage door.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALLDOUBLE_HOLO` | free | 100 |
| frame | `BSBB_WALLDOUBLE_FR` | 3 planks, *6 nails* | 500 |
| planks | `BSBB_WALLDOUBLE_PLK` | 13 planks, *36 nails*, *1 wire roll* | 1500 |
| armored | `BSBB_WALLDOUBLE_T2` | 8 metal sheets, *30 nails*, *2 wire rolls* | 5000 |
| bastion | `BSBB_WALLDOUBLE_T3` | 3 concrete blocks, 3 cement bags, *2 wire rolls* | 9000 |
| reinforced | `BSBB_WALLDOUBLE_T3B` | 3 concrete blocks, 3 cement bags, *2 wire rolls* | 9000 |

### Fake Wall (`FAKEWALL`)

- **Size:** 4 × 3 m · 1.40 × 2.17 panel
- **Where:** Where a wall goes: the edge of a foundation or floor, or on top of another wall.

A common wall with a panel that opens toward its inner face. Only you and your territory open it.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FAKEWALL_HOLO` | free | 100 |
| frame | `BSBB_FAKEWALL_FR` | 3 planks, *6 nails* | 500 |
| planks | `BSBB_FAKEWALL_PLK` | 13 planks, *36 nails*, *2 wire rolls* | 1500 |
| armored | `BSBB_FAKEWALL_T2` | 8 metal sheets, *30 nails*, *2 wire rolls* | 5000 |
| bastion | `BSBB_FAKEWALL_T3` | 3 concrete blocks, 3 cement bags, *2 wire rolls* | 9000 |

### Hangar wall (`WALLHANGAR`)

- **Size:** 8 × 4.5 m · 7.2 × 3.8 m opening
- **Where:** Edge of two foundations or floors in a row.

Two-module wall for a vehicle bay: it sits on the edge of two slabs in a row.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALLHANGAR_HOLO` | free | 100 |
| frame | `BSBB_WALLHANGAR_FR` | 6 planks, *15 nails*, *1 wire roll* | 600 |
| planks | `BSBB_WALLHANGAR_PLK` | 24 planks, *65 nails*, *3 wire rolls* | 1800 |
| armored | `BSBB_WALLHANGAR_T2` | 12 metal sheets, *50 nails*, *3 wire rolls* | 6000 |
| bastion | `BSBB_WALLHANGAR_T3` | 5 concrete blocks, 5 cement bags, *3 wire rolls* | 10800 |

### Parapet (`WALLHALF`)

- **Size:** 4 × 1.5 m
- **Where:** Free edge of a foundation or floor, or on top of another wall.

Half wall, 1.5 m: covers you up to the chest and you shoot over it.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALLHALF_HOLO` | free | 100 |
| frame | `BSBB_WALLHALF_FR` | 2 planks, *3 nails* | 300 |
| planks | `BSBB_WALLHALF_PLK` | 6 planks, *18 nails*, *1 wire roll* | 900 |
| armored | `BSBB_WALLHALF_T2` | 4 metal sheets, *15 nails*, *1 wire roll* | 3000 |
| bastion | `BSBB_WALLHALF_T3` | 2 concrete blocks, 2 cement bags, *1 wire roll* | 5500 |

### Doorway wall (`WALLDOOR`)

- **Size:** 4 × 3 m · doorway
- **Where:** Free edge of a foundation or floor, or on top of another wall.

The doorway; the door leaf goes into it later.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALLDOOR_HOLO` | free | 100 |
| frame | `BSBB_WALLDOOR_FR` | 3 planks, *6 nails* | 500 |
| planks | `BSBB_WALLDOOR_PLK` | 13 planks, *36 nails*, *1 wire roll* | 1500 |
| armored | `BSBB_WALLDOOR_T2` | 8 metal sheets, *30 nails*, *2 wire rolls* | 5000 |
| bastion | `BSBB_WALLDOOR_T3` | 3 concrete blocks, 3 cement bags, *2 wire rolls* | 9000 |
| reinforced | `BSBB_WALLDOOR_T3B` | 3 concrete blocks, 3 cement bags, *2 wire rolls* | 9000 |

### Window wall (`WALLWIN`)

- **Size:** 4 × 3 m · window
- **Where:** Free edge of a foundation or floor, or on top of another wall.

1.2 × 0.67 m window; the closure (glass, grille, shutters) goes into the opening later.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALLWIN_HOLO` | free | 100 |
| frame | `BSBB_WALLWIN_FR` | 3 planks, *6 nails* | 500 |
| planks | `BSBB_WALLWIN_PLK` | 13 planks, *36 nails*, *1 wire roll* | 1500 |
| armored | `BSBB_WALLWIN_T2` | 8 metal sheets, *30 nails*, *2 wire rolls* | 5000 |
| bastion | `BSBB_WALLWIN_T3` | 3 concrete blocks, 3 cement bags, *2 wire rolls* | 9000 |

### Double window wall (`WALLWIN2`)

- **Size:** 4 × 3 m · 2 windows
- **Where:** Free edge of a foundation or floor, or on top of another wall.

Two windows in the same wall.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALLWIN2_HOLO` | free | 100 |
| frame | `BSBB_WALLWIN2_FR` | 3 planks, *6 nails* | 500 |
| planks | `BSBB_WALLWIN2_PLK` | 13 planks, *36 nails*, *1 wire roll* | 1500 |
| armored | `BSBB_WALLWIN2_T2` | 8 metal sheets, *30 nails*, *2 wire rolls* | 5000 |
| bastion | `BSBB_WALLWIN2_T3` | 3 concrete blocks, 3 cement bags, *2 wire rolls* | 9000 |

### Wide window wall (`WALLWINL`)

- **Size:** 4 × 3 m · wide window
- **Where:** Free edge of a foundation or floor, or on top of another wall.

A wide opening to watch the whole front.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALLWINL_HOLO` | free | 100 |
| frame | `BSBB_WALLWINL_FR` | 3 planks, *6 nails* | 500 |
| planks | `BSBB_WALLWINL_PLK` | 13 planks, *36 nails*, *1 wire roll* | 1500 |
| armored | `BSBB_WALLWINL_T2` | 8 metal sheets, *30 nails*, *2 wire rolls* | 5000 |
| bastion | `BSBB_WALLWINL_T3` | 3 concrete blocks, 3 cement bags, *2 wire rolls* | 9000 |

### Embrasure wall (`WALLWINS`)

- **Size:** 4 × 3 m · embrasure
- **Where:** Free edge of a foundation or floor, or on top of another wall.

A slit at eye level: shoot without leaning out.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALLWINS_HOLO` | free | 100 |
| frame | `BSBB_WALLWINS_FR` | 3 planks, *6 nails* | 500 |
| planks | `BSBB_WALLWINS_PLK` | 13 planks, *36 nails*, *1 wire roll* | 1500 |
| armored | `BSBB_WALLWINS_T2` | 8 metal sheets, *30 nails*, *2 wire rolls* | 5000 |
| bastion | `BSBB_WALLWINS_T3` | 3 concrete blocks, 3 cement bags, *2 wire rolls* | 9000 |


---

## Doors, gates and hatches

### Roll-up garage door (`SHUTTER`)

- **Size:** 3.2 m roll-up door
- **Where:** Opening of a wall with a gateway.

Roll-up door: lets a vehicle through.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_SHUTTER_HOLO` | free | 100 |
| wood | `BSBB_SHUTTER_T1` | 12 planks, *30 nails*, 1 metal sheet, *1 wire roll* | 1500 |
| armored | `BSBB_SHUTTER_T2` | 8 metal sheets, *20 nails*, *2 wire rolls* | 3000 |
| bastion | `BSBB_SHUTTER_T3` | 2 cement bags, 8 metal sheets, *2 wire rolls* | 5000 |
| reinforced | `BSBB_SHUTTER_T3B` | 2 cement bags, 8 metal sheets, *2 wire rolls* | 5000 |

### Double Door Frame (`FRAMEDOUBLE`)

- **Size:** 3.56 × 2.69 m · 3.20 × 2.50 clear
- **Where:** Open ground, on a floor or in a house doorway.

The gateway of the gateway wall, without the wall. The double gate goes into it later; the garage door does not (it needs a wall).

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FRAMEDOUBLE_HOLO` | free | 100 |
| wood | `BSBB_FRAMEDOUBLE_T1` | 8 planks, *20 nails* | 2000 |
| armored | `BSBB_FRAMEDOUBLE_T2` | 4 metal sheets, *16 nails*, *1 wire roll* | 4000 |
| bastion | `BSBB_FRAMEDOUBLE_T3` | 2 concrete blocks, 2 cement bags, *1 wire roll* | 7500 |

### Door Frame (`FRAMEDOOR`)

- **Size:** 1.56 × 2.52 m · 1.20 × 2.33 clear
- **Where:** Open ground, on a floor or in a house doorway.

The doorway of the doorway wall, without the wall: on the ground, on a floor or in a house doorway. The door goes into it later.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FRAMEDOOR_HOLO` | free | 100 |
| wood | `BSBB_FRAMEDOOR_T1` | 6 planks, *16 nails* | 2000 |
| armored | `BSBB_FRAMEDOOR_T2` | 3 metal sheets, *12 nails*, *1 wire roll* | 4000 |
| bastion | `BSBB_FRAMEDOOR_T3` | 1 concrete block, 1 cement bag, *1 wire roll* | 7500 |

### Door (`DOOR1`)

- **Size:** 1.2 × 2.3 m leaf
- **Where:** Opening of a wall with a doorway.

Door leaf with a lock; hinges on the left.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_DOOR1_HOLO` | free | 100 |
| wood | `BSBB_DOOR1_T1` | 8 planks, *20 nails*, *1 wire roll* | 1250 |
| armored | `BSBB_DOOR1_T2` | 3 metal sheets, *20 nails*, *1 wire roll* | 2500 |
| bastion | `BSBB_DOOR1_T3` | 2 cement bags, 5 metal sheets, *1 wire roll* | 4500 |
| reinforced | `BSBB_DOOR1_T3B` | 2 cement bags, 5 metal sheets, *1 wire roll* | 4500 |

### Door (right-hinged) (`DOOR1R`)

- **Size:** 1.2 × 2.3 m leaf
- **Where:** Opening of a wall with a doorway.

The same door with the hinges on the right.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_DOOR1R_HOLO` | free | 100 |
| wood | `BSBB_DOOR1R_T1` | 8 planks, *20 nails*, *1 wire roll* | 1250 |
| armored | `BSBB_DOOR1R_T2` | 3 metal sheets, *20 nails*, *1 wire roll* | 2500 |
| bastion | `BSBB_DOOR1R_T3` | 2 cement bags, 5 metal sheets, *1 wire roll* | 4500 |
| reinforced | `BSBB_DOOR1R_T3B` | 2 cement bags, 5 metal sheets, *1 wire roll* | 4500 |

### Double gate (`DOOR2`)

- **Size:** 2 leaves, 3.2 × 2.5 m
- **Where:** Opening of a wall with a gateway.

Two-leaf gate for the gateway.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_DOOR2_HOLO` | free | 100 |
| wood | `BSBB_DOOR2_T1` | 14 planks, *30 nails*, *2 wire rolls* | 1500 |
| armored | `BSBB_DOOR2_T2` | 6 metal sheets, *30 nails*, *2 wire rolls* | 3000 |
| bastion | `BSBB_DOOR2_T3` | 3 cement bags, 8 metal sheets, *2 wire rolls* | 5000 |
| reinforced | `BSBB_DOOR2_T3B` | 3 cement bags, 8 metal sheets, *2 wire rolls* | 5000 |

### Hangar door (`HANGARDOOR`)

- **Size:** 6.7 × 3.7 m clear
- **Where:** Opening of the hangar wall.

Folds inwards; wicket door with a peephole. It won't close on a vehicle where the leaves fold.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_HANGARDOOR_HOLO` | free | 100 |
| logs | `BSBB_HANGARDOOR_T1` | 24 planks, *60 nails*, *3 wire rolls*, 1 metal sheet | 1800 |
| armored | `BSBB_HANGARDOOR_T2` | 14 metal sheets, *60 nails*, *4 wire rolls* | 3600 |
| bastion | `BSBB_HANGARDOOR_T3` | 4 cement bags, 16 metal sheets, *4 wire rolls* | 6000 |
| reinforced | `BSBB_HANGARDOOR_T3B` | 4 cement bags, 16 metal sheets, *4 wire rolls* | 6000 |

### Roof hatch (`ROOFLID`)

- **Size:** flush 1.2 m lid
- **Where:** Opening of a floor with a hatch.

Flush lid with a fixed ladder and posts that rise when opened: it does not get in the way of the pad.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_ROOFLID_HOLO` | free | 100 |
| wood | `BSBB_ROOFLID_T1` | 8 planks, *20 nails*, *1 wire roll* | 1250 |
| armored | `BSBB_ROOFLID_T2` | 3 metal sheets, *16 nails*, *1 wire roll* | 2500 |
| bastion | `BSBB_ROOFLID_T3` | 1 cement bag, 4 metal sheets, *1 wire roll* | 4500 |

### Hatch cover (`BLINDLID`)

- **Size:** flush 1.2 m lid, no ladder
- **Where:** Opening of a floor with a hatch.

Covers a murder hole: walk on it when closed.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_BLINDLID_HOLO` | free | 100 |
| wood | `BSBB_BLINDLID_T1` | 5 planks, *12 nails*, *1 wire roll* | 1250 |
| armored | `BSBB_BLINDLID_T2` | 2 metal sheets, *10 nails*, *1 wire roll* | 2500 |
| bastion | `BSBB_BLINDLID_T3` | 1 cement bag, 3 metal sheets, *1 wire roll* | 4500 |

### Hatch with ladder (`HATCHLADDER`)

- **Size:** 1.2 m lid
- **Where:** Opening of a floor with a hatch.

Lid with a folding ladder for the floor opening.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_HATCHLADDER_HOLO` | free | 100 |
| wood | `BSBB_HATCHLADDER_T1` | 10 planks, *24 nails*, *1 wire roll* | 1250 |
| armored | `BSBB_HATCHLADDER_T2` | 3 metal sheets, *16 nails*, *1 wire roll* | 2500 |
| bastion | `BSBB_HATCHLADDER_T3` | 1 cement bag, 4 metal sheets, *1 wire roll* | 4500 |
| reinforced | `BSBB_HATCHLADDER_T3B` | 1 cement bag, 4 metal sheets, *1 wire roll* | 4500 |

### Compact hatch with ladder (`HATCHLADDER3`)

- **Size:** compact lid
- **Where:** Opening of a triangular floor with a hatch.

The compact lid: fits the triangular floor and the square one.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_HATCHLADDER3_HOLO` | free | 100 |
| wood | `BSBB_HATCHLADDER3_T1` | 10 planks, *28 nails*, *1 wire roll* | 1250 |
| armored | `BSBB_HATCHLADDER3_T2` | 3 metal sheets, *18 nails*, *1 wire roll* | 2500 |
| bastion | `BSBB_HATCHLADDER3_T3` | 1 cement bag, 4 metal sheets, *1 wire roll* | 4500 |
| reinforced | `BSBB_HATCHLADDER3_T3B` | 1 cement bag, 4 metal sheets, *1 wire roll* | 4500 |


---

## Window covers

### Nailed boards (`WINBOARDS`)

- **Size:** window
- **Where:** Opening of a wall with a window.

Nailed boards: nobody climbs through, but you see and shoot through the gaps.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINBOARDS_HOLO` | free | 100 |
| wood | `BSBB_WINBOARDS_T1` | 3 planks, *6 nails* | 800 |

### Nailed boards (wide window) (`WINBOARDSL`)

- **Size:** wide window
- **Where:** Opening of a wall with a large window.

Nailed boards: nobody climbs through, but you see and shoot through the gaps.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINBOARDSL_HOLO` | free | 100 |
| wood | `BSBB_WINBOARDSL_T1` | 5 planks, *10 nails* | 1000 |

### Nailed boards (embrasure) (`WINBOARDSS`)

- **Size:** embrasure
- **Where:** Opening of a wall with an arrow slit.

Nailed boards: nobody climbs through, but you see and shoot through the gaps.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINBOARDSS_HOLO` | free | 100 |
| wood | `BSBB_WINBOARDSS_T1` | 2 planks, *4 nails* | 600 |

### Sliding steel shutter (`WINSLIDE`)

- **Size:** window
- **Where:** Opening of a wall with a window.

Sliding steel shutter: opened and closed from inside.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINSLIDE_HOLO` | free | 100 |
| steel | `BSBB_WINSLIDE_T1` | 2 metal sheets, *10 nails* | 2200 |
| armored | `BSBB_WINSLIDE_T2` | 2 metal sheets, *10 nails* | 3500 |
| bastion | `BSBB_WINSLIDE_T3` | 1 cement bag, 3 metal sheets | 6300 |

### Sliding steel shutter (wide window) (`WINSLIDEL`)

- **Size:** wide window
- **Where:** Opening of a wall with a large window.

Sliding steel shutter: opened and closed from inside.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINSLIDEL_HOLO` | free | 100 |
| steel | `BSBB_WINSLIDEL_T1` | 3 metal sheets, *14 nails* | 2600 |
| armored | `BSBB_WINSLIDEL_T2` | 3 metal sheets, *14 nails* | 4200 |
| bastion | `BSBB_WINSLIDEL_T3` | 2 cement bags, 4 metal sheets | 7600 |

### Sliding steel shutter (embrasure) (`WINSLIDES`)

- **Size:** embrasure
- **Where:** Opening of a wall with an arrow slit.

Sliding steel shutter: opened and closed from inside.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINSLIDES_HOLO` | free | 100 |
| steel | `BSBB_WINSLIDES_T1` | 1 metal sheet, *6 nails* | 1800 |
| armored | `BSBB_WINSLIDES_T2` | 1 metal sheet, *6 nails* | 2900 |
| bastion | `BSBB_WINSLIDES_T3` | 1 cement bag, 1 metal sheet, *1 wire roll* | 5200 |

### Louvred shutter (`WINLOUVER`)

- **Size:** window
- **Where:** Opening of a wall with a window.

Steel louvres: open, you see down and out, from afar nobody sees in.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINLOUVER_HOLO` | free | 100 |
| steel | `BSBB_WINLOUVER_T1` | 2 metal sheets, *10 nails* | 2200 |
| armored | `BSBB_WINLOUVER_T2` | 2 metal sheets, *10 nails* | 3500 |

### Louvred shutter (wide window) (`WINLOUVERL`)

- **Size:** wide window
- **Where:** Opening of a wall with a large window.

Steel louvres: open, you see down and out, from afar nobody sees in.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINLOUVERL_HOLO` | free | 100 |
| steel | `BSBB_WINLOUVERL_T1` | 3 metal sheets, *14 nails* | 2600 |
| armored | `BSBB_WINLOUVERL_T2` | 3 metal sheets, *14 nails* | 4200 |

### Louvred shutter (embrasure) (`WINLOUVERS`)

- **Size:** embrasure
- **Where:** Opening of a wall with an arrow slit.

Steel louvres: open, you see down and out, from afar nobody sees in.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINLOUVERS_HOLO` | free | 100 |
| steel | `BSBB_WINLOUVERS_T1` | 1 metal sheet, *6 nails* | 1800 |
| armored | `BSBB_WINLOUVERS_T2` | 1 metal sheet, *6 nails* | 2900 |

### Shutters (`WINSHUTTER`)

- **Size:** window
- **Where:** Opening of a wall with a window.

Two shutter leaves, opened from inside.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINSHUTTER_HOLO` | free | 100 |
| wood | `BSBB_WINSHUTTER_T1` | 4 planks, *12 nails* | 1000 |
| armored | `BSBB_WINSHUTTER_T2` | 2 metal sheets, *8 nails* | 2000 |
| bastion | `BSBB_WINSHUTTER_T3` | 1 cement bag, 3 metal sheets, *1 wire roll* | 3600 |

### Shutters (wide window) (`WINSHUTTERL`)

- **Size:** wide window
- **Where:** Opening of a wall with a large window.

Two shutter leaves, opened from inside.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINSHUTTERL_HOLO` | free | 100 |
| wood | `BSBB_WINSHUTTERL_T1` | 6 planks, *18 nails* | 1200 |
| armored | `BSBB_WINSHUTTERL_T2` | 3 metal sheets, *12 nails* | 2400 |
| bastion | `BSBB_WINSHUTTERL_T3` | 2 cement bags, 5 metal sheets, *1 wire roll* | 4300 |

### Rebar grille (`WINBARS`)

- **Size:** window
- **Where:** Opening of a wall with a window.

Iron grille: you can see and shoot through it, but not climb through.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINBARS_HOLO` | free | 100 |
| steel | `BSBB_WINBARS_T1` | *2 wire rolls*, 1 metal sheet | 1500 |
| armored | `BSBB_WINBARS_T2` | 2 metal sheets, *2 wire rolls* | 2400 |

### Grille (wide window) (`WINBARSL`)

- **Size:** wide window
- **Where:** Opening of a wall with a large window.

Iron grille: you can see and shoot through it, but not climb through.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINBARSL_HOLO` | free | 100 |
| steel | `BSBB_WINBARSL_T1` | *3 wire rolls*, 2 metal sheets | 1800 |
| armored | `BSBB_WINBARSL_T2` | 3 metal sheets, *3 wire rolls* | 2900 |

### Grille (embrasure) (`WINBARSS`)

- **Size:** embrasure
- **Where:** Opening of a wall with an arrow slit.

Iron grille: you can see and shoot through it, but not climb through.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINBARSS_HOLO` | free | 100 |
| steel | `BSBB_WINBARSS_T1` | *1 wire roll*, 1 metal sheet | 1200 |
| armored | `BSBB_WINBARSS_T2` | 1 metal sheet, *1 wire roll* | 1900 |

### Embrasure plate (`WINSLIT`)

- **Size:** window
- **Where:** Opening of a wall with a window.

Steel plate with a slit to shoot through.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINSLIT_HOLO` | free | 100 |
| steel | `BSBB_WINSLIT_T1` | 2 metal sheets, *8 nails* | 2000 |
| armored | `BSBB_WINSLIT_T2` | 2 metal sheets, *8 nails* | 3200 |
| bastion | `BSBB_WINSLIT_T3` | 2 cement bags, 2 metal sheets | 5800 |

### Embrasure plate (wide window) (`WINSLITL`)

- **Size:** wide window
- **Where:** Opening of a wall with a large window.

Steel plate with three firing slits: two standing, one crouching.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINSLITL_HOLO` | free | 100 |
| steel | `BSBB_WINSLITL_T1` | 3 metal sheets, *12 nails* | 2400 |
| armored | `BSBB_WINSLITL_T2` | 3 metal sheets, *12 nails* | 3800 |
| bastion | `BSBB_WINSLITL_T3` | 3 cement bags, 3 metal sheets | 7000 |

### Glass window (`WINGLASS`)

- **Size:** window
- **Where:** Opening of a wall with a window.

Glass: you can see through it; it breaks easily.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINGLASS_HOLO` | free | 100 |
| wood | `BSBB_WINGLASS_T1` | 2 planks, *10 nails* | 400 |
| armored | `BSBB_WINGLASS_T2` | 1 metal sheet, *2 wire rolls*, *6 nails* | 800 |

### Glass (wide window) (`WINGLASSL`)

- **Size:** wide window
- **Where:** Opening of a wall with a large window.

Glass: you can see through it; it breaks easily.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINGLASSL_HOLO` | free | 100 |
| wood | `BSBB_WINGLASSL_T1` | 3 planks, *14 nails* | 500 |
| armored | `BSBB_WINGLASSL_T2` | 2 metal sheets, *3 wire rolls*, *8 nails* | 1000 |

### Glass (embrasure) (`WINGLASSS`)

- **Size:** embrasure
- **Where:** Opening of a wall with an arrow slit.

Glass: you can see through it; it breaks easily.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WINGLASSS_HOLO` | free | 100 |
| wood | `BSBB_WINGLASSS_T1` | 1 plank, *6 nails* | 300 |
| armored | `BSBB_WINGLASSS_T2` | 1 metal sheet, *1 wire roll*, *4 nails* | 600 |


---

## Roofs

### Low gable (right) (`GABLELOWR`)

- **Size:** low triangle, 4 m
- **Where:** The top edge of a wall, at the side of the roof.

For the low roof, towards the other side.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_GABLELOWR_HOLO` | free | 100 |
| frame | `BSBB_GABLELOWR_FR` | 2 planks, *3 nails* | 300 |
| planks | `BSBB_GABLELOWR_PLK` | 6 planks, *18 nails*, *1 wire roll* | 900 |
| armored | `BSBB_GABLELOWR_T2` | 4 metal sheets, *15 nails*, *1 wire roll* | 3000 |
| bastion | `BSBB_GABLELOWR_T3` | 2 concrete blocks, 2 cement bags, *1 wire roll* | 5500 |

### Low gable (left) (`GABLELOWL`)

- **Size:** low triangle, 4 m
- **Where:** The top edge of a wall, at the side of the roof.

For the low roof.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_GABLELOWL_HOLO` | free | 100 |
| frame | `BSBB_GABLELOWL_FR` | 2 planks, *3 nails* | 300 |
| planks | `BSBB_GABLELOWL_PLK` | 6 planks, *18 nails*, *1 wire roll* | 900 |
| armored | `BSBB_GABLELOWL_T2` | 4 metal sheets, *15 nails*, *1 wire roll* | 3000 |
| bastion | `BSBB_GABLELOWL_T3` | 2 concrete blocks, 2 cement bags, *1 wire roll* | 5500 |

### Gable (right) (`GABLER`)

- **Size:** roof triangle, 4 m
- **Where:** The top edge of a wall, at the side of the roof.

The same triangle, rising towards the other side.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_GABLER_HOLO` | free | 100 |
| frame | `BSBB_GABLER_FR` | 2 planks, *3 nails* | 300 |
| planks | `BSBB_GABLER_PLK` | 6 planks, *18 nails*, *1 wire roll* | 900 |
| armored | `BSBB_GABLER_T2` | 4 metal sheets, *15 nails*, *1 wire roll* | 3000 |
| bastion | `BSBB_GABLER_T3` | 2 concrete blocks, 2 cement bags, *1 wire roll* | 5500 |

### Gable (left) (`GABLEL`)

- **Size:** roof triangle, 4 m
- **Where:** The top edge of a wall, at the side of the roof.

The roof triangle: closes the side under a roof.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_GABLEL_HOLO` | free | 100 |
| frame | `BSBB_GABLEL_FR` | 2 planks, *3 nails* | 300 |
| planks | `BSBB_GABLEL_PLK` | 6 planks, *18 nails*, *1 wire roll* | 900 |
| armored | `BSBB_GABLEL_T2` | 4 metal sheets, *15 nails*, *1 wire roll* | 3000 |
| bastion | `BSBB_GABLEL_T3` | 2 concrete blocks, 2 cement bags, *1 wire roll* | 5500 |

### Triangular flat roof (`FLATROOF3`)

- **Size:** 4 m side · 0.30 eave
- **Where:** On the wall tops of a triangular room or next to a roof or a floor.

For the triangular rooms. The eave hides itself where another roof, a floor or a wall goes on.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FLATROOF3_HOLO` | free | 100 |
| frame | `BSBB_FLATROOF3_FR` | 3 planks, *6 nails* | 500 |
| roofing felt | `BSBB_FLATROOF3_T1` | 9 planks, *22 nails*, 1 burlap sack | 2500 |
| armored | `BSBB_FLATROOF3_T2` | 4 metal sheets, *16 nails* | 5000 |
| bastion | `BSBB_FLATROOF3_T3` | 2 concrete blocks, 2 cement bags | 9000 |

### Flat roof (`FLATROOF4`)

- **Size:** 4 × 4 m · 0.30 eave
- **Where:** On the wall tops (where a floor goes) or next to a roof or a floor.

Closes the room from above. The eave hides itself where another roof, a floor or a wall goes on.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FLATROOF4_HOLO` | free | 100 |
| frame | `BSBB_FLATROOF4_FR` | 3 planks, *6 nails* | 500 |
| roofing felt | `BSBB_FLATROOF4_T1` | 11 planks, *26 nails*, 2 burlap sacks | 2500 |
| armored | `BSBB_FLATROOF4_T2` | 6 metal sheets, *24 nails* | 5000 |
| bastion | `BSBB_FLATROOF4_T3` | 2 concrete blocks, 3 cement bags, *1 wire roll* | 9000 |

### Roof parapet (`ROOFPARAPET`)

- **Size:** 4 × 0.80 m
- **Where:** The edge of a flat roof, a floor or a foundation.

A solid roof parapet: it takes that side's eave; a corner post comes at the corners.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_ROOFPARAPET_HOLO` | free | 100 |
| planks | `BSBB_ROOFPARAPET_T1` | 4 planks, *10 nails*, 1 burlap sack | 1500 |
| armored | `BSBB_ROOFPARAPET_T2` | 2 metal sheets, *8 nails*, *1 wire roll* | 3000 |
| bastion | `BSBB_ROOFPARAPET_T3` | 1 concrete block, 1 cement bag, *1 wire roll* | 5500 |

### Roof (`ROOF4`)

- **Size:** 4 m roof
- **Where:** The top edge of a wall: the roof rises inwards.

4 m roof rising 3 m into the cell.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_ROOF4_HOLO` | free | 100 |
| frame | `BSBB_ROOF4_FR` | 3 planks, *6 nails* | 500 |
| logs | `BSBB_ROOF4_T1` | 4 logs, 7 planks, *26 nails* | 2500 |
| armored | `BSBB_ROOF4_T2` | 8 metal sheets, *30 nails*, *1 wire roll* | 5000 |
| bastion | `BSBB_ROOF4_T3` | 3 concrete blocks, 2 cement bags, *1 wire roll* | 9000 |

### Low roof (`ROOFLOW`)

- **Size:** 4 m low roof
- **Where:** The top edge of a wall: the roof rises inwards.

The same roof with half the pitch (rises 1.5 m).

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_ROOFLOW_HOLO` | free | 100 |
| frame | `BSBB_ROOFLOW_FR` | 3 planks, *6 nails* | 500 |
| logs | `BSBB_ROOFLOW_T1` | 4 logs, 7 planks, *26 nails* | 2500 |
| armored | `BSBB_ROOFLOW_T2` | 8 metal sheets, *30 nails*, *1 wire roll* | 5000 |
| bastion | `BSBB_ROOFLOW_T3` | 3 concrete blocks, 2 cement bags, *1 wire roll* | 9000 |

### Triangular roof (`TRIROOF`)

- **Size:** 4 m triangular roof
- **Where:** On top of the 3 walls of a triangular room.

Three slopes over a triangular room: it needs a wall on every side. The peak rises 1.2 m.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_TRIROOF_HOLO` | free | 100 |
| frame | `BSBB_TRIROOF_FR` | 2 planks, *3 nails* | 300 |
| logs | `BSBB_TRIROOF_T1` | 2 logs, 3 planks, *13 nails* | 1500 |
| armored | `BSBB_TRIROOF_T2` | 4 metal sheets, *16 nails*, *1 wire roll* | 3000 |
| bastion | `BSBB_TRIROOF_T3` | 2 concrete blocks, 2 cement bags, *1 wire roll* | 5500 |

### Triangular prow roof (`TRIROOFP`)

- **Size:** triangular prow roof
- **Where:** On top of the walls of a triangular bay, with a 4 m wall above the house side.

Two slopes for a triangular bay against a house: the gable goes under a 4 m wall of the upper storey.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_TRIROOFP_HOLO` | free | 100 |
| frame | `BSBB_TRIROOFP_FR` | 2 planks, *3 nails* | 300 |
| logs | `BSBB_TRIROOFP_T1` | 2 logs, 5 planks, *13 nails* | 1500 |
| armored | `BSBB_TRIROOFP_T2` | 5 metal sheets, *16 nails*, *1 wire roll* | 3000 |
| bastion | `BSBB_TRIROOFP_T3` | 2 concrete blocks, 2 cement bags, *1 wire roll* | 5500 |


---

## Stairs and ladders

### Stair top railing (`STAIRRAIL`)

- **Size:** stair railing
- **Where:** Side of a staircase.

Railing for the top landing of the stairs.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_STAIRRAIL_HOLO` | free | 100 |
| frame | `BSBB_STAIRRAIL_FR` | 2 planks, *3 nails* | 300 |
| logs | `BSBB_STAIRRAIL_T1` | 2 logs, 3 planks, *13 nails* | 1500 |
| armored | `BSBB_STAIRRAIL_T2` | 2 metal sheets, *8 nails* | 3000 |
| bastion | `BSBB_STAIRRAIL_T3` | 1 cement bag, 2 metal sheets | 5500 |

### Short stairs (`STAIRSHORT`)

- **Size:** 1.2 × 2 m, rises 1.5 m
- **Where:** Middle of a foundation or floor.

Half a storey (1.5 m): up to a parapet or a lower foundation.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_STAIRSHORT_HOLO` | free | 100 |
| frame | `BSBB_STAIRSHORT_FR` | 2 planks, *3 nails* | 300 |
| logs | `BSBB_STAIRSHORT_T1` | 2 logs, 3 planks, *13 nails* | 1500 |
| armored | `BSBB_STAIRSHORT_T2` | 2 metal sheets, *12 nails* | 3000 |
| bastion | `BSBB_STAIRSHORT_T3` | 1 concrete block, 1 cement bag, *1 wire roll* | 5500 |

### Hanging ladder 3 m (`HOOKLADDER3`)

- **Size:** 3 m ladder
- **Where:** Free edge (no wall, low wall or gable) of your own floor or foundation, with the ground 3 m below.

Hangs from the free edge of your own floor or foundation: reaches 3 m down to the ground or a slab.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_HOOKLADDER3_HOLO` | free | 100 |
| logs | `BSBB_HOOKLADDER3_T1` | 4 planks, *12 nails*, *1 wire roll* | 300 |

### Hanging ladder 6 m (`HOOKLADDER6`)

- **Size:** 6 m ladder
- **Where:** Free edge of your own floor or foundation, with the ground 6 m below.

Two sections joined: reaches 6 m down, for a floor two storeys up.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_HOOKLADDER6_HOLO` | free | 100 |
| logs | `BSBB_HOOKLADDER6_T1` | 8 planks, *24 nails*, *2 wire rolls* | 300 |

### Switchback stairs (`STAIRU`)

- **Size:** 4 × 4 m, rises 3 m
- **Where:** Middle of a foundation or floor.

Fills the cell and climbs a whole storey (3 m), with a landing halfway.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_STAIRU_HOLO` | free | 100 |
| frame | `BSBB_STAIRU_FR` | 3 planks, *6 nails* | 500 |
| logs | `BSBB_STAIRU_T1` | 4 logs, 7 planks, *26 nails* | 2500 |
| armored | `BSBB_STAIRU_T2` | 4 metal sheets, *24 nails*, *1 wire roll* | 5000 |
| bastion | `BSBB_STAIRU_T3` | 2 concrete blocks, 2 cement bags, *1 wire roll* | 9000 |


---

## Compound

### Sandbags (`SANDBAG`)

- **Size:** 4 m row of sandbags
- **Where:** Open ground, without a foundation.

Row of sandbags on top of a wall: covers whoever shoots from there.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_SANDBAG_HOLO` | free | 100 |
| logs | `BSBB_SANDBAG_T1` | 6 burlap sacks | 1500 |

### Wall walk (`WALKWAY`)

- **Size:** 2 m, deck at 4.95 m
- **Where:** Inner face of a palisade.

Walkway on the inner face, to look out over the top.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALKWAY_HOLO` | free | 100 |
| logs | `BSBB_WALKWAY_T1` | 3 logs, *12 nails* | 1500 |
| armored | `BSBB_WALKWAY_T2` | 3 metal sheets, *12 nails* | 2500 |
| bastion | `BSBB_WALKWAY_T3` | 1 concrete block, 2 cement bags | 4500 |

### Wall-walk ladder (`WALKLADDER`)

- **Size:** 5 m ladder to the wall walk
- **Where:** Side of a wall walk.

5 m ladder up to the wall walk.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALKLADDER_HOLO` | free | 100 |
| logs | `BSBB_WALKLADDER_T1` | 2 logs, *8 nails* | 500 |
| armored | `BSBB_WALKLADDER_T2` | 1 metal sheet, *8 nails*, *2 wire rolls* | 800 |
| bastion | `BSBB_WALKLADDER_T3` | 1 concrete block, 1 cement bag, *1 wire roll* | 1400 |

### Lifting gate (`LIFTGATE`)

- **Size:** 4.3 m, the leaf rises 3.5 m
- **Where:** Open ground or the end of a palisade.

A single log leaf that rises 3.5 m.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_LIFTGATE_HOLO` | free | 100 |
| logs | `BSBB_LIFTGATE_T1` | 14 logs, *40 nails*, *3 wire rolls* | 2500 |
| armored | `BSBB_LIFTGATE_T2` | 12 metal sheets, *40 nails*, *3 wire rolls* | 4000 |
| bastion | `BSBB_LIFTGATE_T3` | 4 cement bags, 12 metal sheets, *3 wire rolls* | 7000 |

### Compound gate (`COMPGATE4`)

- **Size:** 4 m, 3.4 × 3.45 m gateway
- **Where:** Open ground or the end of a palisade.

Two log leaves, with a wicket door and a peephole.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_COMPGATE4_HOLO` | free | 100 |
| logs | `BSBB_COMPGATE4_T1` | 12 logs, *40 nails*, *2 wire rolls* | 2500 |
| armored | `BSBB_COMPGATE4_T2` | 12 metal sheets, *40 nails*, *2 wire rolls* | 4000 |
| bastion | `BSBB_COMPGATE4_T3` | 4 cement bags, 12 metal sheets, *2 wire rolls* | 7000 |

### Gate bridge (`WALKBRIDGE`)

- **Size:** 4 m, over the gate
- **Where:** Over a compound gate.

Walkway over the compound gate.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WALKBRIDGE_HOLO` | free | 100 |
| logs | `BSBB_WALKBRIDGE_T1` | 4 logs, *16 nails* | 2000 |
| armored | `BSBB_WALKBRIDGE_T2` | 6 metal sheets, *20 nails* | 3200 |
| bastion | `BSBB_WALKBRIDGE_T3` | 2 concrete blocks, 3 cement bags | 5800 |

### Palisade (`PALISADE`)

- **Size:** 4 m long, 6.3 m high
- **Where:** Open ground or the end of another palisade.

4 m palisade section; carry on from the end of another one.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_PALISADE_HOLO` | free | 100 |
| frame | `BSBB_PALISADE_FR` | 3 logs, *12 nails* | 800 |
| logs | `BSBB_PALISADE_T1` | 8 logs, *16 nails*, *1 wire roll* | 3000 |
| armored | `BSBB_PALISADE_T2` | 12 metal sheets, *40 nails*, *3 wire rolls* | 5000 |
| bastion | `BSBB_PALISADE_T3` | 4 concrete blocks, 5 cement bags, *3 wire rolls* | 9000 |

### End post (`GATEPOST`)

- **Size:** 6.3 m post
- **Where:** End of a palisade.

Post that closes the end of a palisade.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_GATEPOST_HOLO` | free | 100 |
| frame | `BSBB_GATEPOST_FR` | 1 log, *4 nails* | 400 |
| logs | `BSBB_GATEPOST_T1` | *1 wire roll* | 1500 |
| armored | `BSBB_GATEPOST_T2` | 2 metal sheets, *8 nails*, *1 wire roll* | 2500 |
| bastion | `BSBB_GATEPOST_T3` | 1 concrete block, 2 cement bags, *1 wire roll* | 6000 |


---

## Fences

### Mesh fence (`FENCEMESH`)

- **Size:** 4 m long, 2.4 m high (steel: barbs up to 2.85)
- **Where:** Open ground or the end of another fence or of a palisade.

4 m mesh fence; carry on from the end of another one or of a palisade.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FENCEMESH_HOLO` | free | 100 |
| wood | `BSBB_FENCEMESH_T1` | 1 log, *3 wire rolls*, *10 nails* | 600 |
| steel | `BSBB_FENCEMESH_T2` | 2 metal sheets, *2 wire rolls*, 1 BarbedWire | 1200 |

### Fence gate (`FENCEGATE`)

- **Size:** 4 m, 1.85 × 2.3 m leaves
- **Where:** Open ground or the end of a fence or of a palisade.

Two-leaf mesh gate; the usual lock.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_FENCEGATE_HOLO` | free | 100 |
| wood | `BSBB_FENCEGATE_T1` | 4 planks, *3 wire rolls*, *16 nails* | 600 |
| steel | `BSBB_FENCEGATE_T2` | 3 metal sheets, *2 wire rolls*, 1 BarbedWire | 1200 |

### Barbed-wire fence (`BARBWIRE`)

- **Size:** 4 m, 1.5 m high, 5 strands
- **Where:** Open ground or the end of a fence or of a palisade.

Barbed-wire fence: hurts whoever crosses it; pliers cut it.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_BARBWIRE_HOLO` | free | 100 |
| wood | `BSBB_BARBWIRE_T1` | 2 planks, 2 BarbedWire, *6 nails* | 400 |

### Concertina wire fence (`BARBROLL`)

- **Size:** 4 m, 1.5 m high, coil in front
- **Where:** Open ground or the end of a fence or of a palisade.

Barbed wire with a concertina coil outside; pliers cut it.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_BARBROLL_HOLO` | free | 100 |
| wood | `BSBB_BARBROLL_T1` | 2 planks, 3 BarbedWire, *6 nails* | 400 |


---

## Hangars, helipad and tower

### Roof hatch 3 × 3 (`ROOFHATCH3`)

- **Size:** 11.7 m opening · MH-6
- **Where:** On top of the middle wall of a side of a closed 3 × 3 room.

On the walls of a 3 × 3 room. The rails stick out 1.1 m past two walls.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_ROOFHATCH3_HOLO` | free | 100 |
| planks | `BSBB_ROOFHATCH3_PLK` | 6 logs, 24 planks, *60 nails*, 2 metal sheets, *4 wire rolls* | 2000 |
| armored | `BSBB_ROOFHATCH3_T2` | 12 metal sheets, *40 nails*, *4 wire rolls* | 4000 |

### Roof hatch 4 × 4 (`ROOFHATCH4`)

- **Size:** 15.7 m opening · UH-1H
- **Where:** On top of a middle wall of a side of a closed 4 × 4 room.

On the walls of a 4 × 4 room. The rails stick out 1.3 m past two walls.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_ROOFHATCH4_HOLO` | free | 100 |
| planks | `BSBB_ROOFHATCH4_PLK` | 10 logs, 36 planks, *90 nails*, 3 metal sheets, *6 wire rolls* | 2500 |
| armored | `BSBB_ROOFHATCH4_T2` | 18 metal sheets, *60 nails*, *6 wire rolls* | 5000 |

### Helicopter hangar (`HANGAR`)

- **Size:** 24 × 24 m, telescopic roof
- **Where:** Open ground, on the terrain (not on foundations).

Open it takes 29 m: leave 3 m free on each side.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_HANGAR_HOLO` | free | 100 |
| planks | `BSBB_HANGAR_PLK` | 30 logs, 60 planks, *160 nails*, *8 wire rolls* | 6000 |
| armored | `BSBB_HANGAR_T2` | 40 metal sheets, *120 nails*, *10 wire rolls* | 12000 |

### Helipad marking (`HELIPAD`)

- **Size:** 12 × 12 m pad
- **Where:** Centre of a 4 m floor of yours, with 8 more floors at the same level around it (12 × 12 m pad).

On the middle floor of 3 × 3 floors of yours at the same level. Nothing on it up to 6 m; the hatch in a corner with its opening facing out.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_HELIPAD_HOLO` | free | 100 |
| painted | `BSBB_HELIPAD_T1` | 50 ml of paint, 1 rope | 500 |

### Watchtower (`WATCHTOWER`)

- **Size:** 3 × 3 m · platform at 5.8 m
- **Where:** Open ground, 5 m away from any other player's piece.

Open ground: the 4 legs reach down by themselves, up to 1.2 m. The ladder (from logs on) climbs the front; on a slope, face it uphill. 5 m away from other players' pieces.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WATCHTOWER_HOLO` | free | 100 |
| frame | `BSBB_WATCHTOWER_FR` | 6 planks, *15 nails*, *1 wire roll* | 800 |
| logs | `BSBB_WATCHTOWER_T1` | 6 logs, 14 planks, *55 nails*, *3 wire rolls* | 2500 |
| armored | `BSBB_WATCHTOWER_T2` | 10 metal sheets, *40 nails*, *3 wire rolls* | 4000 |
| bastion | `BSBB_WATCHTOWER_T3` | 5 concrete blocks, 4 cement bags, *3 wire rolls* | 7000 |

### Folding railing (`HELIRAIL`)

- **Size:** 4 m railing
- **Where:** Edge of a floor of yours; on a helipad, only on the outer edge.

Folds outwards into a safety net under the edge (you cannot stand on it).

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_HELIRAIL_HOLO` | free | 100 |
| armored | `BSBB_HELIRAIL_T2` | 3 metal sheets, *2 wire rolls*, *10 nails* | 2000 |
| bastion | `BSBB_HELIRAIL_T3` | 1 cement bag, 2 metal sheets, *1 wire roll* | 3500 |


---

## Base, territory and signs

### Sign on a post (`SIGNS`)

- **Size:** 1.2 × 0.6 m
- **Where:** Open ground: the drawing faces the builder.

Open ground. Once built, aim at it with empty hands and «Paint sign».

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_SIGNS_HOLO` | free | 100 |
| wooden | `BSBB_SIGNS_T1` | 3 planks, *8 nails* | 300 |
| sheet metal | `BSBB_SIGNS_T2` | 1 metal sheet, *6 nails* | 800 |

### Large sign on posts (`SIGNL`)

- **Size:** 2.0 × 1.0 m
- **Where:** Open ground: the drawing faces the builder.

Open ground, two posts. Once built, paint it with empty hands.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_SIGNL_HOLO` | free | 100 |
| wooden | `BSBB_SIGNL_T1` | 5 planks, *12 nails* | 400 |
| sheet metal | `BSBB_SIGNL_T2` | 2 metal sheets, *10 nails* | 1000 |

### Small wall sign (`WSIGNS`)

- **Size:** 1.2 × 0.6 m
- **Where:** Any vertical wall you aim at, within 5 m.

Sticks to the wall you aim at. Once built, aim at it with empty hands and «Paint sign».

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WSIGNS_HOLO` | free | 100 |
| wooden | `BSBB_WSIGNS_T1` | 2 planks, *6 nails* | 250 |
| sheet metal | `BSBB_WSIGNS_T2` | 1 metal sheet, *4 nails* | 700 |

### Large wall sign (`WSIGNL`)

- **Size:** 2.4 × 1.2 m
- **Where:** Any vertical wall you aim at, within 5 m.

Sticks to the wall you aim at (walls, houses, palisades).

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WSIGNL_HOLO` | free | 100 |
| wooden | `BSBB_WSIGNL_T1` | 4 planks, *10 nails* | 350 |
| sheet metal | `BSBB_WSIGNL_T2` | 2 metal sheets, *8 nails* | 900 |

### Wall mural (`MURAL`)

- **Size:** 8.0 × 4.0 m
- **Where:** A big vertical wall, within 5 m.

Covers two walls across: a house front or the palisade.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_MURAL_HOLO` | free | 100 |
| wooden | `BSBB_MURAL_T1` | 16 planks, *36 nails* | 900 |
| sheet metal | `BSBB_MURAL_T2` | 8 metal sheets, *24 nails* | 2400 |

### Huge wall sign (`WSIGNXL`)

- **Size:** 4.8 × 2.4 m
- **Where:** A big vertical wall, within 5 m.

Sticks to a big wall: a house front, a two-module wall.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_WSIGNXL_HOLO` | free | 100 |
| wooden | `BSBB_WSIGNXL_T1` | 10 planks, *24 nails* | 600 |
| sheet metal | `BSBB_WSIGNXL_T2` | 5 metal sheets, *16 nails* | 1600 |

### Roadside billboard (`BILLBOARD`)

- **Size:** 8.0 × 4.0 m, 2 m off the ground
- **Where:** Open ground: the drawing faces the builder.

Open ground, four posts. Seen from very far away.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_BILLBOARD_HOLO` | free | 100 |
| wooden | `BSBB_BILLBOARD_T1` | 20 planks, 4 logs, *44 nails* | 1200 |
| sheet metal | `BSBB_BILLBOARD_T2` | 10 metal sheets, *30 nails* | 3000 |

### Billboard (`SIGNXL`)

- **Size:** 4.0 × 2.0 m, 1.3 m off the ground
- **Where:** Open ground: the drawing faces the builder.

Open ground, three posts. Seen from far away.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_SIGNXL_HOLO` | free | 100 |
| wooden | `BSBB_SIGNXL_T1` | 12 planks, 3 logs, *30 nails* | 800 |
| sheet metal | `BSBB_SIGNXL_T2` | 6 metal sheets, *20 nails* | 2000 |

### Materials Rack (`SHELF`)

- **Size:** 2.6 × 1.3 × 2.1 m
- **Where:** Open ground or on a floor, against a wall.

Holds planks, logs, metal sheets, blocks, cement, nails and wire. It stands against a wall, on the ground or on a floor; building nearby takes from it first.

| Tier | Class | Cost | Health |
|---|---|---|---|
| blueprint | `BSBB_SHELF_HOLO` | free | 100 |
| wood | `BSBB_SHELF_T1` | 12 planks, 2 logs, *30 nails* | 3000 |

### Command cabinet (`HQ`)

- **Size:** 1.0 × 0.55 × 1.85 m
- **Where:** Open ground or on a floor, inside your base.

Claims a BS territory around it. It stands inside your base, on the ground or on a floor; it upgrades to level 2 and 3.

| Tier | Class | Cost | Health |
|---|---|---|---|
| hologram | `BSBB_HQ_HOLO` | free | 100 |
| level 1 | `BSBB_HQ_T1` | 10 planks, 4 metal sheets, *2 wire rolls*, *20 nails* | 3000 |
| level 2 | `BSBB_HQ_T2` | 6 metal sheets, *2 wire rolls*, *20 nails* | 6000 |
| level 3 | `BSBB_HQ_T3` | 4 concrete blocks, 3 cement bags, *2 wire rolls* | 9000 |


---

## Items

| Item | Class | What it is |
|---|---|---|
| Building blueprint | `BSBB_Blueprint` | Hold right click to choose the piece and left click to place it. R flips it. The hammer upgrades and repairs. |
| Cement bag | `BSBB_CementBag` | Counts in your inventory or on the ground within 2.5 m; in crates, barrels or a car it does not count. |
| Concrete block | `BSBB_ConcreteBlock` | With the cement bags it builds the bastion. Stacks of 8. Counts in your inventory or on the ground within 2.5 m; in crates, barrels or a car it does not count. |
| Paint roller | `BSBB_Roller` | Paints the inner face of your walls, floors and ceilings. Hold right mouse: finishes. Hold left mouse: paint. |
| Admin hammer (BS Base Building) | `BSBB_AdminHammer` | For server admins: builds, upgrades and repairs without using materials and never wears out. For anyone else it is a regular hammer. |
| Charge Casing | `BSBB_ChargeCasing` | The empty casing of a breaching charge. Pack it with gunpowder to prime it. |
| Gunpowder | `BSBB_Gunpowder` | A military flask of black powder holding 10 portions. Priming or overpacking a charge takes its portions from a single flask. |
| Primed Charge | `BSBB_PrimedCharge` | A charge casing packed with gunpowder. It needs a trigger device before it can be used. |
| Overpacked Charge | `BSBB_OverpackedCharge` | A primed charge packed with double powder. Unstable: it needs a proper detonator to become usable. |
| Burner Phone | `BSBB_BurnerPhone` | A cheap prepaid phone. Wired to a charge it becomes a remote detonator. |
| C4 Stick | `BSBB_C4Stick` | A single block of plastic explosive. Inert on its own: it has to be packed onto an overpacked charge. |
| Homemade Explosive | `BSBB_C4Homemade` | A field-built explosive rigged to a burner phone. Damages any base structure, but takes several to crack the heavy stuff. |
| Heavy Charge | `BSBB_C4Heavy` | A military demolition charge with a guarded arming switch and a timer display. The most destructive breaching option there is. |

> [!TIP]
> Back to [[Pieces and Tiers]] for the overview, or [[Configuration Reference]] to change costs.
