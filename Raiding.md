# 💥 Raiding

![A bastion wall: concrete panels and olive steel plates](images/bastion-wall.jpg)

## 🛡️ What hurts a piece

- **Bullets and melee don't damage finished pieces** (the wooden tier and up), with one exception: the **weak inner face** of walls and palisade sections. Doors, windows, floors, roofs and everything else only take **explosives**.
- **Frames and blueprints** take normal damage.
- **Explosives** — vanilla ones and the mod's own charges — are what brings a base down.

Health of each piece and tier: [[Pieces and Tiers]].

## 🎯 Weak points

| Weak point | Effect (default) |
|---|---|
| Inner face of walls and palisade sections | Charges do **×1.25**. Turning a wall moves its weak face, which is why only the owner can rotate. |
| Door hinges | A charge within 0.35 m of a hinge does **×1.5** on wooden doors and **×1.2** on armored and bastion doors (the hinges hide behind the plate). |
| Broken hinges | The door falls open and its lock drops. |

---

## 🧨 Raid charges

| Charge | Damage (default) | How you get it |
|---|---|---|
| **Homemade Explosive** | 750 | Primed Charge + Burner Phone |
| **Heavy Charge** | 1 300 | Overpacked Charge + C4 Stick |

### Crafting chain

| Step | Ingredients | Result | Time |
|---|---|---|---|
| 1 | Charge Casing + 5 portions of Gunpowder | Primed Charge | 10 s |
| 2 | Primed Charge + Burner Phone | **Homemade Explosive** | 10 s |
| 3 | Primed Charge + 5 portions of Gunpowder | Overpacked Charge | 10 s |
| 4 | Overpacked Charge + C4 Stick | **Heavy Charge** | 15 s |

- No workbench needed.
- **Gunpowder** is a military flask with room for 10 portions; it is found with 5 to 9. Each step takes all its portions from a single flask.
- Loot: Charge Casing (industrial, military), Burner Phone (town, village, industrial), Gunpowder and C4 Stick (military).

### Planting

1. Hold the charge and look at a BS piece within 3 m.
2. Use it. The homemade one is rigged to its phone; the heavy one opens its lid and throws the lever.
3. It counts down **60 seconds** on its display, beeping faster near the end, with a red light.
4. Then it blows up and damages the piece it is stuck to. Charges only damage BS pieces, but the blast hurts players and vehicles nearby.

- **Defuse** it with pliers: 8 seconds (*Defuse charge*). The charge is lost.
- A planted charge can't be picked up. After a server restart it re-arms with the full countdown.
- If the territory system says the piece can't be raided right now, the charge isn't planted and stays in your hands.

### How many charges?

With the default config, on a piece at full health:

| Target | Heavy Charge — outside / inside | Homemade Explosive — outside / inside |
|---|---|---|
| Plank wall (1 500) | 2 / 1 | 2 / 2 |
| Armored wall (5 000) | 4 / 4 | 7 / 6 |
| Bastion wall (9 000) | 7 / 6 | 12 / 10 |
| Wooden door, on a hinge (1 250) | 1 | 2 |
| Armored door, on a hinge (2 500) | 2 | 3 |
| Bastion door, on a hinge (4 500) | 3 | 5 |

*Inside* = on the weak inner face. Doors are cheaper to breach than walls.

> [!NOTE]
> **Server owners** — the `RaidCharges` section changes the damage, the countdown, the highest tier a charge works on (`MaxTier`), doors only (`DoorsOnly`), splash to nearby pieces (`Radius`), the defuse tools and time, the gunpowder per step and the crafting time. The `Raid` section scales damage per tier and sets the hinge and inner-face multipliers. See [[Configuration Reference]].

---

## 🔔 Raid alerts

- Online members of the territory get a **Base under attack** message, and the raid is written to the territory's history (one line per minute). See [[Territory]].
- The health bar of a piece under attack shows **UNDER ATTACK**.

## 🧱 Other rules

- Nobody can get out of a vehicle through a wall.
- Other groups can't build within 5 m of your compound.
- The barbed wire on top of the palisade cuts anyone climbing in from outside.
- A destroyed piece vanishes at once. Pieces resting on it stay where they are.

> [!TIP]
> Next: [[Doors and Code Locks]] — keep them out in the first place.
