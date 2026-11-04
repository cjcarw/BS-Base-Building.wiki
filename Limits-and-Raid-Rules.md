# 🚧 Limits and Raid Rules

Server owners control two files in `<profile>/BS_BaseBuilding/`:

| File | What it controls |
|---|---|
| `bs_limits.json` | How many pieces a territory or a player can build, and vanilla base building. |
| `bs_raid.json` | Raid hours, and how many charges each piece takes. |

- The server creates them with the default values the first time it starts.
- It reads them again every 60 seconds, so you don't need to restart after a change.
- If a file can't be read, the server keeps the values it had and writes a warning in the log.

Players can see these rules in the Build view (Numpad 7), in the Rules tab of the Territory tab. It shows the building limits with how much is used, the raid hours, the explosives each piece needs and the vanilla building rules.

---

## 🧱 Building limits: `bs_limits.json`

By default there are no limits, except one fake wall or floor per territory, and one per player outside territories.

| Key | Default | What it does |
|---|---|---|
| `Version` | `2` | Don't change it. |
| `Enabled` | `1` | Turns the limits on or off. |
| `AdminBypass` | `1` | Admins in `AdminHammer.SteamIds` have no limits, with or without the admin hammer. They can also dismantle from any side when `RaidableCategories` is set (see below). |
| `Territory` | | Limits per territory. They count every piece inside the territory, no matter who built it. |
| `OutsideTerritory` | | Limits per player, for the pieces each player built outside all territories. |
| `PerPlayer` | | Limits per player, for all the pieces each player built anywhere. |
| `VanillaBuilding` | | Vanilla base building. See below. |

`Territory`, `OutsideTerritory` and `PerPlayer` have the same keys. `0` means no limit.

| Key | What it counts |
|---|---|
| `Pieces` | All BS pieces. |
| `Foundations` | Foundations and posts. |
| `Floors` | Floors and the helipad marking. |
| `Walls` | Walls, doorway and window walls, gables, the parapet, the roof parapet and door frames. Railings don't count. |
| `Roofs` | Roofs and flat roofs. |
| `Doors` | Doors and fence gates. |
| `Gates` | Double gates, garage doors, the hangar door, compound and lifting gates, the helicopter hangar and the roof hatches 3 × 3 and 4 × 4. |
| `Hatches` | Hatches with ladder, roof hatches and hatch covers. |
| `Windows` | Window covers. |
| `Stairs` | Stairs, the log ramp, the wall-walk ladder and hanging ladders. |
| `Compound` | Palisade, end posts, wall walk, watchtower, sandbags and fences. |
| `Signs` | Signs. |
| `Shelves` | Materials Racks. |
| `FakePanels` | Fake walls and fake floors. |
| `Codelocks` | Code locks put on BS pieces. |
| `Classes` | Limits for specific pieces, up to 24. See below. |

Example of the `Territory` section:

```json
"Territory": {
    "Pieces": 400,
    "Foundations": 0,
    "Floors": 0,
    "Walls": 0,
    "Roofs": 0,
    "Doors": 20,
    "Gates": 4,
    "Hatches": 0,
    "Windows": 30,
    "Stairs": 0,
    "Compound": 0,
    "Signs": 5,
    "Shelves": 3,
    "FakePanels": 1,
    "Codelocks": 25,
    "Classes": [
        {
            "Name": "WATCHTOWER",
            "Max": 2
        },
        {
            "Name": "BSBB_WALL4_T3",
            "Max": 40
        }
    ]
}
```

In `Classes`, `Name` can be:

- a piece id, like `WATCHTOWER`, which counts the piece in all its tiers;
- an exact class, like `BSBB_WALL4_T3`;
- a base class, like `BSBB_DoorBase`.

Upper or lower case doesn't matter. The piece ids and class names are in [[Piece Reference]].

### How limits work

- Inside a territory the `Territory` limits apply. Outside all territories, the `OutsideTerritory` limits apply. The `PerPlayer` limits always apply.
- A piece counts in every category it belongs to. For example, a fake wall counts as a wall and as a fake panel. The stair top railing and the command cabinet only count in `Pieces`.
- Limits are checked when you place a piece, which includes building in series and blueprint marks. They are also checked when you put a code lock on a door.
- When you upgrade, only the `Classes` rules that name the new class are checked. A rule with a piece id doesn't stop upgrades, but `BSBB_WALL4_T3` stops walls from becoming bastion.
- Pieces that already exist are never removed. A limit only stops new pieces.
- The territory comes from the territory system. With the vanilla flag or without a territory system, everything counts as outside a territory.
- Pieces that an admin spawned without an owner don't count for anyone.
- When a limit is reached, the ghost turns red with the reason, for example *Territory limit: Doors (20/20)* or *Your limit: Codelocks (40/40)*.

### Vanilla building

The `VanillaBuilding` section controls the vanilla kits: fence, watchtower, shelter and territory flag.

| Key | Default | What it does |
|---|---|---|
| `Enabled` | `1` | With `0`, players can't place the vanilla kits (`FenceKit`, `WatchtowerKit`, `ShelterKit` and `TerritoryFlagKit`) or build parts on vanilla fences, watchtowers, shelters and flags. |
| `DisabledKits` | `[]` | Kits that can't be placed or crafted, for example `"FenceKit"` or `"WatchtowerKit"`. A kit from another mod also works, by class or base class. |
| `BlockBuildingParts` | `0` | With `1`, players can't build parts on vanilla fences, watchtowers, shelters and flags that already exist. |

Example:

```json
"VanillaBuilding": {
    "Enabled": 1,
    "DisabledKits": [
        "FenceKit",
        "WatchtowerKit"
    ],
    "BlockBuildingParts": 0
}
```

- Dismantling vanilla structures still works.
- Only the vanilla classes are checked. Fences from other mods that inherit from the vanilla fence aren't affected.
- With `AdminBypass` on, admins skip these rules too.

> [!NOTE]
> `bs_fake.json` isn't used anymore. The first time `bs_limits.json` is created, the server copies its values to `FakePanels`.

---

## 💥 Raid rules: `bs_raid.json`

| Key | Default | What it does |
|---|---|---|
| `Version` | `2` | Don't change it. A file from version 1 is updated automatically. |
| `RaidableCategories` | `[]` | Which kinds of finished pieces can be raided. `[]` means all of them. See below. |
| `DoorsOnly` | `0` | With `1`, the mod's charges can only be planted on pieces that open: doors, gates, hatches, shutters and windows. |
| `Schedule` | | The raid hours. |
| `Charges` | | How many charges each piece takes. |

> [!NOTE]
> `bs_raid_schedule.json` isn't used anymore. The first time `bs_raid.json` is created, the server copies it to `Schedule`. `DoorsOnly` used to be in the `RaidCharges` section of `bs_config.json`, and its value is copied here.

### 🚪 What can be raided: `RaidableCategories`

With a list of categories, only the finished pieces of those categories can be raided. The others take no damage from charges or explosions, and the mod's charges can't be planted on them. Frames and blueprints can always be raided.

The categories are the same as in `bs_limits.json`: `Foundations`, `Floors`, `Walls`, `Roofs`, `Doors`, `Gates`, `Hatches`, `Windows`, `Stairs`, `Compound`, `Signs`, `Shelves` and `FakePanels`.

Example: only doors, gates and hatches can be raided.

```json
"RaidableCategories": [
    "Doors",
    "Gates",
    "Hatches"
]
```

Fake walls count as `Doors` and fake floors as `Hatches`. With the example above they can be blown up, and they take as many charges as a normal wall or floor of the same tier.

To make every tier take the same number of charges, add this row to `Charges.Tiers` and remove the rows of the tiers you don't want, because a row for a specific tier has priority:

```json
{
    "Tier": "All",
    "Category": "All",
    "Homemade": 2,
    "Heavy": 1
}
```

The Rules tab shows players which pieces can be raided.

#### 🔧 Dismantling from the inside

When `RaidableCategories` has a list, the finished pieces that can't be raided can only be dismantled from the inside, even by their owner. Without this rule, a base without doors couldn't be raided, but its owner could still get in by dismantling a wall from outside.

| Piece | Where you have to stand |
|---|---|
| Walls, gables, railings, parapets, fences, palisade sections, gates, door frames, doors and window covers | On the inner side |
| Foundations, floors and the helipad marking | On top of the piece |
| Roofs, flat roofs, hatches, roof hatches and the hangar | Under the piece |

- Other pieces, like stairs, posts, the watchtower, signs and the Materials Rack, can be dismantled from anywhere. So can frames and blueprints.
- Admins can dismantle from anywhere when `AdminBypass` is on in `bs_limits.json`.
- From the wrong side, the player sees *Can only be dismantled from the inside: this piece can't be blown up.*
- With `[]`, pieces can be dismantled from any side.

### ⏰ Raid hours: `Schedule`

Raid hours are off by default. When they are on, finished pieces can only be raided during the hours you set.

| Key | Default | What it does |
|---|---|---|
| `Enabled` | `0` | Turns raid hours on. |
| `TimeZone` | `"server"` | `"server"` uses the time of the server PC, with its daylight saving time. You can also set a fixed offset: `"UTC"`, `"UTC-3"`, `"UTC+5:30"` or `"-03:00"`. |
| `OnlyInTerritory` | `0` | With `1`, pieces outside all territories can be raided at any time. |
| `ProtectFrames` | `0` | With `0`, frames and blueprints can be damaged at any time. With `1`, they are protected too. |
| `Windows` | Friday and Saturday 18:00 to 02:00, Sunday 14:00 to 22:00 | The raid hours. |

Example:

```json
"Schedule": {
    "Enabled": 1,
    "TimeZone": "UTC-3",
    "OnlyInTerritory": 0,
    "ProtectFrames": 0,
    "Windows": [
        {
            "Days": "fri,sat",
            "From": "18:00",
            "To": "02:00"
        },
        {
            "Days": "sun",
            "From": "14:00",
            "To": "22:00"
        }
    ]
}
```

- `Days`: `mon`, `tue`, `wed`, `thu`, `fri`, `sat` and `sun`, or the full English names, separated by commas. You can also use ranges like `mon-fri` or `sat-mon`, and `weekdays`, `weekend` or `all`.
- `From` and `To`: `"18:00"` or just `"18"`. `"24:00"` only works in `To`.
- If `To` is the same as `From` or earlier, the window ends the next day. A Sunday window can go on into Monday.
- A window that can't be read is ignored, and the log shows a warning.

Outside raid hours:

- Finished pieces (the wood tier and up) take no damage from players.
- The mod's charges can't be planted. The message shows when raids open, for example *Outside raid hours: opens fri 18:00*.
- A charge that explodes outside raid hours does no damage.
- Vanilla explosives, melee and bullets on the inner side of walls do no damage either.
- Decay and healing work as always.

### 🧨 How many charges: `Charges`

By default each piece takes a set number of charges, whatever its health. The numbers count from the strong side of the piece.

| Tier | Most pieces (homemade / heavy) | Doors, hatches and windows (homemade / heavy) |
|---|---|---|
| Frame | 1 / 1 | 1 / 1 |
| Planks | 3 / 2 | |
| Logs | 4 / 2 | 2 / 1 |
| Armored | 8 / 4 | 4 / 2 |
| Bastion | 12 / 6 | 6 / 3 |

- Gates, the compound, fake walls and the other pieces use the first column.
- From the inner side of walls and on door hinges, fewer charges can be enough.
- A damaged piece needs fewer charges.
- The vanilla Plastic Explosive counts as a heavy charge.
- By default, grenades, mines and other explosions don't damage finished pieces (`OtherExplosives`).

| Key | Default | What it does |
|---|---|---|
| `Enabled` | `1` | Uses the table. With `0`, charges do the damage set in the `RaidCharges` section of `bs_config.json`, with the multipliers of the `Raid` section. |
| `OtherExplosives` | `0` | What grenades, mines, IEDs and other explosions do to finished pieces, as a part of a homemade explosive. `0` is nothing and `0.5` is half a homemade explosive. Frames and blueprints take their normal damage. |
| `ExplosionReach` | `1.5` | An explosion only counts for pieces within this distance (m). |
| `ExtraHomemadeClasses` | `[]` | Charges from other mods that count as a homemade explosive, by class or base class. |
| `ExtraHeavyClasses` | `[]` | Charges from other mods that count as a heavy charge. |
| `ExtraHomemadeAmmo` | `[]` | Explosion ammo types that count as a homemade explosive. |
| `ExtraHeavyAmmo` | `[]` | Explosion ammo types that count as a heavy charge. `Plastic_Explosive_Ammo` already counts as heavy. |
| `Tiers` | The table above | Rows of `Tier`, `Category`, `Homemade` and `Heavy`, up to 64. |
| `Classes` | `[]` | Rows of `Name`, `Homemade` and `Heavy` for specific pieces, up to 32. They have priority over `Tiers`. |

In `Tiers`:

- `Tier` is `Frame`, `Planks`, `Logs`, `Metal`, `Concrete`, `Hologram` or `All`. A row with `All` counts for the tiers that have no row of their own, but never for blueprints.
- `Category` is `All`, or one of the categories of `bs_limits.json`: `Doors`, `Gates`, `Hatches`, `Windows`, `Walls`, `Floors`, `Roofs`, `Foundations`, `Stairs`, `Compound`, `Signs`, `Shelves` or `FakePanels`.
- `0` means that charge doesn't damage the piece. `-1` means not set, so the `All` row of that tier is used.
- To change a number, edit its row or add a new one. Keep the other rows: a tier without any row goes back to the damage in `RaidCharges`.

In `Classes`, `Name` works like in the building limits: a piece id, an exact class or a base class.

To find the row for a piece, the server checks `Classes` first. Then it checks the rows of the piece's tier, and then the rows with `"Tier": "All"`. Each time, a row for the piece's category comes before a row with `"Category": "All"`.

Example rows. The first one goes in `Tiers` and makes bastion walls take 16 homemade or 8 heavy charges. The second one goes in `Classes` and makes the watchtower take 2 of either:

```json
{
    "Tier": "Concrete",
    "Category": "Walls",
    "Homemade": 16,
    "Heavy": 8
}
```

```json
{
    "Name": "WATCHTOWER",
    "Homemade": 2,
    "Heavy": 2
}
```

> [!TIP]
> Next: [[Raiding]].
