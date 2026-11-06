# 🔨 Building Basics

![Previewing a stilted foundation with the Building blueprint in the game](images/building-preview-real.jpg)

You need two things:

| Item | What it is for |
|---|---|
| 📐 Building blueprint | Choosing pieces and placing them. A new piece is a blueprint (a chalk hologram) and costs nothing. |
| 🔨 Hammer | Upgrading, repairing, rotating and dismantling built pieces. Hatchets, axes, the sledgehammer and the crowbar can do part of this. See [[Upgrade Repair and Dismantle]]. |

---

## 📐 The Building blueprint

- Take a piece of paper in your hands and hold the left mouse button (*Draw a building blueprint*, 3 seconds). The paper becomes the blueprint. No pen needed.
- With the blueprint in your hands, press Numpad 7 to open the Build view (see below).

## 🎡 The build wheel

Hold right mouse with the blueprint in your hands. Move the mouse to a ring, then to a piece, and let go.

The rings are Foundations, Walls, Doors, Windows, Roofs & floors, Stairs, Compound and Recent. Pieces of the same family share a slot, for example the sizes of a window cover.

The centre of the wheel shows the piece, its cost and how much you have. Missing materials are shown in red.

The wheel also has these buttons:

| Button | What it does |
|---|---|
| Free: yes / no | Turns free placement on or off. Same as Numpad 8. |
| Mark: yes / no | Places blueprint marks instead of pieces. See below. |
| Set square » | Opens the fine placement panel. |
| Build view · Num7 | Opens the Build view. |

> [!TIP]
> All keys can be changed in Options > Controls > BS Base Building. If right mouse doesn't work well on your server, the admin can make the wheel open with a held left click (`BuildPlan.WheelButton` set to `1`).

---

## 🧲 Placing with snapping

Aim where you want the piece. The ghost moves to the closest place where it fits, for example the edge of a foundation, the top of a wall or a wall opening.

- If the ghost is white, the piece can go there.
- If it is red, it can't. The card at the bottom right shows the reason, for example *Too far*, *No support*, *Not your land*, *Blocked*, *Too high* or *On water*.
- Left click places the piece. It starts as a blueprint, which costs nothing. Then you upgrade it with a hammer.
- The mouse wheel goes through the other places where the piece fits near your aim. The card shows which one you are on, for example *snap 2/5*.
- R changes the variant for the same place. It can turn the piece around or switch to another piece of the same family. The card shows it, for example *R: 2 of 3*.
- A chalk arrow on the ground shows OUTSIDE. That is the strong side of the wall. The inner side is weaker (see [[Raiding]]). Press R to turn the wall around.
- Wall ends also snap to other wall ends, in a straight line or at 60°, 90°, 120° and 150°. Where finished walls meet, a corner post appears by itself.
- Foundations, posts, compound pieces, fences and the watchtower stand on the ground and follow your aim on the terrain. On slopes, the legs of a foundation reach down to the ground.

### 💡 Good to know

- Place the palisade from outside. Its inner side faces where you look, and the arrow on the ground points OUTSIDE. When it is snapped to another section, aim at the ground where the next section goes to choose the angle.
- Switchback stairs go in the middle of a foundation or floor and go up one storey. R turns them.
- Hanging ladders hook on the free edge of your own floor or foundation. They reach 3 m or 6 m down, to the ground or to a floor.
- A floor with hatch takes a hatch with a folding ladder that you can climb.
- Upper floors need support. A new floor can be at most 2 cells away from a floor that rests on a wall, post, stairs, tower or foundation.

## 🆓 Free placement

Press Numpad 8 (or ↓, or the *Free* button on the wheel). The piece stops snapping and follows your aim.

Free placement is open by default:

- A piece doesn't need support. It can go up to 25 m above the ground. At sea, the height counts from the water or from the deck of a ship.
- Map houses, walls, fences and rocks don't block pieces, so you can build inside map buildings.
- Foundations still need ground, or the floor of a map building, under their legs.

Server owners can turn this off with `FreeBuild.OpenMode`.

| Action | Default key |
|---|---|
| Turn | Mouse wheel. Steps: Normal 15°, Fine 2.5°, Coarse 45°. Tap R to turn 90°. |
| Turn 1° | Ctrl + ← / → |
| Raise or lower | Page Up / Page Down, along the selected axis |
| Raise or lower in small steps | Shift + wheel (5 cm), Ctrl + Shift + wheel (1 cm) |
| Slide to the sides | ← / →. With Shift, 1 cm at a time. |
| Freeze or unfreeze the ghost | Numpad 0 |
| Reset turn, height and slides | Backspace |
| Back to snapping | ↓ or Numpad 8 |

After you turn the piece by hand once, its direction stays fixed while you look around. The label shows a padlock.

### ✋ The Hand

Hold Left Ctrl and move the mouse:

- Moving left and right turns the piece.
- Moving up and down moves it along the selected axis.
- The direction snaps to nearby pieces, other bases and houses, like a magnet.
- Hold Shift for small moves without the magnets.

When you let go of Ctrl, the ghost stays frozen where it is.

### 📏 The Set square panel

Press ↑ (or the *Set square »* button) to open the fine placement panel on the right. The camera stops, and the mouse moves a cross inside the panel.

| Row | What it does |
|---|---|
| Step | Fine, Normal or Coarse. |
| Axis | Height, Forward-back or Left-right. Page Up / Page Down move along this axis. |
| Heading | Follows your view, or stays fixed. |
| Align to nearest | Copies the direction of the closest structures, one after another. |
| Magnet | Turns the magnets on or off. |
| Hologram | Freezes or releases the ghost, or resets it. |
| Snap | Turns snapping on or off. |

Close it with ↑, the wheel, sprinting or any menu.

> [!NOTE]
> If the server sets `FreeBuild.ArrowKeys` to `1` (classic), the four arrows move the piece forward, back, left and right. Then you open the panel with the wheel button, or bind *Set square: open / close (without arrows)* in Controls.

---

## 🧱 Building in series

Hold left click for a moment on a snapped white ghost, then turn your view. Copies of the piece appear in a row.

- Walls: up to 8 in a row along an edge.
- Floors and foundations: an area of up to 3 × 3.
- Palisade: up to 8 sections that follow the ground.

Let go to place them all. Each piece is paid separately. Red copies don't fit or you can't pay for them. Right click or Esc cancels.

## 🔷 Blueprint marks

With *Mark: yes*, a click leaves a cyan mark instead of a piece. Nothing is paid.

You or your teammates can build it later. Aim at the mark and click (*Build it*). Hold the click to delete it.

- A group can have up to 10 marks. Outside a territory, the limit is per player.
- Marks are removed after 72 hours.
- The Build view lists them with the materials you still need.

## 🗺️ The Build view (Numpad 7)

The blueprint unfolds like a map. It has these tabs:

| Tab | What it shows |
|---|---|
| Plan | Your base seen from above, with the marks and a shopping list. |
| Axonometric | A 3D drawing of the base. The arrows move it, the wheel zooms, R and Shift+R turn it, and Page Up / Page Down show one floor at a time. |
| Manual | The in-game Building manual. |
| Territory | Only with the mod's own territory. See [[Territory]]. |

---

## 🔨 The hammer

Hold a hammer and look at a piece:

- Hold left click to do the main job. It upgrades the piece, or repairs it if it is damaged or already at its last tier.
- Hold right click to open the hammer wheel: *Upgrade*, *Repair*, *Rotate* and *Dismantle*. Right after you build something it also shows *Undo*, and on concrete doors *Switch to …*. Let go on an option to start it.
- The wheel doesn't open for 3 seconds after you are hit, or if another player with raised hands is within 5 m.

Hatchets, axes and the sledgehammer upgrade and repair with a held click. The crowbar only dismantles. More in [[Upgrade Repair and Dismantle]].

## 🖥️ On screen

- **Piece card** (bottom right): the piece, its health, the next job and its materials, shown as *have / need*.
- **Health bar:** it shows when you aim at a built piece. Territory members see the exact %, other players see it in 4 steps. A green flag means the territory is maintained, a red one means it isn't. It shows *UNDER ATTACK* while the piece is being raided.
- **Key help:** a panel on the right while you build. Each player can turn it off in the Build view.
- **Vanilla HUD:** while you hold a build tool, the vanilla status icons and the LBmaster GPS minimap are hidden. The quickbar stays. If you get hit, they show again for 3 seconds.
- **Teammates' ghosts:** members of your territory see where you are placing a piece, as an amber ghost with your name, up to 60 m away.

## ⚙️ Player options

In Options > Controls:

| Option | What it does |
|---|---|
| Blueprint sensitivity (BS) | Pointer speed in the wheels, the Set square panel and the Hand, from 25 to 300 %. It doesn't follow the camera sensitivity. |
| Health bar (BS) | Shows or hides the health bar. |
| Teammates' ghosts (BS) | Filled, Outline only, or No. |

## ⌨️ Default keys

| Action | Key |
|---|---|
| Build wheel (hold) | Right mouse |
| Place | Left mouse |
| Build in series | Hold left mouse and turn your view |
| Piece variant | R |
| Next or previous snap place | Mouse wheel |
| Turn in free placement | Mouse wheel, or Ctrl + wheel |
| Raise or lower | Page Up / Page Down |
| Slide left or right (with Ctrl: turn) | ← / → |
| Set square panel | ↑ |
| Snapping on or off | ↓ or Numpad 8 |
| Freeze or unfreeze hologram | Numpad 0 |
| Reset hologram | Backspace |
| Hand | Hold Left Ctrl and move the mouse |
| Build view | Numpad 7 |
| Set square: open / close (without arrows) | Not bound |
| Freeze / unfreeze hologram (second key) | Not bound |

> [!TIP]
> Next: [[Pieces and Tiers]].
