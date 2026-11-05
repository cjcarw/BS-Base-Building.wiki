# 📥 Installation

## 📋 Requirements

- DayZ 1.30 on the server and on the clients.
- No other mods are needed.

These mods are optional. The mod detects them on its own:

| Mod | What it adds |
|---|---|
| 🔐 DayZ Expansion (BaseBuilding) | With the bridge `@BS_BaseBuilding_Expansion`, BS doors and windows can use Expansion's code lock. Expansion territories work without the bridge. |
| 🔐 CodeLock by RoomService & Wardog | With the bridge `@BS_BaseBuilding_Wardog`, BS doors and windows can use Wardog's code lock. |
| 🏴 DayZ Expansion, or LBmaster Advanced Groups with the Plotpole DLC | Can be used as the territory system. See [[Territory]]. |
| 🗺️ LBmaster Groups | Its no-build zones are respected, and its GPS minimap is hidden while you build. |

---

## 🚀 Installation

### 1. Mods

Add the mod to `-mod` on the server and on every client:

```
-mod=@BS_BaseBuilding
```

With DayZ Expansion and its code lock, keep your Expansion mods as they are and add the bridge after the mod:

```
-mod=<your Expansion mods>;@BS_BaseBuilding;@BS_BaseBuilding_Expansion
```

With Wardog's CodeLock mod, add its bridge the same way:

```
-mod=<your CodeLock mod>;@BS_BaseBuilding;@BS_BaseBuilding_Wardog
```

> [!IMPORTANT]
> There is no server-only PBO. `BS_BaseBuilding.pbo` has the client part and the server part, so it goes in `-mod`, not in `-servermod`. The bridges also go in `-mod`, on the server and on the clients. Each bridge only loads if its mod is loaded too.

### 2. Keys

Copy the `.bikey` from the mod's `keys` folder to your server's `keys` folder.

### 3. Types

Add `extras/types_bs.xml` to your mission's `types.xml`, or register it as a separate types file in `cfgeconomycore.xml`. It has an entry for every piece and item, 339 in total.

These items spawn as loot:

| Item | Class | Where (default) |
|---|---|---|
| Cement bag | `BSBB_CementBag` | Industrial, nominal 30 |
| Concrete block | `BSBB_ConcreteBlock` | Industrial, nominal 40 |
| Paint roller | `BSBB_Roller` | Industrial and town, nominal 8 |
| Burner Phone | `BSBB_BurnerPhone` | Town, village and industrial, nominal 30 |
| Charge Casing | `BSBB_ChargeCasing` | Industrial and military, nominal 10 |
| Gunpowder | `BSBB_Gunpowder` | Military, nominal 20 |
| C4 Stick | `BSBB_C4Stick` | Military, nominal 6 |

Notes:

- The Building blueprint (`BSBB_Blueprint`) is crafted, not found. Pieces and charges also have `nominal` 0.
- The admin hammer (`BSBB_AdminHammer`) has no entry. Spawn it for your admins with your admin tool. See [[Admin Hammer]].
- Built pieces stay in the world even without their types. The mod refreshes their lifetime, and only decay removes them. The loot items above only spawn if their types are in the mission.

### 4. First start

Start the server once. It creates the folder `<profile>/BS_BaseBuilding/`. `<profile>` is the folder you set with `-profiles=`.

| File | What it is |
|---|---|
| `bs_config.json` | How building works. See [[Configuration Reference]]. |
| `bs_territory.json` | Territory system, command cabinet, decay, healing, building limits and vanilla building. See [[Configuration Reference]]. |
| `bs_raid.json` | Raid hours, what can be raided, how many charges each piece takes and raid damage. See [[Limits and Raid Rules]]. |
| `bs_admin.json` | Admins and logs. See [[Admin Hammer]]. |
| `bs_finishes.json` | Paint roller finishes. See [[Paint Roller and Signs]]. |
| `bs_finishes_unlocks.json` | Which players unlocked which finishes. |
| `bs_signs.json` | Sign settings. The drawings are saved in the `signs/` folder. |
| `blueprints.json` | Blueprint marks that haven't been built yet. |
| `territories/` | Only with the mod's own territory. One file per command cabinet. See [[Territory]]. |
| `bs_secret.json` | A random value the server uses to hide player ids in the data it sends to clients. Don't share it. |

### 5. Config

Edit what you need. At least add your admins to `AdminHammer.SteamIds`. Then restart the server.

`bs_admin.json` is read again every 15 seconds, and `bs_territory.json` and `bs_raid.json` every minute (except `Territory.System`). `bs_config.json` is only read at start.

### 6. Log

The server's `script_*.log` has lines that start with `[BS]`. They show the config that was loaded, the territory system in use and any warnings. Set `Logging.DebugLog` to `1` in `bs_admin.json` for more lines.

> [!TIP]
> Next: [[Building Basics]] for players, or [[Configuration Reference]] and [[Territory]] for server owners.

---

## 🔄 Updating

If your config is from version 34 (one `bs_config.json`), the first start splits it into the four files with your values, keeps copies of the old files in `backups/` and writes a line in the log. See [[Configuration Reference]].
