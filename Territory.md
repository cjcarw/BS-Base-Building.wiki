# 🏴 Territory

> Who may build where, what decays and who gets raid alerts: BS Base Building asks a **territory system** for all of it. It works with the territory mod you already run, or with its own **command cabinet**.

## 📌 In short

- Pick the system with `Territory.Provider` in `bs_config.json`. The default, `"auto"`, uses the territory mod you already run (DayZ Expansion or LBmaster). With neither of them it uses the **vanilla flag**, as upkeep only.
- Want real protection without another mod? Set `"bs"`: the mod's own territory, built around the **command cabinet**.
- Players change nothing: their game follows the server.

## 🧭 What a territory decides

- **Permissions.** Six actions are checked where the piece is: *Build* (also series, areas and blueprint marks), *Upgrade* (also switching a bastion door's style), *Repair*, *Dismantle* (also *Undo*), *Rotate* (walls 180°, door swing) and *Codelock* (fitting a lock). The command cabinet adds *Deposit* (pay upkeep), *Invite* and *Kick*. A refused action shows its reason on the ghost or the action.
- **Upkeep and decay.** Pieces inside a *maintained* territory don't decay, and damaged ones slowly heal (see [[Upgrade Repair and Dismantle]]). Anywhere else, a piece nobody touches for 72 hours starts to decay. What "maintained" means depends on the system.
- **Members.** The Build view shows your base by territory, blueprint marks are shared between members, members see each other's building ghosts, and online members get a **Base under attack** message.
- **Raid history.** One line per territory per minute while its pieces are being hit or destroyed.
- **3D range cage.** With the Building blueprint or a hammer in your hands, a cage shows the range of your own territory.

Two checks run **before** any system, whatever `Territory.Provider` says:

1. **Admin bypass** (off by default). With `Territory.AllowAdminBypass` = `1`, the admins listed in `AdminHammer.SteamIds` skip every territory rule and the no-build zones.
2. **LBmaster no-build zones.** If `<profile>/LBmaster/Config/LBGroup/NoBuildZones.json` exists and is enabled, *Build*, *Upgrade*, *Repair* and *Codelock* are refused inside its circles with every system, even `"none"`. *Dismantle* and *Rotate* are not blocked. The file is re-read every 60 seconds.

---

## ⚙️ Choosing the system

Set it in the `Territory` section of `bs_config.json` and restart:

```json
"Territory": { "Provider": "bs" }
```

| Value | System | Needs |
|---|---|---|
| `"auto"` (default) | the loaded system with the highest priority | nothing |
| `"expansion"` | Expansion territories (priority 8) | DayZ Expansion BaseBuilding |
| `"lbmaster"` | LBmaster plotpole flags (priority 6) | LBmaster Advanced Groups + Plotpole DLC |
| `"vanilla"` | vanilla territory flag, upkeep only (priority 2) | nothing |
| `"bs"` | the mod's own command cabinet | nothing |
| `"none"` | no territory | nothing |

- `"auto"` tries Expansion, then LBmaster, then the vanilla flag. It **never** picks the command cabinet: write `"bs"` for that.
- Case doesn't matter. An unknown value becomes `"auto"` with a warning in the log. A system you ask for that isn't loaded gives a warning and **no territory** (everything is allowed).
- At start the server's `script_*.log` prints a `[BS] territory:` line with the system in use.

**Which one?**
- You already run Expansion territories or LBmaster plotpoles → leave `"auto"`.
- None of them, and you want protection → `"bs"`.
- None of them, and the vanilla flag should only stop decay → leave `"auto"`.

---

## 🗺️ What each system does

### DayZ Expansion

- **Area:** a sphere of `TerritorySize` (150 m by default, `TerritorySettings.json`) around the flag. Members, ranks and invitations are Expansion's own.
- **Inside a territory:** the owner, admins, moderators and members can do every BS action. Outsiders can do nothing, except *Dismantle* and *Rotate* when `DismantleInsideTerritory` is on. Players with Expansion's `Expansion.Territories.Edit` permission can do everything.
- **Outside every territory:** *Build* and *Upgrade* need `AllowBuildingWithoutATerritory` (or `BSBB_Base` listed in `DeployableOutsideATerritory`); *Dismantle* needs `DismantleOutsideTerritory` (Expansion ships it **off**); *Repair*, *Codelock* and *Rotate* are allowed.
- **Placing** is also refused in Expansion safe zones and in `BaseBuilding.Zones` (including the 1000 m trader zones that come with Market), like Expansion's own pieces.
- **Maintained:** inside a territory whose flag is raised.
- **Raid:** the mod's history and alert, plus a line in Expansion's own log when `BaseBuildingRaiding` is on in `LogsSettings.json`. Expansion's raid schedule doesn't apply to BS pieces.
- The `@BS_BaseBuilding_Expansion` bridge is **not** needed for territory (it carries Expansion's code lock).

### LBmaster Advanced Groups + Plotpole DLC

- **Needs both**, and `enablePlotpoleExtension` = 1 in `PlotpoleConfig.json` (LBmaster ships it off). With it off the server logs a warning and runs with no territory.
- **Area:** the flag's cylinder (`plotpoleRadius` 30 m, `plotpoleHeightUp` and `plotpoleHeightDown` 30 m by default). **Members:** the group that owns the flag; their rank needs `canDoBasebuilding`. LBmaster admins with `groups.build.enemy` build anywhere.
- **The rules are LBmaster's own:**
  - *Build* and *Upgrade* follow its deploy and build rules (`forceDeployingInTerritory`, `allowDeployInUnclaimedTeritorry`, `allowBuildInUnclaimedTeritorry`, `preventUnauthorizedDeploying`, `preventUnauthorizedBuilding`). With LBmaster's defaults, nobody can place BS pieces outside a flag.
  - *Repair* and *Codelock* follow its build rule.
  - *Dismantle* and *Rotate* need the build right **and** the dismantle rule. The build right is asked even when `preventUnauthorizedDismantling` is 0, so a stranger with a hammer can't dismantle your base.
- **Maintained:** inside a raised flag with `doObjectLifetimeReset` on.
- **Raid:** the mod's history and alert, sent to the online members of the owning group.
- With Groups but **without** the Plotpole DLC, `"auto"` falls back to the vanilla flag.

### Vanilla flag

- Upkeep only: BS pieces within 60 m of a **raised** flag don't decay. Building is allowed everywhere; there are no owners, members, raid history or territory blueprint marks.
- With a build tool in your hands and a raised flag within 100 m, the cage shows its 60 m radius.
- There is no protection (see *Known limits*).

### None

No territory, no cage, no history. Decay runs everywhere and nothing protects a piece.

---

## 🗄️ The command cabinet (`"bs"`)

![The command cabinet in a room](images/command-cabinet.jpg)

Only with `"Provider": "bs"`. With another system the cabinet isn't offered, and cabinets that already exist stay as inert pieces (nothing is deleted). A cabinet without an owner — spawned with an admin tool instead of the Building blueprint — doesn't make a territory either.

### Placing and levels

![Hologram, level 1, level 2 and level 3](images/cabinet-levels.jpg)

- **Place it:** Building blueprint → hold right click → *Command cabinet* in the *Foundations* ring → left click. It stands on the ground or on a floor and is meant to go inside your base.
- It starts as a **hologram** (no area, no permissions). Upgrade it with a hammer to level 1, 2 and 3. The territory exists from level 1.
- The placement is refused in a no-build zone, closer than 100 m to any other cabinet (holograms count), beyond the player's cabinet limit, or inside another territory or its ring.
- Destroying or dismantling the cabinet ends the territory. It can be raided like any other piece.

| Level | Class | Radius | Upgrade cost | Health | Base upkeep per day |
|---|---|---|---|---|---|
| 1 | `BSBB_HQ_T1` | 20 m | 10 planks + 4 metal sheets | 3 000 | 10 points |
| 2 | `BSBB_HQ_T2` | 30 m | 6 metal sheets | 6 000 | 20 points |
| 3 | `BSBB_HQ_T3` | 40 m | 4 concrete blocks + 3 cement bags | 9 000 | 30 points |

- Plus nails and wire if your server charges them. With `Pieces.ConcreteRecipe` = `"classic"`, level 3 costs 3 cement bags + 8 metal sheets + 2 wire.
- The area is a **cylinder**: the radius above, 40 m up and 15 m down from the cabinet.

### Who can do what

| Who | Inside the radius |
|---|---|
| **Owner** — whoever placed the cabinet | Everything, always. |
| **Admin** of the territory | `AdminActions` (by default all nine). |
| **Member** | `MemberActions` (by default everything but *Invite* and *Kick*). *Undo* goes through dismantling: without *Dismantle*, members can't undo their own mistakes either. |
| **Outsiders** | Nothing. |

**Outside the radius**, *Dismantle* and *Rotate* aren't checked (rotating is still owner-only by default). *Build*, *Upgrade*, *Repair* and *Codelock* are refused in the 25 m ring around someone else's territory; farther out they're allowed — *Build* and *Upgrade* only while `BSTerritory.AllowBuildOutsideTerritory` is `1`.

### Upkeep

- The cabinet has a **fund of points**. Deposit an item to add its points: Nail 1, Planks 4, Metal sheet 8 (`BSTerritory.UpkeepItems`).
- **Daily cost** = the level's base (10 / 20 / 30) + the upkeep of every BS piece inside: a 4 m wall or foundation 0.5, a door 0.2, the biggest pieces 1.5 — the same at every tier. Holograms, corner posts, walkway caps, ramps and ladders are free.
  - Example: 40 pieces of 4 m (20) + level 1 (10) = 30 points a day — 30 nails, 8 planks or 4 metal sheets.
- The fund goes down in real time while the server runs, never while it is off. It holds up to 14 days of cost.
- **Pay:** hold the item, look at the cabinet and choose *Pay upkeep*. Only what fits is taken; the rest stays in your hand.
- **Storage:** levels 1 to 3 have a 10 × 20 inventory (look at the cabinet and open your inventory). It only takes upkeep items, and only players allowed to *Deposit* can see and use it. When the fund has less than 1 day left, the server takes from it just enough to get back to 1 day (it checks every minute and right after the inventory changes). A broken cabinet drops half of each item (the rest is lost); a dismantled one drops everything; an upgrade keeps it.
- **Maintained** = level 1 or more, standing, with a fund above 0. While maintained, BS pieces inside don't decay, and vanilla tents, barrels and other items in the radius don't despawn (`ResetLifetimeInRadius`).
- Without upkeep the territory still gives its permissions, but its pieces decay like anywhere else.
- **The lamp** on the cabinet is green when maintained and red when not. Level 3 lights an amber **beacon** for 5 minutes after a raid.

### Members and invitations

The **Territory** tab of the Build view (Numpad 7), only with `"bs"`:

- **Summary:** owner, your role, level and radius, maintained or not, days left, the fund, the daily cost, what pays, and the raid history (newest first). A pending invitation shows at the top with *Accept* and *Decline*. Outsiders only see the level, the radius and the owner.
- **Members:** the list, with an online dot, and the buttons your role allows: *Kick*, *Make admin* / *Make member*, *Hand over* (new owner; the old one stays admin) and *Leave territory*. *Kick*, *Hand over* and *Leave* ask for a second click.
- **Inviting:** the players within 10 m, with *Invite*. The invited player gets a popup (*Accept* or *Decline*) that expires after 60 seconds. `MaxMembers` includes the owner. The owner can't be kicked and can't leave without handing over; only the owner can kick an admin or change roles.
- Messages to the players ("X joined the territory", "Your territory ended"...) arrive as notifications.

### Server admin tools

- The admins are the Steam64 ids in `AdminHammer.SteamIds`.
- In the *Territory* tab they get an **Admin** sub-tab: every territory, 25 per page, with *View*. On any territory they can kick and change roles, set another owner, fill or empty the fund, clear the raid history and **delete the territory** (the cabinet goes with it).
- Every admin change leaves a line in the server log.

### When the cabinet falls

- A destroyed cabinet ends the territory at once. A dismantled or removed one ends it after 3 to 8 seconds, unless another cabinet takes its place. Online members are told, the data file is archived and the pieces stay — unprotected, and decaying.
- A server shutdown or restart does **not** end territories.

### Files

- `<profile>/BS_BaseBuilding/territories/bs_<n>.json`: one file per cabinet (owner, level, position, fund, members, raid log). Saved a few seconds after a change, and every 5 minutes for the fund. Ids are never reused (`counter.json`).
- `territories/deleted/`: copies of territories that ended.
- Two minutes after start, a file whose cabinet can't be found is moved to `deleted/`. If you wipe your persistence, expect your territory files to be archived.
- **Stop the server before editing a file by hand.**

All the territory keys are in the [[Configuration Reference]] (`Territory`, `BSTerritory` and `AdminHammer` sections). `types_bs.xml` already has the three `BSBB_HQ_*` entries.

---

## ⚠️ Known limits

**Everywhere**

- **No ownership outside territories.** With `"none"`, the vanilla flag, or outside every territory and ring, nothing protects a piece from other players: anyone can upgrade, repair and dismantle it. Code locks still keep doors shut, and rotating stays owner-only (`Pieces.RotateOwnerOnly`). A territory is the protection.
- **The ghost is a hint.** Each player is sent at most 32 territories and 16 no-build zones within 150 m (for vanilla flags, the 6 nearest raised ones), only to colour the ghost and the actions. The server always has the last word, so a green ghost can still be refused.
- The 3D cage shows only **your own** territory, with a fixed height (about 3 m below to 34 m above the cabinet), within the radius plus 40 m.

**Command cabinet**

- Placing a cabinet doesn't look at other players' pieces already standing there: they end up inside someone else's territory, and their builder can no longer upgrade, repair or dismantle them.
- A territory is only as strong as its cabinet: raid it and the territory ends.

**DayZ Expansion**

- Expansion ships `DismantleOutsideTerritory` **off**: outside every territory nobody can dismantle BS pieces, *Undo* included. The game still offers it and the server refuses ("you cannot dismantle outside a territory"). Turn it on in `BaseBuildingSettings.json` if you want it.
- Safe zones and `BaseBuilding.Zones` are only known to the server: the ghost is green and the server refuses.
- Expansion's lists are matched against the class `BSBB_Base`; an entry that names a specific BS class is ignored.
- Only Expansion territories count as maintained: a raised flag with no territory doesn't stop decay.

**LBmaster**

- In a few edge cases the ghost can differ from the server: LBmaster decides by the *nearest* flag while the ghost uses the flag that contains the point, and non-default `PlotpoleConfig.json` values aren't predicted.

**Memory**

- With a very large mod list, the game's script memory may run out. If the log shows `Out of static buffer memory`, report it (see [[Support and License]]).

---

## 💬 Messages players see

| Message | Meaning |
|---|---|
| no-build zone | inside an LBmaster no-build zone |
| someone else's territory | inside another group's territory |
| too close to someone else's territory | in the ring around it (command cabinet 25 m, LBmaster 5 m) |
| you can only build inside your territory | building outside territories is off (`AllowBuildOutsideTerritory`, LBmaster `forceDeployingInTerritory`, Expansion `AllowBuildingWithoutATerritory`) |
| your territory rank does not allow it | that member or admin lacks the action (`MemberActions`, `AdminActions`, LBmaster `canDoBasebuilding`) |
| you cannot dismantle outside a territory | Expansion's `DismantleOutsideTerritory` is off |
| safe zone, outside the build zones | Expansion rules |
| this server does not use the BS territory | a command cabinet while the system isn't `"bs"` |
| another command cabinet N m away (minimum M m), you already own N command cabinets (maximum M) | cabinet placement rules |

> [!TIP]
> Next: [[Raiding]] — how bases come down.
