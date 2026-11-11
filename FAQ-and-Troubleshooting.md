# ❓ FAQ and Troubleshooting

<details>
<summary><b>How do I get a Building blueprint?</b></summary>

Take a piece of paper in your hands and hold the left mouse button (*Draw a building blueprint*). The paper becomes the blueprint. No pen needed. It doesn't spawn as loot.
</details>

<details>
<summary><b>The ghost is red. Why?</b></summary>

The card at the bottom right shows the reason. These are the most common ones:

| Message | What to do |
|---|---|
| Too far, Out of reach | Get within 5 m of the place. |
| No support | Put a wall, post or foundation under it, or use free placement. |
| no support: overhang over … m | The floor is too far from anything that holds it up. Put a wall, post or stairs under it. A floor can be at most 2 cells away from support. |
| Not your land, someone else's territory | You are inside another group's territory or the ring around it. See [[Territory]]. |
| Blocked, Taken | Another piece, a vehicle or a container is in the way, or the place is already used. |
| Too high | More than 25 m above the ground. |
| can't build on water, the water is too deep here | A foundation needs ground, a deck, or a sea bottom no deeper than `Placement.FoundationMaxWaterDepth` (6 m by default; `0` turns building in the water off). Stack foundations on top of it to get above the water. |
| No line of sight | You have to see the place from your head. |
| Someone is inside | A player, a body or an AI is where the piece would go. |
| Uneven ground | The ground is too steep for the legs of the foundation or for the palisade. |
| Missing materials | See [[Materials and the Materials Rack]]. |
</details>

<details>
<summary><b>Right click does nothing with the blueprint in my hands.</b></summary>

- Check *Build wheel (hold)* in Options > Controls > BS Base Building. Another mod might use the same key.
- Server owners can make the wheel open with a held left click instead: set `BuildPlan.WheelButton` to `1`.
</details>

<details>
<summary><b>I can't upgrade a piece.</b></summary>

- Doors, gates, hatches and window covers must be closed.
- The materials must be in your inventory or hands, on the ground within 2.5 m, or on a Materials Rack within 20 m. Crates, barrels and cars don't count.
- To upgrade to concrete, wait 5 minutes after the piece took damage.
- The territory has to allow it (see [[Territory]]), and the server has to allow that tier (`AllowPlankWalls`, `AllowMetalUpgrade` and `AllowConcreteUpgrade`).
</details>

<details>
<summary><b>No recipe asks for nails or wire.</b></summary>

That is the default. `Pieces.FreeMaterials` is `["Nail", "MetalWire"]`. Set it to `[]` to charge them again.
</details>

<details>
<summary><b>Bullets and melee don't damage walls.</b></summary>

That is on purpose. Finished pieces only take damage from explosives. The exception is the inner side of walls and palisade sections. See [[Raiding]].
</details>

<details>
<summary><b>I can't dismantle a piece.</b></summary>

- A door with a lock can't be dismantled. Take the lock off first.
- The territory system might not allow it. For example, DayZ Expansion has `DismantleOutsideTerritory` off by default. See [[Territory]].
- If the server only allows raiding some kinds of pieces, the others can only be dismantled from the inside: walls from their inner side, floors standing on them and roofs from below. See [[Limits and Raid Rules]].
</details>

<details>
<summary><b>The hammer wheel doesn't open.</b></summary>

It doesn't open for 3 seconds after you get hit, or while another player with raised hands is within 5 m. A held left click still upgrades or repairs.
</details>

<details>
<summary><b>The camera stops while a wheel or the Set square panel is open.</b></summary>

That is on purpose. The mouse moves the pointer instead. If the pointer is too slow or too fast, change *Blueprint sensitivity (BS)* in Options > Controls.
</details>

<details>
<summary><b>My HUD disappears while I build.</b></summary>

The vanilla status icons and the LBmaster GPS minimap are hidden while you hold a build tool. If you get hit, they show again for 3 seconds. Server owners can change this with `BuildHud.HideVanillaHud` and `BuildHud.HideGpsMinimap`.
</details>

<details>
<summary><b>The arrow keys don't change my voice level while I build.</b></summary>

While a ghost is shown, the arrows and Page Up / Page Down are used to move the piece (`FreeBuild.MuteVoiceZeroingWhileBuilding`).
</details>

<details>
<summary><b>Cement bags and concrete blocks don't spawn.</b></summary>

Add `extras/types_bs.xml` to your mission. See [[Installation]]. Players can also make concrete blocks in the concrete mixer, from cement bags and stones. You can also use the concrete recipe without blocks: set `Pieces.ConcreteRecipeType` to `1` (classic).
</details>

<details>
<summary><b>Can I build inside map buildings?</b></summary>

Yes. With free placement, which is open by default, map buildings don't block pieces. Foundations still need ground or a floor under their legs. Door Frames fit in the doorways of map buildings.
</details>

<details>
<summary><b>My base is decaying.</b></summary>

Outside a maintained territory, pieces start to decay 72 hours after anyone last touched them. Keep your territory paid (see [[Territory]]). Inside a maintained territory nothing decays, and damaged pieces heal slowly.
</details>

<details>
<summary><b>The ghost says I reached a limit.</b></summary>

The server limits how many pieces a territory or a player can build, for example *Territory limit: Doors (20/20)*. You can see the limits in the Build view (Numpad 7), in the Rules tab of the Territory tab. Server owners set them in the `Limits` section of `bs_territory.json`. See [[Limits and Raid Rules]].
</details>

<details>
<summary><b>I can't plant a charge: "Outside raid hours".</b></summary>

The server only allows raids at certain times. The message shows when raids open. Server owners set the hours in the `Schedule` section of `bs_raid.json`. See [[Limits and Raid Rules]].
</details>

<details>
<summary><b>I can't plant a charge on a wall.</b></summary>

The server might only allow raiding doors (`RaidMode` `1`), doors and windows (`RaidMode` `2`) or its own list of pieces (`RaidMode` `3` and `Raidable`). Both are in `bs_raid.json`, and the Rules tab of the Build view shows them. Also check the raid hours, and that `ChargesToDestroy` doesn't have a `0` for that tier or piece. See [[Limits and Raid Rules]].
</details>

<details>
<summary><b>Grenades don't damage my walls.</b></summary>

By default, grenades, mines and other explosions don't damage finished pieces. Use the mod's charges or the vanilla Plastic Explosive. Server owners can change this with `OtherExplosives` in `bs_raid.json`. See [[Limits and Raid Rules]].
</details>

<details>
<summary><b>How many charges does a wall take?</b></summary>

By default a plank wall takes 4 homemade explosives or 2 heavy charges, a metal wall 8 or 4, and a concrete wall 12 or 6. Doors, hatches and windows take half. The Rules tab of the Build view shows the numbers your server uses. See [[Raiding]].
</details>

<details>
<summary><b>Which territory system is active?</b></summary>

When the server starts, the log shows a `[BS] territory:` line. See [[Territory]].
</details>

<details>
<summary><b>How do I take off an Expansion code lock?</b></summary>

Open the door, empty your hands and hold F for 3 seconds (*Remove code lock*). You have to be a player the lock knows.
</details>

<details>
<summary><b>My teammates can't see where I'm building.</b></summary>

Teammates' ghosts only show to members of the same territory, within 60 m. Also check that *Teammates' ghosts (BS)* isn't set to *No* in Options > Controls.
</details>

<details>
<summary><b>The log shows "Out of static buffer memory".</b></summary>

The game ran out of script memory. This usually happens with a very long mod list. Report it on [Discord](https://discord.gg/4JSeXnkJ8C) and include your mod list.
</details>

---

> [!TIP]
> Still stuck? See [[Support and License]] and bring your server's `script_*.log`.
