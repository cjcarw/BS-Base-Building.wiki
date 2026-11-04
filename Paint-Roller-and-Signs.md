# 🎨 Paint Roller and Signs

## 🖌️ Paint roller

The **Paint roller** (`BSBB_Roller`, industrial and town loot) paints the **inside** of your base: the inner face of walls, floors, ceilings (the underside of floors) and the inner face of doors.

| To | Do |
|---|---|
| Pick a finish | Hold **right mouse**: the finishes wheel. Pick a group, then a finish (*More…* turns the page). *Original* takes the paint off. |
| Paint | Look at an inner face and **left click**. |

- You paint your own finished pieces (the wooden tier and up), from up close. Doors must be closed.
- The paint stays when the piece is upgraded.
- Some finishes may be locked (padlock): the server decides who gets what.

### Finishes

| Group | Finishes |
|---|---|
| Paint | Barracks green · Hospital blue · Office ochre · White plaster · Cement render · Military olive |
| Cladding | White tiles · Exposed brick · Whitewashed brick · Wood panelling · Wood dado panel |
| Wallpaper | Floral · Striped · Seventies |
| Floors | Parquet · Metlakh tiles · Checkered tiles · Linoleum · Rubber flooring · Painted boards · Carpet |
| Ceilings | Ceiling tiles |
| Murals | Beach · Wolf · Christmas · Goku — one picture across a whole wall (2 m and 4 m walls) |
| Built-in | Exposed concrete · Painted bunker · Riveted sheet · Timber |

### For server owners: `bs_finishes.json`

| Key | Default | What it does |
|---|---|---|
| `Enabled` | `1` | The paint roller on or off. |
| `HoldToPaint` | `0` | `0`: one click paints at once. `1`: hold for `PaintSeconds`. |
| `PaintSeconds` | `4` | Hold time with `HoldToPaint` = `1`. |
| `FlatPaintSecondsFactor` | `1.5` | Floors and ceilings take this many times longer. |
| `AllowOuterSoftSide` | `0` | Advanced; leave it at `0`. |
| `WhoCanPaint` | `"owner"` | `"owner"` (your own pieces) or `"anyone"`. |
| `RepaintCooldownSeconds` | `0` | Wait before the same face can be painted again. |
| `DefaultAccess` | `"everyone"` | Access of every finish without its own entry in `Access`. |
| `ShowLocked` | `1` | Show locked finishes on the wheel, with a padlock. |
| `Admins` | `[]` | Steam64 ids that can use every finish. |
| `Groups` | `[]` | Named player groups: `{"Name": "vip", "Members": ["7656…"]}`. |
| `Access` | `[]` | Per finish: `{"Id": "brick", "Mode": "group", "Groups": ["vip"]}`. Modes: `"everyone"`, `"group"`, `"unlock"`, `"disabled"`. |
| `Disabled` | `[]` | Finish ids turned off. |
| `Costs` | `[]` | What one paint costs, per finish: `{"Id": "parquet", "Materials": [...]}`. |
| `ColorFinishes` | `[]` | Extra plain colours: `{"Id": "red", "Name": "Red", "Color": "180,40,30"}`. |

**Finish ids:** `barracks`, `hospital`, `office`, `plaster` (White plaster), `cement`, `olive`, `tile`, `brick`, `brick_bl`, `tongue`, `panel_wood`, `paper_flowers`, `paper_stripes`, `paper_70`, `parquet`, `metlaj`, `checker`, `linoleum`, `rubber` (Rubber flooring), `planks_paint`, `carpet`, `plate` (Ceiling tiles), `mural_beach`, `mural_loba`, `mural_christmas`, `mural_goku`, `concrete_seen`, `bunker`, `sheet_rem`, `wood`.

**Unlocking** finishes in `"unlock"` mode — the server keeps who has what in `bs_finishes_unlocks.json`:

- **Vouchers:** make an item in your own mod that inherits from `BSBB_FinishVoucher` with `bsFinishVoucher="<finish id>"`. A player carrying it unlocks the finish when they take the paint roller in their hands.
- **Inbox:** drop a file in `<profile>/BS_BaseBuilding/finishes_inbox/` with `{"Steam64": "7656…", "Id": "<finish id>", "Action": "unlock"}` (or `"revoke"`). The server reads it within a minute and moves it to `done/`. Handy for traders and Discord bots.

---

## 🪧 Signs

![A wall mural with a drawing](images/sign-mural.jpg)

| Sign | Size | Stands |
|---|---|---|
| Sign on a post | 1.2 × 0.6 m | on a post |
| Large sign on posts | 2 × 1 m | on two posts |
| Billboard | 4 × 2 m | on three posts |
| Roadside billboard | 8 × 4 m | high on four posts |
| Small wall sign | 1.2 × 0.6 m | on a wall |
| Large wall sign | 2.4 × 1.2 m | on a wall |
| Huge wall sign | 4.8 × 2.4 m | on a wall |
| Wall mural | 8 × 4 m | on a wall |

- They share one slot in the **Foundations** ring of the build wheel: with the wheel open on it, **R** goes through the sizes. Wall signs stick to the wall you aim at.
- Tiers: blueprint → wooden → sheet metal.
- Look at a sign and choose **Paint sign** to open the editor. Players who can't edit it get *View sign*.

### The editor

- A 128 × 64 canvas with 48 colours and a background colour (or the plain board).
- **Brush** (the mouse wheel sets the size), **Pencil**, **Eraser** (or right click), **Fill**, **Picker**, **Mirror**, **Undo** and **Clear**.
- **Sheets:** ready-made drawings, if the server has any.
- **Lock:** *Locked (you and your group)* or *Open (anyone)*.
- **Save.** A sign holds up to 3 000 painted dots.

### For server owners: `bs_signs.json`

| Key | Default | What it does |
|---|---|---|
| `Enabled` | `1` | Painted signs on or off. |
| `Mode` | `"free"` | `"free"` (players draw), `"presets_only"` (only sheets) or `"off"`. |
| `MaxPaintedDots` | `3000` | Dots per sign. |
| `MaxPaintedNearby` | `12` | Painted signs allowed within `NearbyRadius`. |
| `NearbyRadius` | `50` | Radius (m) for the limit above. |
| `EditCooldownSeconds` | `8` | Wait between two saves. |
| `EditLockSeconds` | `300` | How long a sign stays reserved for the player painting it. |
| `MaxDistance` | `5` | Max distance (m) to paint a sign. |
| `DefaultSheetAccess` | `"everyone"` | Access of sheets without their own entry. |
| `Admins` | `[]` | Steam64 ids that see the author of a sign, erase drawings and block authors (*Sign (admin)*). |
| `Blocked` | `[]` | Steam64 ids that may not paint signs. |
| `SheetAccess` | `[]` | Access per sheet. |

The drawings are saved in `signs/signs.txt`, and every save is logged in `signs/log.csv`.

> [!TIP]
> Next: [[Admin Hammer]] — tools for server admins.
