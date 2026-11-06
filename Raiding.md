# 💥 Raiding

![Planting and arming a heavy charge on a concrete wall](images/05_heavy_charge.gif)

## 🛡️ What damages a piece

- Bullets and melee don't damage finished pieces (the wood tier and up). The exception is the inner side of walls and palisade sections.
- Doors, windows, floors, roofs and the other pieces only take damage from explosives.
- Frames and blueprints take normal damage.
- Explosives bring pieces down: the mod's charges, and the vanilla Plastic Explosive, which counts as a heavy charge.
- By default, grenades, mines and other explosions don't damage finished pieces.
- The server chooses which finished pieces can be damaged by explosives, for example doors only, or doors and windows. The Rules tab of the Build view shows this. These settings do not grant permission to dismantle someone else's base. See [[Limits and Raid Rules]].

The health of each piece and tier is in [[Pieces and Tiers]].

## 🔧 Dismantling during a raid

Getting inside an enemy base does not give you permission to dismantle it. The active territory system decides who can use the *Dismantle* action. With the default command cabinet, enemy players cannot dismantle pieces inside its territory. Other territory systems follow their own server settings. See [[Territory]].

If you have permission to dismantle:

- Pieces that can be destroyed with explosives can still be dismantled. A door with an attached code lock cannot be dismantled until the lock is removed.
- For finished piece types protected from explosions by `RaidMode`, there is an extra position restriction: walls and window covers from their inner side, floors and foundations from above, and roofs from underneath. This applies to the owner too. The full list and exceptions are in [[Limits and Raid Rules]].

For example, *doors-only* mode allows explosive raiding of doors, gates, hatches and fake panels. It does not let a raider dismantle the other pieces just by standing inside the base.

*Soft-side damage* means damaging a wall or palisade from its inner face. It is separate from using the *Dismantle* action.

## 🎯 Weak points

| Weak point | Effect (default) |
|---|---|
| Inner side of walls and palisade sections | Charges do 1.25 times the damage. Rotating a wall moves its inner side, so only the owner can rotate. |
| Door hinges | A charge within 0.35 m of a hinge does 1.5 times the damage on wooden doors, and 1.2 times on metal and concrete doors. |
| Broken hinges | The door falls open and its lock drops. |

---

## 🧨 Raid charges

| Charge | Made from |
|---|---|
| Homemade Explosive | Primed Charge and Burner Phone |
| Heavy Charge | Overpacked Charge and C4 Stick |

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
- To defuse a charge, use pliers for 8 seconds (*Defuse charge*). You get the charge back whole, in the condition it had when it was planted. If it doesn't fit in your inventory, it drops at your feet.
- You can't pick up a planted charge. After a server restart its countdown starts again from the beginning.
- If the territory system doesn't allow raiding that piece at the moment, the charge isn't planted and stays in your hands.

### How many charges

Each piece takes a set number of charges, whatever its health. These are the default numbers, from the strong side of the piece:

| Tier | Most pieces (homemade / heavy) | Doors, hatches and windows (homemade / heavy) |
|---|---|---|
| Frame | 1 / 1 | 1 / 1 |
| Planks | 4 / 2 | 2 / 1 |
| Metal | 8 / 4 | 4 / 2 |
| Concrete | 12 / 6 | 6 / 3 |

- Planks is tier 1: plank walls and the log tier of floors, doors and the rest. Reinforced doors count as concrete.
- Gates, the compound, fake walls and the other pieces use the first column.
- From the inner side of walls and on door hinges, fewer charges can be enough.
- A damaged piece needs fewer charges.
- The Rules tab of the Build view shows the numbers your server uses.

> [!NOTE]
> Server owners set these numbers in the `ChargesToDestroy` section of `bs_raid.json`, per tier, per kind of piece or per class. It also sets what other explosives do and which charges from other mods count. In the same file, `RaidMode` chooses what can be raided: everything, only doors, doors and windows, or the server's own list in `Raidable`. See [[Limits and Raid Rules]]. The countdown, the defuse tools and time, the gunpowder per step and the crafting time are in the `ModCharges` section of `bs_raid.json` ([[Configuration Reference]]).

---

## ⏰ Raid hours

Server owners can allow raids only on some days and at some hours, in the `Schedule` section of `bs_raid.json`. Outside those hours, finished pieces take no damage from players and charges can't be planted. See [[Limits and Raid Rules]].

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
