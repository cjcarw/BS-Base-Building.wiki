# 🔨 Admin Hammer

The Admin hammer (BS Base Building), class `BSBB_AdminHammer`, is a hammer for server admins.

| Who holds it | What it does |
|---|---|
| An admin listed in `AdminHammer.SteamIds` | Upgrades and repairs without using materials, and never wears out. The cards show *free (admin hammer)*. With `AdminHammer.NoWait` set to `1`, upgrades, repairs, rotations and dismantling finish at once. |
| Any other player | Works as a normal hammer. |

## Setup

1. Add the Steam64 ids of your admins to `AdminHammer.SteamIds` in `bs_config.json`. Each id has 17 digits, and you can add up to 64.

   ```json
   "AdminHammer": {
       "SteamIds": [
           "76561198000000000"
       ],
       "NoWait": 0
   }
   ```

2. Spawn `BSBB_AdminHammer` with your admin tool. It has no types entry and doesn't spawn as loot.

- The list is read again every 15 seconds, so you don't need to restart.
- The list is never sent to players. Each player is only told whether they are an admin.

## Other uses of the list

- `Territory.AllowAdminBypass` (off by default): admins can build, upgrade, repair, dismantle, rotate and put on locks anywhere. Territories and no-build zones don't apply to them.
- The Admin tab of the command cabinet. See [[Territory]].
- `AdminBypass` in `bs_limits.json`, on by default: admins have no building limits, and they can dismantle from any side when only some pieces can be raided. See [[Limits and Raid Rules]].

> [!NOTE]
> The paint roller and the signs have their own admin lists, in `bs_finishes.json` and `bs_signs.json`. See [[Paint Roller and Signs]].

> [!TIP]
> Next: [[Configuration Reference]].
