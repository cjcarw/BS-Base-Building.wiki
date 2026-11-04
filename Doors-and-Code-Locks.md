# 🚪 Doors and Code Locks

![Doors and gates in log walls](images/doors.jpg)

## 🚪 Doors, gates and hatches

| Piece | Goes in | Notes |
|---|---|---|
| Door · Door (right-hinged) | Doorway wall · Narrow doorway wall · Door Frame | With a peephole you open from inside. |
| Double gate | Gateway wall · Double Door Frame | |
| Roll-up garage door | Gateway wall | The slats roll up. Aim anywhere in the opening to open it. |
| Hatch with ladder · Compact hatch with ladder | Floor with hatch · Triangle floor with hatch | A folding ladder you can climb. It won't close with someone on it. |
| Roof hatch · Hatch cover | The same openings | Other lids; the cover is a plain lid without a ladder. |
| Hangar door | Hangar wall | Folds inwards, with a wicket door and a peephole. It won't close on a vehicle standing where the leaves fold. |
| Compound gate | Palisade | Two leaves, a wicket door with a peephole, one lock for all of it. |
| Lifting gate | Palisade | Lifts 3.5 m. Aim anywhere in the gateway to open it. |
| Fence gate | Mesh fence | |
| Fake wall · Fake floor | — | A hidden panel; only the owner and their territory members can open it. No lock. |

- While placing, **R** chooses which way a door opens. Later, *Reverse door swing* with a hammer (owner, door closed).
- Doors must be closed to be upgraded, rotated or painted.
- Window covers that open (shutters, sliding steel shutters, louvred shutters) work like doors.
- Door Frames are free-standing: put one in the doorway of a map building, or anywhere, and fit a door in it.

![Compound gate with wicket door](images/compound-gate.jpg)

### 🚁 Hangar roofs and railings

| Piece | How it works |
|---|---|
| Helicopter hangar | A telescopic roof opens over the whole hall. Open and close it from the lever inside. Opened, it takes 29 m: leave 3 m free on each side. |
| Roof hatch 3 × 3 · Roof hatch 4 × 4 | The same opening roof, on the walls of a room of 3 × 3 or 4 × 4 cells (all four sides need walls). Aim at it to open or close it. |
| Folding railing | *Raise railing* / *Lower railing*. |

---

## 🔐 Code locks

**One lock per door.** These pieces take a code lock: doors, gates, the garage door, hatches, compound and lifting gates, the hangar door (on its wicket), the fence gate, and the window covers that open (shutters and sliding steel shutters).

Louvred shutters, glass, grilles, embrasure plates, nailed boards, the hangar roof, the roof hatches 3 × 3 and 4 × 4 and the fake wall and floor take none.

### Vanilla code lock (DayZ 1.30)

| To | Do |
|---|---|
| Fit it | Code lock in your hands, look at the **closed** door: *Place*. You need the right to build there. |
| Set the code | *Set PIN* on the closed door. |
| Open | *Open*. If you've entered the right code on this door before, it opens straight away. If not, the keypad appears: the right code opens the door and remembers you. |
| Lock | Closing the door locks it. With a code set, it is always locked. |
| Change or remove it | Door open: *Reset PIN* (only players it knows), then *Take into hands* with empty hands. |

- The code is asked on **both sides** of the door; only players it knows open straight away.
- Upgrading the door keeps the lock, its code and the players it knows.
- A locked door can't be dismantled. Raid it: when its hinges break, the door falls open and the lock drops (its code is erased).

### Expansion code lock (optional bridge)

Needs DayZ Expansion plus `@BS_BaseBuilding_Expansion` on the server and the clients (see [[Installation]]).

| To | Do |
|---|---|
| Fit it | Expansion code lock in your hands, door **open**: Expansion's attach action. You need the right to build there. |
| Set the code | *Set code*. |
| Open | *Open*. Known players open straight away; anyone else gets Expansion's keypad. Closed = locked, open = unlocked. |
| Change the code | *Change code*, with the door open (known players). |
| Remove it | Door open, empty hands, a known player: hold **F** for 3 seconds (*Remove code lock*). |

- Expansion's own *Unlock*, *Enter code* and *Close & lock* don't show on BS doors: *Open* does it all.
- Upgrading the door keeps the code and the known players.
- The code is asked on both sides of the door.

> [!TIP]
> Next: [[Paint Roller and Signs]] — make the place your own.
