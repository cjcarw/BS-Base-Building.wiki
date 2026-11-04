# 🛠️ Upgrade, Repair and Dismantle

## 🧰 Tools

| Tool | Upgrade | Repair | Rotate | Dismantle | Hammer wheel |
|---|:---:|:---:|:---:|:---:|:---:|
| Hammer | ✅ | ✅ | ✅ | ✅ | ✅ |
| Hatchet · Wood axe · Firefighter axe | ✅ | ✅ | ✅ | ✅ | — |
| Sledgehammer | ✅ | ✅ | ✅ | ✅ | — |
| Crowbar | — | — | — | ✅ | — |

- **Hold left click** on a piece for the best job: upgrade it, or repair it if it is damaged or already at its top tier.
- With the **hammer**, hold **right click** for the wheel: *Upgrade*, *Repair*, *Rotate*, *Dismantle*, and *Undo* or *Switch to …* when they apply. With the other tools, pick the job from the normal action list.
- You can work on a piece up to **5 m** away (measured to the piece itself, not to its centre).
- Axes and hatchets don't wear out when building. The hammer, sledgehammer and crowbar wear like in vanilla.

---

## ⬆️ Upgrade

- Takes **4 seconds** (12 seconds to bastion).
- Materials come from your inventory and hands, the ground within 2.5 m and **Materials Racks** within 20 m. Crates, barrels and cars don't count. See [[Materials and the Materials Rack]].
- The frame costs half; the other half is added to the next upgrade.
- Doors, gates, hatches and window covers must be **closed** and still.
- **To bastion:** not within 5 minutes after the piece took damage, and it keeps its health % (every other upgrade comes out at full health).
- A code lock stays on the door with its code and the players it knows.
- An armored door can go to **bastion** or **reinforced**: the hammer wheel offers both; the held click takes the server's default (`Pieces.DefaultT3DoorStyle`).

## 🩹 Repair

- Each repair restores **25 %** of the piece's max health.
- It costs half the cost of the piece's tier, scaled by the health it restores. Bastion pieces cost a small fixed amount per repair instead.
- A repair also fixes broken door hinges.

## ↩️ Undo

Right after you place or upgrade something, you can **undo** it within **60 seconds** — if it wasn't damaged — and get back **everything** you paid for that step. It takes 2 seconds and needs the right to dismantle there.

## 🔧 Dismantle

- Gives back **50 %** of what all its tiers cost (rounded down), dropped on the ground. Cement bags never come back.
- A door with a lock on it can't be dismantled.
- Pieces resting on it stay where they are. Doors and window covers mounted in it come down with it.
- A Materials Rack drops everything stored in it.
- Who may dismantle where depends on the territory system: see [[Territory]].

## 🔄 Rotate

- Built walls, gables and railings turn **180°** in place, so their weak face goes to the other side.
- Doors and gates swap their opening side (*Reverse door swing*). While placing, **R** does the same.
- Only the **owner** (or a member of their territory), and not within **5 minutes** after the piece took damage.
- Doors must be closed, with the lock not engaged. The turn is refused if something is in the way, if stairs rest on the piece or if a wall walk is mounted on it.

## 🎨 Switch style

A closed **bastion** door can become **reinforced** and back, for free, in 3 seconds: hammer wheel → *Switch to …*. Owner or territory members.

---

## ⏳ Decay

Outside a maintained territory, a piece that nobody touches for **72 hours** starts losing health (checked every 30 minutes):

| Tier | Health lost per hour | From full health to nothing |
|---|---|---|
| Frame | 2 % | about 2 days |
| Wood: floors, foundations, roofs and the rest | 1 % | about 4 days |
| Wood: plank walls and gables | 1.5 % | about 3 days |
| Armored | 0.67 % | about 6 days |
| Bastion | 0.45 % | about 9 days |

Pieces inside a **maintained territory** don't decay. See [[Territory]].

## 💚 Healing

Inside a **maintained territory**, a damaged piece heals **5 %** of its max health per hour once it has gone **60 minutes** without taking damage. After a server restart the wait starts again. Broken hinges still need a repair.

Server settings, in `<profile>/BS_BaseBuilding/bs_healing.json` (re-read every 5 minutes):

| Key | Default | What it does |
|---|---|---|
| `Enabled` | `1` | Turns healing on or off. |
| `PercentPerHour` | `5` | Health healed per hour, in % of max health. |
| `DelayMinutes` | `60` | Minutes without damage before healing starts. |

## 💨 When a piece is destroyed

- It disappears at once, with dust, splinters, sparks or rubble.
- Half the time it drops 30 % of its materials (`Raid.DebrisChance`, `Raid.DebrisFraction`).
- Doors and window covers mounted in it fall with it. Pieces resting on it stay.

## 📐 Corner posts

Corner posts appear by themselves where finished walls meet, take the walls' tier and update when a wall is upgraded, turned, dismantled or destroyed. Turn them off with `Pieces.EnableAutoCornerPosts`.

> [!TIP]
> Next: [[Materials and the Materials Rack]] — what each step costs and where materials can come from.
