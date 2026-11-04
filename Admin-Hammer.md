# 🔨 Admin Hammer

The **Admin hammer (BS Base Building)** — class `BSBB_AdminHammer` — is a hammer for server admins.

| In the hands of | It does |
|---|---|
| An admin listed in `AdminHammer.SteamIds` | Upgrades and repairs without using materials, and never wears out. The cards show *free (admin hammer)*. With `AdminHammer.NoWait` = `1`, upgrades, repairs, turns and dismantling finish at once. |
| Anyone else | A regular hammer. |

## Setup

1. Add the Steam64 ids (17 digits, up to 64) of your admins to `AdminHammer.SteamIds` in `bs_config.json`:

   ```json
   "AdminHammer": {
       "SteamIds": ["76561198000000000"],
       "NoWait": 0
   }
   ```

2. Spawn `BSBB_AdminHammer` with your admin tool. It has no types entry and never spawns as loot.

- The list is re-read every **15 seconds**: no restart needed.
- It is never sent to players. Each player is only told whether they are an admin.

## The same list is used by

- **`Territory.AllowAdminBypass`** (off by default): the admins build, upgrade, repair, dismantle, rotate and fit locks anywhere, ignoring territories and no-build zones.
- The **Admin** tab of the command cabinet (see [[Territory]]).

> [!NOTE]
> The paint roller and the signs have their own admin lists, in `bs_finishes.json` and `bs_signs.json` (see [[Paint Roller and Signs]]).

> [!TIP]
> Next: [[Configuration Reference]] — every server setting.
