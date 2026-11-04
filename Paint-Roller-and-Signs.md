# 🎨 Paint Roller and Signs

## 🖌️ Paint roller

The Paint roller (`BSBB_Roller`) is found in industrial places and towns. It paints the inside of your base: the inner side of walls, floors, ceilings (the underside of floors) and doors.

| To | Do this |
|---|---|
| Choose a finish | Hold right mouse to open the finishes wheel. Choose a group, then a finish. *More…* shows the next page. *Original* removes the paint. |
| Paint | Look at an inner side and left click. |

- You can paint your own pieces once they are finished (the wood tier and up). You have to be close.
- Doors must be closed.
- The paint stays when the piece is upgraded.
- Some finishes can be locked, with a padlock. The server decides who gets them.

### Finishes

| Group | Finishes |
|---|---|
| Paint | Barracks green, Hospital blue, Office ochre, White plaster, Cement render, Military olive |
| Cladding | White tiles, Exposed brick, Whitewashed brick, Wood panelling, Wood dado panel |
| Wallpaper | Floral, Striped, Seventies |
| Floors | Parquet, Metlakh tiles, Checkered tiles, Linoleum, Rubber flooring, Painted boards, Carpet |
| Ceilings | Ceiling tiles |
| Murals | Beach, Wolf, Christmas, Goku. Each mural is one picture over a whole wall, on 2 m and 4 m walls. |
| Built-in | Exposed concrete, Painted bunker, Riveted sheet, Timber |

![A room with wallpaper, exposed brick, a mural and carpet](images/game-painted-room.jpg)

*In the game: wallpaper, exposed brick, a mural and carpet in one room.*

### For server owners: `bs_finishes.json`

| Key | Default | What it does |
|---|---|---|
| `Enabled` | `1` | Turns the paint roller on or off. |
| `HoldToPaint` | `0` | `0`: one click paints. `1`: you hold for `PaintSeconds`. |
| `PaintSeconds` | `4` | Hold time when `HoldToPaint` is `1`. |
| `FlatPaintSecondsFactor` | `1.5` | Floors and ceilings take this many times longer. |
| `AllowOuterSoftSide` | `0` | Advanced. Leave it at `0`. |
| `WhoCanPaint` | `"owner"` | `"owner"` (only your own pieces) or `"anyone"`. |
| `RepaintCooldownSeconds` | `0` | Seconds before the same side can be painted again. |
| `DefaultAccess` | `"everyone"` | Access of every finish that has no entry in `Access`. |
| `ShowLocked` | `1` | Shows locked finishes on the wheel, with a padlock. |
| `Admins` | `[]` | Steam64 ids that can use every finish. |
| `Groups` | `[]` | Groups of players. See the example below. |
| `Access` | `[]` | Access per finish. The modes are `"everyone"`, `"group"`, `"unlock"` and `"disabled"`. |
| `Disabled` | `[]` | Finish ids that are turned off. |
| `Costs` | `[]` | What one paint costs, per finish. |
| `ColorFinishes` | `[]` | Extra plain colours. |

Example. The VIP group gets the brick finish, parquet costs 2 planks per paint, and there is a new red colour:

```json
"Groups": [
    {
        "Name": "vip",
        "Members": [
            "76561198000000000"
        ]
    }
],
"Access": [
    {
        "Id": "brick",
        "Mode": "group",
        "Groups": [
            "vip"
        ]
    }
],
"Costs": [
    {
        "Id": "parquet",
        "Materials": [
            {
                "ClassName": "WoodenPlank",
                "Amount": 2
            }
        ]
    }
],
"ColorFinishes": [
    {
        "Id": "red",
        "Name": "Red",
        "Color": "180,40,30"
    }
]
```

These are the finish ids:

| Group | Ids |
|---|---|
| Paint | `barracks`, `hospital`, `office`, `plaster` (White plaster), `cement`, `olive` |
| Cladding | `tile`, `brick`, `brick_bl`, `tongue`, `panel_wood` |
| Wallpaper | `paper_flowers`, `paper_stripes`, `paper_70` |
| Floors | `parquet`, `metlaj`, `checker`, `linoleum`, `rubber` (Rubber flooring), `planks_paint`, `carpet` |
| Ceilings | `plate` (Ceiling tiles) |
| Murals | `mural_beach`, `mural_loba`, `mural_christmas`, `mural_goku` |
| Built-in | `concrete_seen`, `bunker`, `sheet_rem`, `wood` |

### Unlocking finishes

Finishes with the mode `"unlock"` have to be unlocked per player. The server saves who has what in `bs_finishes_unlocks.json`. There are two ways to unlock them:

- **Vouchers.** In your own mod, make an item that inherits from `BSBB_FinishVoucher` and set `bsFinishVoucher="<finish id>"`. When a player who carries it takes the paint roller in their hands, the finish is unlocked.
- **Inbox.** Put a file in `<profile>/BS_BaseBuilding/finishes_inbox/`. The server reads it within a minute and moves it to `done/`. This is useful for traders and Discord bots.

```json
{
    "Steam64": "76561198000000000",
    "Id": "mural_beach",
    "Action": "unlock"
}
```

Use `"revoke"` as the action to take a finish away.

---

## 🪧 Signs

![A Keep Out mural painted with the brush on a plank house](images/sign-mural.jpg)

![A hand-drawn sign on the palisade](images/game-sign.jpg)

*In the game: a hand-drawn sign on the palisade.*

| Sign | Size | Where |
|---|---|---|
| Sign on a post | 1.2 × 0.6 m | On a post |
| Large sign on posts | 2 × 1 m | On two posts |
| Billboard | 4 × 2 m | On three posts |
| Roadside billboard | 8 × 4 m | High up on four posts |
| Small wall sign | 1.2 × 0.6 m | On a wall |
| Large wall sign | 2.4 × 1.2 m | On a wall |
| Huge wall sign | 4.8 × 2.4 m | On a wall |
| Wall mural | 8 × 4 m | On a wall |

- All signs share one slot in the Foundations ring of the build wheel. With the wheel open on that slot, R goes through the sizes.
- Wall signs attach to the wall you aim at.
- Their tiers are blueprint, wooden and sheet metal.
- Look at a sign and choose *Paint sign* to open the editor. Players who can't edit it get *View sign*.

### The editor

- The canvas is 128 × 64, with 48 colours and a background colour. You can also leave the plain board as background.
- The tools are Brush, Pencil, Eraser, Fill, Picker, Mirror, Undo and Clear. The mouse wheel changes the brush size, and right click erases.
- Sheets are ready-made drawings, if the server has them.
- You can lock the sign (*Locked (you and your group)*) or leave it open to anyone (*Open (anyone)*).
- Click *Save* when you finish. A sign can have up to 3 000 painted dots.

### For server owners: `bs_signs.json`

| Key | Default | What it does |
|---|---|---|
| `Enabled` | `1` | Turns painted signs on or off. |
| `Mode` | `"free"` | `"free"`: players draw. `"presets_only"`: only sheets. `"off"`: no painting. |
| `MaxPaintedDots` | `3000` | Dots per sign. |
| `MaxPaintedNearby` | `12` | How many painted signs can be within `NearbyRadius`. |
| `NearbyRadius` | `50` | Radius in meters for the limit above. |
| `EditCooldownSeconds` | `8` | Seconds between two saves. |
| `EditLockSeconds` | `300` | How long a sign stays reserved for the player who is painting it. |
| `MaxDistance` | `5` | Maximum distance in meters to paint a sign. |
| `DefaultSheetAccess` | `"everyone"` | Access of sheets that have no entry of their own. |
| `Admins` | `[]` | Steam64 ids that can see who drew a sign, erase drawings and block authors (*Sign (admin)*). |
| `Blocked` | `[]` | Steam64 ids that can't paint signs. |
| `SheetAccess` | `[]` | Access per sheet. |

The drawings are saved in `signs/signs.txt`, and every save is written to `signs/log.csv`.

> [!TIP]
> Next: [[Admin Hammer]].
