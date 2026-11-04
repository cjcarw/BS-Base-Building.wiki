# 📦 Materials and the Materials Rack

## 🪵 Materials

| Material | Class | Used for |
|---|---|---|
| Planks | `WoodenPlank` | frames, plank walls, doors, window covers, signs |
| Logs | `WoodenLog` | the wooden tier of floors, foundations, roofs and stairs; the palisade and compound gates |
| Metal sheets | `MetalPlate` | the armored tier, bastion doors |
| Concrete blocks | `BSBB_ConcreteBlock` | the bastion tier — stacks of 8 |
| Cement bags | `BSBB_CementBag` | the bastion tier — stacks of 8, 10 kg each |
| Burlap sacks | `BurlapSack` | sandbags, flat roofs |
| Nails · Wire | `Nail` · `MetalWire` | **free by default** (`Pieces.FreeMaterials`) |

- Concrete blocks and cement bags spawn as industrial loot (see [[Installation]]).
- Materials count when they are in your **inventory or hands**, on the **ground within 2.5 m**, or on a **Materials Rack within 20 m**. Crates, barrels and cars don't count.
- To charge nails and wire again, set `Pieces.FreeMaterials` to `[]`.
- With `Pieces.ConcreteRecipe` = `"classic"` the bastion tier needs no concrete blocks: cement bags, metal sheets and wire instead.
- `CostOverrides` replaces the cost of any class: see the [example](Configuration-Reference#costoverrides-example).

## 💰 Costs

Each cell is the cost of **that step**. *Sheets* = metal sheets, *blocks* = concrete blocks, *bags* = cement bags. Nails and wire are left out (free by default).

| Piece | Frame | Wood | Armored | Bastion |
|---|---|---|---|---|
| Wall (4 m) | 3 planks | 13 planks | 8 sheets | 3 blocks + 3 bags |
| Narrow wall (2 m) | 2 planks | 6 planks | 4 sheets | 2 blocks + 2 bags |
| Stilted foundation | 3 planks | 4 logs + 7 planks | 10 sheets | 3 blocks + 5 bags |
| Floor | 3 planks | 4 logs + 7 planks | 6 sheets | 2 blocks + 3 bags |
| Roof | 3 planks | 4 logs + 7 planks | 8 sheets | 3 blocks + 2 bags |
| Flat roof | 3 planks | 11 planks + 2 burlap sacks | 6 sheets | 2 blocks + 3 bags |
| Switchback stairs | 3 planks | 4 logs + 7 planks | 4 sheets | 2 blocks + 2 bags |
| Door | — | 8 planks | 3 sheets | 2 bags + 5 sheets |
| Double gate | — | 14 planks | 6 sheets | 3 bags + 8 sheets |
| Shutters | — | 4 planks | 2 sheets | 1 bag + 3 sheets |
| Palisade section | 3 logs | 8 logs | 12 sheets | 4 blocks + 5 bags |
| Compound gate | — | 12 logs | 12 sheets | 4 bags + 12 sheets |
| Watchtower | 6 planks | 6 logs + 14 planks | 10 sheets | 5 blocks + 4 bags |
| Command cabinet | — | Level 1: 10 planks + 4 sheets | Level 2: 6 sheets | Level 3: 4 blocks + 3 bags |
| Materials Rack | — | 12 planks + 2 logs | — | — |
| Sign on a post | — | 3 planks | 1 sheet (sheet metal) | — |

Every piece and tier: [[Piece Reference]].

Doors, gates and other moving pieces use cement bags and metal sheets for the bastion tier, not concrete blocks.

---

## 🗄️ The Materials Rack

![The Materials Rack](images/material-rack.jpg)

A workshop rack that keeps your building materials **on display** — and pays for your building.

- **Build it** with the Building blueprint (*Foundations* ring). It stands free on the ground or on a floor, and is low enough to fit under a floor.
- **Store materials:** look at it and press **F** (*Store materials*). It takes materials from your inventory, your hands and the ground within 3.5 m, and fills the shelves from the bottom up. Take things out through its inventory, like any container.
- **It pays for your building:** racks within **20 m** pay first — the nearest rack first, the top shelves first — then your inventory and the ground. A rack only pays where you are allowed to build (territory).

| Material | Fits per rack |
|---|---|
| Planks | 200 |
| Logs | 50 |
| Metal sheets | 120 |
| Concrete blocks | 80 |
| Cement bags | 50 |
| Nails | 600 |
| Wire | 20 |

- **On screen:** materials that come from a rack carry a small rack mark on the material cards. Aim at a rack to see its **Stock**, whether it **pays for your building**, and how many **blueprint marks** are nearby and what they still need.
- **Raids:** bullets and melee don't hurt it; explosives do. Destroyed, it drops half of each material (the rest is lost). Dismantled, it drops everything.

> [!NOTE]
> **Server owners** — the `MaterialShelf` section: turn the paying off (racks become plain storage), change the radius or the order, the drop %, or let only players who may build there use a rack (`LockToTerritory`). `Capacity` can lower the numbers above. See [[Configuration Reference]].

> [!TIP]
> Next: [[Territory]] — who may build where, and how to keep your base from decaying.
