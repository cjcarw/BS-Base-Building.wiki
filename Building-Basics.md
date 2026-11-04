# 🔨 Building Basics

![A log house with the ghost of a roof piece](images/building-ghost.jpg)

Two things in your hands do all the work:

| In your hands | What it does |
|---|---|
| 📐 **Building blueprint** | Choose a piece and place it. A placed piece starts as a free blueprint (a chalk hologram). |
| 🔨 **Hammer** — or a hatchet, axe, sledgehammer or crowbar | Upgrade, repair, rotate and dismantle what is already built. See [[Upgrade Repair and Dismantle]]. |

---

## 📐 The Building blueprint

- **Craft it:** *Paper* + any *pen* (*Draw a building blueprint*). The paper is used up; the pen is not.
- Press **Numpad 7** with it in your hands to unfold it and open the **Build view** (below).

## 🎡 The build wheel

Hold **right mouse** with the blueprint in your hands, move to a ring and a piece, and let go.

- **Rings:** Foundations, Walls, Doors, Windows, Roofs & floors, Stairs, Compound and Recent. Pieces of one family (for example the sizes of a window cover) share a slot.
- The centre shows the piece, its cost and what you have. What you are missing shows in red.
- **Pills** on the wheel:
  - **Free: yes / no** — free placement on or off (same as Numpad 8).
  - **Mark: yes / no** — place blueprint marks instead of pieces (below).
  - **Escuadra »** — opens the fine placement panel.
  - **Build view · Num7**.

> [!TIP]
> Every key can be changed in *Options → Controls → BS Base Building*. If right mouse doesn't suit your server, the admin can make the wheel open with a held left click (`BuildPlan.WheelInput`).

---

## 🧲 Placing with snapping

Aim where the piece should go. The ghost jumps to the nearest place it fits: the edge of a foundation or floor, the top of a wall, a wall opening, the end of a palisade...

- **White chalk:** it can go there. **Red:** it can't, and the card at the bottom right says why — *Too far*, *No support*, *Not your land*, *Blocked*, *Too high*, *On water*...
- **Left click** places it. A new piece is a **blueprint**: it costs nothing and does nothing until you upgrade it with a hammer.
- **Mouse wheel** walks through the other places it fits around your aim (*snap 2/5*).
- **R** cycles the variants of the same place: the piece turned around, or another piece of its family (*R: 2 of 3*).
- A chalk arrow on the ground points **OUTSIDE**: the hard face of a wall. Walls have a weak inner face (see [[Raiding]]), so mind the arrow. **R** turns the wall around.
- Wall ends also snap to other wall ends: straight, or at 60°, 90°, 120° and 150°. Corner posts appear by themselves where finished walls meet.
- Foundations, posts, compound pieces, fences and towers stand on the ground and always follow your aim on the terrain. Foundation legs reach down to the ground on slopes.

### 💡 Good to know

- **Palisade:** place it from outside. Its inside faces where you look, and the ground arrow points OUTSIDE. Snapped to another section, aim at the ground where the next one goes to choose the turn.
- **Switchback stairs** go in the middle of a foundation or floor and climb a whole storey; **R** turns them.
- **Hanging ladders** hook on the free edge of your own floor or foundation and reach 3 m (or 6 m) down to the ground or a slab.
- **Hatches:** a floor with hatch takes a hatch with a folding ladder you can climb. Close it again from above.
- **Upper floors** must be held up: a new floor can be at most 2 cells away from a floor that stands on a wall, post, stairs, tower or foundation.

## 🆓 Free placement

Press **Numpad 8** (or **↓**, or the *Free* pill). The piece stops snapping and follows your aim. By default free placement is **open**:

- the piece needs no support and goes up to 25 m above the ground (at sea: above the water or a ship's deck);
- houses, walls, fences and rocks of the map never block it, so you can build inside map buildings;
- foundations still need ground, or a floor of a map building, under their legs.

| Do | Default key |
|---|---|
| Turn | Mouse wheel — one step: Normal 15°, Fine 2.5°, Coarse 45°. Tap **R** for 90°. |
| Fine turn | Ctrl + ← / → (1°) |
| Raise / lower | Page Up / Page Down (along the active axis) · Shift + wheel (5 cm) · Ctrl + Shift + wheel (1 cm) |
| Slide sideways | ← / → (with Shift: 1 cm) |
| Freeze / unfreeze the ghost | Numpad 0 |
| Reset turn, height and slides | Backspace |
| Back to snapping | ↓ or Numpad 8 |

After your first manual turn the heading stays fixed in the world while you look around (a padlock shows on the label).

### ✋ The Hand

Hold **Left Ctrl** and move the mouse: left/right turns the piece, up/down moves it along the active axis. Headings catch like **magnets** on your nearby pieces, other bases and houses. Hold **Shift** for fine moves without magnets. Let go of Ctrl and the ghost stays frozen where you left it.

### 📏 The Escuadra panel

Press **↑** (or the *Escuadra »* pill) to open the fine placement panel on the right. The camera stays still and the mouse moves a chalk cross inside the panel:

| Row | What it does |
|---|---|
| Step | Fine / Normal / Coarse |
| Axis | Height / Forward-back / Left-right — what Page Up / Page Down move |
| Heading | Follow your view, or fixed |
| Align to nearest | Takes the heading of the nearest structures, one after another · Magnet on/off |
| Hologram | Freeze / Release · Reset |
| Snap | Yes / No |

It closes with ↑, the wheel, sprinting or any menu.

> [!NOTE]
> With `FreeBuild.ControlScheme` set to `"classic"` the four arrows nudge the piece forward, back, left and right instead. Open the panel from the wheel pill, or bind *Escuadra: open / close* in Controls.

---

## 🧱 Building in series

Hold **left click** for a moment on a snapped white ghost, then turn your view: copies stretch out.

- **Walls:** a run of up to 8 along an edge.
- **Floors and foundations:** an area of up to 3 × 3.
- **Palisade:** a run of up to 8 sections that follows the ground.

Let go to place them all; each piece is paid separately. Red copies don't fit or can't be paid. Right click or Esc cancels.

## 🔷 Blueprint marks

With **Mark: yes**, a click leaves a cyan **mark** instead of a piece, and nothing is paid. You or your teammates build it later: aim at the mark and click (*Build it*), or hold to delete it.

- Up to 10 marks per group (per player outside a territory). They expire after 72 hours.
- The Build view lists them with the materials still needed.

## 🗺️ The Build view (Numpad 7)

The blueprint unfolds like a map and shows:

- **Plan:** your base from above, piece by piece, with the marks and their shopping list.
- **Axonometric:** a 3D drawing of the base. Arrows move, the wheel zooms, R / Shift+R turn, Page Up / Page Down show floor by floor.
- **Manual:** the in-game **Building manual**.
- **Territory:** only with the mod's own territory (see [[Territory]]).

---

## 🔨 The hammer

With a hammer in your hands and a piece in front of you:

- **Hold left click:** the best job for that piece — **upgrade**, or **repair** if it is damaged or already at its top tier.
- **Hold right click:** the **hammer wheel** with *Upgrade*, *Repair*, *Rotate* and *Dismantle*, plus *Undo* right after you build something and *Switch to …* on bastion doors. Release on an option to start it.
- The wheel doesn't open for 3 seconds after you get hit, or while another player with raised hands is within 5 m.

Hatchets, axes and the sledgehammer upgrade and repair with a held click; the crowbar only dismantles. Details: [[Upgrade Repair and Dismantle]].

## 🖥️ On screen

- **Piece card** (bottom right): the piece, its health, the next job and its materials as *have / need*.
- **Health bar** when you aim at a built piece: members see the exact %, everyone else 4 steps. The flag next to it is green in a maintained territory and red in one without upkeep. *UNDER ATTACK* shows while it is being raided.
- **Key help** on the right while building. Each player can turn it off in the Build view.
- With a build tool in your hands the vanilla status icons and the LBmaster GPS minimap hide (the quickbar stays). A hit shows them again for 3 seconds.
- **Teammates' ghosts:** members of your territory see where you are placing a piece — an amber ghost with your name — within 60 m.

## ⚙️ Player options

In **Options → Controls**:

| Option | What it does |
|---|---|
| Blueprint sensitivity (BS) | Speed of the pointer in the wheels, the Escuadra panel and the Hand (25–300 %). It does not follow the camera sensitivity. |
| Health bar (BS) | The health bar on or off. |
| Teammates' ghosts (BS) | Filled, Outline only, or No. |

## ⌨️ Default keys

| Action | Key |
|---|---|
| Build wheel (hold) | Right mouse |
| Place | Left mouse |
| Build in series | Hold left mouse and turn |
| Piece variant | R |
| Next / previous snap place | Mouse wheel |
| Turn (free) | Mouse wheel · Ctrl + wheel |
| Raise / lower | Page Up / Page Down |
| Slide left / right (with Ctrl: turn) | ← / → |
| Escuadra panel | ↑ |
| Snapping on / off | ↓ · Numpad 8 |
| Freeze / unfreeze hologram | Numpad 0 |
| Reset hologram | Backspace |
| Hand | Hold Left Ctrl + move the mouse |
| Build view | Numpad 7 |
| Escuadra: open / close (without arrows) | unbound |
| Freeze / unfreeze hologram (second key) | unbound |

> [!TIP]
> Next: [[Pieces and Tiers]] lists everything you can build.
