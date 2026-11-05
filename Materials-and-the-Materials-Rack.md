# 📦 Materials and the Materials Rack

## 🪵 Materials

| Material | Class | Used for |
|---|---|---|
| Planks | `WoodenPlank` | Frames, plank walls, doors, window covers and signs. |
| Logs | `WoodenLog` | The wood tier of floors, foundations, roofs and stairs. Also the palisade and the compound gates. |
| Metal sheets | `MetalPlate` | The metal tier and concrete doors. |
| Concrete blocks | `BSBB_ConcreteBlock` | The concrete tier. Stacks of 8. |
| Cement bags | `BSBB_CementBag` | The concrete tier. Stacks of 8, 10 kg each. |
| Burlap sacks | `BurlapSack` | Sandbags and flat roofs. |
| Nails and wire | `Nail`, `MetalWire` | Free by default (`Pieces.FreeMaterials`). |

- Concrete blocks and cement bags spawn as industrial loot. See [[Installation]].
- Materials count if they are in your inventory or hands, on the ground within 2.5 m or on a Materials Rack within 20 m. Materials in crates, barrels or cars don't count.
- To make players pay for nails and wire again, set `Pieces.FreeMaterials` to `[]`.
- If `Pieces.ConcreteRecipeType` is `1` (classic), the concrete tier doesn't use concrete blocks. It uses cement bags, metal sheets and wire instead.
- `CostOverrides` changes the cost of any class. See the [example](Configuration-Reference#costoverrides-example). The default costs are in `bs_default_costs.json`, which the server writes on every start. To change costs without sending them to the players, use a [config.cpp mod](Configuration-Reference#changing-costs-with-a-configcpp-mod).

## 💰 Costs

Each cell is the cost of that step only. Nails and wire are left out because they are free by default.

| Piece | Frame | Wood | Metal | Concrete |
|---|---|---|---|---|
| Wall (4 m) | 3 planks | 13 planks | 8 metal sheets | 3 concrete blocks, 3 cement bags |
| Narrow wall (2 m) | 2 planks | 6 planks | 4 metal sheets | 2 concrete blocks, 2 cement bags |
| Stilted foundation | 3 planks | 4 logs, 7 planks | 10 metal sheets | 3 concrete blocks, 5 cement bags |
| Floor | 3 planks | 4 logs, 7 planks | 6 metal sheets | 2 concrete blocks, 3 cement bags |
| Roof | 3 planks | 4 logs, 7 planks | 8 metal sheets | 3 concrete blocks, 2 cement bags |
| Flat roof | 3 planks | 11 planks, 2 burlap sacks | 6 metal sheets | 2 concrete blocks, 3 cement bags |
| Switchback stairs | 3 planks | 4 logs, 7 planks | 4 metal sheets | 2 concrete blocks, 2 cement bags |
| Door | | 8 planks | 3 metal sheets | 2 cement bags, 5 metal sheets |
| Double gate | | 14 planks | 6 metal sheets | 3 cement bags, 8 metal sheets |
| Shutters | | 4 planks | 2 metal sheets | 1 cement bag, 3 metal sheets |
| Palisade section | 3 logs | 8 logs | 12 metal sheets | 4 concrete blocks, 5 cement bags |
| Compound gate | | 12 logs | 12 metal sheets | 4 cement bags, 12 metal sheets |
| Watchtower | 6 planks | 6 logs, 14 planks | 10 metal sheets | 5 concrete blocks, 4 cement bags |
| Command cabinet | | Level 1: 10 planks, 4 metal sheets | Level 2: 6 metal sheets | Level 3: 4 concrete blocks, 3 cement bags |
| Materials Rack | | 12 planks, 2 logs | | |
| Sign on a post | | 3 planks | 1 metal sheet (sheet metal) | |

Doors, gates and other pieces that move use cement bags and metal sheets for the concrete tier, not concrete blocks. Every piece and tier is in [[Piece Reference]].

---

## 🗄️ The Materials Rack

![The Materials Rack with logs, concrete blocks, cement bags and other materials](images/material-rack.jpg)

A rack where you keep your building materials. You can see the materials on it, and racks close to you pay for your building.

- Build it with the Building blueprint. It is in the Foundations ring.
- It stands on the ground or on a floor. It is low enough to fit under a floor.
- To store materials, look at it and press F (*Store materials*). It takes materials from your inventory, from your hands and from the ground within 3.5 m. The shelves fill up from the bottom.
- To take materials out, open its inventory like any container.
- When you build, racks within 20 m pay first. The closest rack is used first, and the top shelves first. After that come your inventory and the ground.
- A rack only pays where you are allowed to build.

![The card of a Materials Rack with its stock](images/game-rack-card.jpg)

*In the game: aim at a rack with a build tool in your hands to see its stock.*

Each rack holds:

| Material | Amount |
|---|---|
| Planks | 200 |
| Logs | 50 |
| Metal sheets | 120 |
| Concrete blocks | 80 |
| Cement bags | 50 |
| Nails | 600 |
| Wire | 20 |

- On the material cards, materials that come from a rack have a small rack icon.
- When you aim at a rack you see its stock, whether it pays for your building, and how many blueprint marks are nearby with the materials they still need.
- Bullets and melee don't damage it. Explosives do.
- If it is destroyed, half of each material drops and the rest is lost. If it is dismantled, everything drops.

> [!NOTE]
> Server owners can change the rack in the `MaterialShelf` section. They can turn off the paying, so racks are only storage. They can also change the radius, the order and the drop %, or allow only players who can build there to use it (`LockToTerritory`). `Capacity` can lower the amounts above. See [[Configuration Reference]].

> [!TIP]
> Next: [[Territory]].
