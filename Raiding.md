# 💥 Raiding

![A bastion wall with concrete panels and olive steel plates](images/bastion-wall.jpg)

## 🛡️ What damages a piece

- Bullets and melee don't damage finished pieces (the wood tier and up). The exception is the inner side of walls and palisade sections.
- Doors, windows, floors, roofs and the other pieces only take damage from explosives.
- Frames and blueprints take normal damage.
- Explosives damage every tier. That includes vanilla explosives and the mod's own charges.

The health of each piece and tier is in [[Pieces and Tiers]].

## 🎯 Weak points

| Weak point | Effect (default) |
|---|---|
| Inner side of walls and palisade sections | Charges do 1.25 times the damage. Rotating a wall moves its inner side, so only the owner can rotate. |
| Door hinges | A charge within 0.35 m of a hinge does 1.5 times the damage on wooden doors, and 1.2 times on armored and bastion doors. |
| Broken hinges | The door falls open and its lock drops. |

---

## 🧨 Raid charges

| Charge | Damage (default) | Made from |
|---|---|---|
| Homemade Explosive | 750 | Primed Charge and Burner Phone |
| Heavy Charge | 1 300 | Overpacked Charge and C4 Stick |

### Crafting

| Step | Ingredients | Result | Time |
|---|---|---|---|
| 1 | Charge Casing and 5 portions of Gunpowder | Primed Charge | 10 s |
| 2 | Primed Charge and Burner Phone | Homemade Explosive | 10 s |
| 3 | Primed Charge and 5 portions of Gunpowder | Overpacked Charge | 10 s |
| 4 | Overpacked Charge and C4 Stick | Heavy Charge | 15 s |

- You don't need a workbench.
- Gunpowder comes in a military flask with room for 10 portions. You find it with 5 to 9. Each step takes its portions from one flask.
- Where to find the parts: Charge Casing in industrial and military places, Burner Phone in towns, villages and industrial places, and Gunpowder and C4 Stick in military places.

### Planting

1. Hold the charge and look at a BS piece within 3 m.
2. Use it. Your character plants and arms it.
3. The display counts down 60 seconds. It beeps faster near the end, and a red light blinks.
4. Then it explodes and damages the piece it is attached to.

- Charges only damage BS pieces, but the explosion hurts players and vehicles nearby.
- To defuse a charge, use pliers for 8 seconds (*Defuse charge*). The charge is lost.
- You can't pick up a planted charge. After a server restart its countdown starts again from the beginning.
- If the territory system doesn't allow raiding that piece at the moment, the charge isn't planted and stays in your hands.

### How many charges

With the default config, on a piece at full health. Outside and inside are the two sides of a wall.

| Target | Heavy Charge (outside / inside) | Homemade Explosive (outside / inside) |
|---|---|---|
| Plank wall (1 500) | 2 / 1 | 2 / 2 |
| Armored wall (5 000) | 4 / 4 | 7 / 6 |
| Bastion wall (9 000) | 7 / 6 | 12 / 10 |
| Wooden door, on a hinge (1 250) | 1 | 2 |
| Armored door, on a hinge (2 500) | 2 | 3 |
| Bastion door, on a hinge (4 500) | 3 | 5 |

Doors need fewer charges than walls.

> [!NOTE]
> Server owners can change the charges in the `RaidCharges` section: damage, countdown, the highest tier a charge works on (`MaxTier`), doors only (`DoorsOnly`), damage to nearby pieces (`Radius`), defuse tools and time, gunpowder per step and crafting time. The `Raid` section changes the damage per tier and the multipliers for hinges and the inner side. See [[Configuration Reference]].

---

## ⏰ Raid hours

Server owners can allow raids only on some days and at some hours, with `bs_raid_schedule.json`. Outside those hours, finished pieces take no damage from players and charges can't be planted. See [[Limits and Raid Hours]].

## 🔔 Raid alerts

- Online members of the territory get a *Base under attack* message. The raid is also written to the territory history, one line per minute. See [[Territory]].
- The health bar of a piece that is being raided shows *UNDER ATTACK*.

## 🧱 Other rules

- Nobody can get out of a vehicle through a wall.
- Other groups can't build within 5 m of your compound.
- The barbed wire on top of the palisade hurts anyone who climbs in from outside.
- A destroyed piece disappears right away. Pieces that rest on it stay where they are.

> [!TIP]
> Next: [[Doors and Code Locks]].
