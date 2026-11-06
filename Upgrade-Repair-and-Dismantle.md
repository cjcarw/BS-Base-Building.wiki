# 🛠️ Upgrade, Repair and Dismantle

## 🧰 Tools

| Tool | Upgrade | Repair | Rotate | Dismantle | Hammer wheel |
|---|:---:|:---:|:---:|:---:|:---:|
| Hammer | ✅ | ✅ | ✅ | ✅ | ✅ |
| Hatchet | ✅ | ✅ | ✅ | ✅ | |
| Crowbar | | | | ✅ | |

- Hold left click on a piece to do the main job. It upgrades the piece, or repairs it if it is damaged or already at its last tier.
- With the hammer, hold right click for the hammer wheel. With the other tools, choose the job in the normal action list.
- You can work on a piece up to 5 m away. The distance is measured to the piece itself, not to its centre.
- The hatchet doesn't wear out when you build. The hammer and crowbar wear out like in vanilla.
- Wood axes, firefighter axes and sledgehammers are not supported for BS construction actions.

---

## ⬆️ Upgrade

- It takes 4 seconds. Upgrading to concrete takes 12 seconds.
- Materials can be in your inventory, in your hands, on the ground within 2.5 m or on a Materials Rack within 20 m. Materials in crates, barrels or cars don't count. See [[Materials and the Materials Rack]].
- The frame costs half. The other half is added to the next tier.
- Doors, gates, hatches and window covers must be closed.
- You can't upgrade a piece to concrete for 5 minutes after it took damage. When it becomes concrete it keeps its health %. Other upgrades give the piece full health.
- A code lock stays on the door, with its code and the players it remembers.
- A metal door can become concrete or reinforced. The hammer wheel shows both. A held click uses the server's default (`Pieces.DefaultT3DoorStyle`).

## 🩹 Repair

- Each repair gives back 25 % of the piece's maximum health.
- It costs half of the cost of the piece's tier, depending on how much health it gives back. Concrete pieces have a small fixed cost per repair.
- A repair also fixes broken door hinges.

## ↩️ Undo

After you place or upgrade something, you have 60 seconds to undo it, as long as it wasn't damaged. You get back everything you paid for that step. It takes 2 seconds, and you need permission to dismantle there.

## 🔧 Dismantle

- You need dismantling permission from the active territory system. Getting inside an enemy base does not grant that permission. With the default command cabinet, enemy players cannot dismantle inside its territory. Other territory systems follow their own server settings. See [[Territory]].
- You get back 50 % of what all its tiers cost, rounded down. The materials drop on the ground. Cement bags are never given back.
- A door with a lock can't be dismantled.
- For finished piece types protected from explosions by `RaidMode` `1`, `2` or `3`, an extra position restriction applies even to the owner: inner side for walls and window covers, above for floors and foundations, and underneath for roofs. Explosive-raidable pieces can still be dismantled with permission. See [[Limits and Raid Rules]] for the full list and exceptions.
- Pieces that rest on it stay where they are. Doors and window covers mounted in it come down with it.
- A Materials Rack drops everything stored in it.

## 🔄 Rotate

- Built walls, gables and railings turn 180° in place. Their inner side moves to the other side.
- Doors and gates can change the side they open to (*Reverse door swing*). When you place a door, R does the same.
- Only the owner, or a member of the owner's territory, can rotate.
- You can't rotate a piece for 5 minutes after it took damage.
- Doors must be closed, and the lock can't be engaged.
- The rotation doesn't happen if something is in the way, if stairs rest on the piece or if a wall walk is mounted on it.

## 🎨 Switch style

A closed concrete door can switch to reinforced and back. It is free and takes 3 seconds. Use the hammer wheel (*Switch to …*). The owner and the territory members can do it.

---

## ⏳ Decay

Outside a maintained territory, a piece that nobody touches for 72 hours starts to lose health. Decay is checked every 30 minutes.

| Tier | Health lost per hour | From full health to zero |
|---|---|---|
| Frame | 2 % | about 2 days |
| Wood (floors, foundations, roofs and the rest) | 1 % | about 4 days |
| Wood (plank walls and gables) | 1.5 % | about 3 days |
| Metal | 0.67 % | about 6 days |
| Concrete | 0.45 % | about 9 days |

Pieces inside a maintained territory don't decay. See [[Territory]].

## 💚 Healing

Inside a maintained territory, a damaged piece heals 5 % of its maximum health per hour. It starts after 60 minutes without damage. After a server restart the wait starts again. Broken hinges still need a repair.

Server settings are in the `Healing` section of `<profile>/BS_BaseBuilding/bs_territory.json`. The file is read again every minute.

| Key | Default | What it does |
|---|---|---|
| `Enabled` | `1` | Turns healing on or off. |
| `PercentPerHour` | `5` | Health healed per hour, in % of maximum health. |
| `DelayMinutes` | `60` | Minutes without damage before healing starts. |

## 💨 When a piece is destroyed

- It disappears right away, with dust, splinters, sparks or rubble.
- Half of the time it drops 30 % of its materials (`Destruction.DebrisChance` and `Destruction.DebrisFraction` in `bs_raid.json`).
- Doors and window covers mounted in it fall with it. Pieces that rest on it stay.

## 📐 Corner posts

Corner posts appear on their own where finished walls meet. They take the tier of the walls and change when a wall is upgraded, rotated, dismantled or destroyed. You can turn them off with `Pieces.EnableAutoCornerPosts`.

> [!TIP]
> Next: [[Materials and the Materials Rack]].
