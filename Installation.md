# 📥 Installation

## 📋 Requirements

- **DayZ 1.30** on the server and the clients.
- **No other mod is required.**

**Optional** — detected automatically, nothing breaks without them:

| Mod | What it adds |
|---|---|
| 🔐 DayZ Expansion (BaseBuilding) | With the bridge `@BS_BaseBuilding_Expansion`: Expansion's code lock on BS doors and windows. Expansion territories work without the bridge. |
| 🏴 DayZ Expansion · LBmaster Advanced Groups + Plotpole DLC | Used as the territory system. See [[Territory]]. |
| 🗺️ LBmaster Groups | Its no-build zones are respected, and its GPS minimap hides while you build. |

---

## 🚀 Installation

**1. Mods.** Add the mod to `-mod` on the server **and** on every client:

```
-mod=@BS_BaseBuilding
```

With DayZ Expansion and its code lock on BS doors, keep your Expansion mods as they are and add the bridge after the mod:

```
-mod=<your Expansion mods>;@BS_BaseBuilding;@BS_BaseBuilding_Expansion
```

> [!IMPORTANT]
> There is **no separate server PBO**. `BS_BaseBuilding.pbo` carries both the client and the server part: put it in `-mod`, not in `-servermod`. The Expansion bridge also goes in `-mod`, on the server and the clients.

**2. Keys.** Copy the `.bikey` from the mod's `keys` folder into your server's `keys` folder.

**3. Types.** Merge `extras/types_bs.xml` into your mission's `types.xml`, or register it as an extra types file in `cfgeconomycore.xml`. It has an entry for every piece and item (339 in total). These are the items that spawn as loot:

| Item | Class | Spawns in (default) |
|---|---|---|
| Cement bag | `BSBB_CementBag` | Industrial (nominal 30) |
| Concrete block | `BSBB_ConcreteBlock` | Industrial (40) |
| Paint roller | `BSBB_Roller` | Industrial, town (8) |
| Burner Phone | `BSBB_BurnerPhone` | Town, village, industrial (30) |
| Charge Casing | `BSBB_ChargeCasing` | Industrial, military (10) |
| Gunpowder | `BSBB_Gunpowder` | Military (20) |
| C4 Stick | `BSBB_C4Stick` | Military (6) |

- The **Building blueprint** (`BSBB_Blueprint`) is crafted. Pieces are built, and the charges come from crafting: they all have `nominal` 0.
- The **admin hammer** (`BSBB_AdminHammer`) has no entry. Give it to your admins with your admin tool (see [[Admin Hammer]]).
- Built pieces don't depend on the types to stay in the world (the mod keeps their lifetime topped up; only decay removes them), but the loot above only spawns if its types are in your mission.

**4. First start.** Start the server once. It creates `<profile>/BS_BaseBuilding/`, where `<profile>` is your server's `-profiles=` folder:

| File | What it is |
|---|---|
| `bs_config.json` | The main config. See [[Configuration Reference]]. |
| `bs_finishes.json` · `bs_finishes_unlocks.json` | Paint roller finishes, and who unlocked which. See [[Paint Roller and Signs]]. |
| `bs_signs.json` · `signs/` | Painted signs: settings, the drawings and an edit log. |
| `bs_healing.json` | Self-repair of pieces inside maintained territories. See [[Upgrade Repair and Dismantle]]. |
| `bs_fake.json` | How many fake walls and floors a territory or a player may have. |
| `blueprints.json` | Blueprint marks waiting to be built. |
| `territories/` | Only with the mod's own territory: one file per command cabinet. See [[Territory]]. |
| `bs_secret.json` | A random value the server uses to hide player ids it sends to clients. Keep it private. |

**5. Config.** Edit what you need — at least your admins in `AdminHammer.SteamIds` — and restart. The admin list is re-read every 15 seconds; everything else is read at start.

**6. Check the log.** The server's `script_*.log` has lines starting with `[BS]`: the config that was loaded, the territory system in use and any warning. Set `EnableDebugLog` to `1` for more detail.

> [!TIP]
> Next: [[Building Basics]] shows how players build. Server owners: [[Configuration Reference]] and [[Territory]].

---

## 🔄 Updating

A config from an older version is upgraded on the first start. A copy of your old file is kept next to it as `bs_config_v<old version>.json`, and one line in the log says so.
