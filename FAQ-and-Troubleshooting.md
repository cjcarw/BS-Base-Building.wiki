# ❓ FAQ and Troubleshooting

<details>
<summary><b>How do I get a Building blueprint?</b></summary>

Craft it: *Paper* + any *pen*. The paper is used up and the pen stays. It never spawns as loot.
</details>

<details>
<summary><b>The ghost is red. Why?</b></summary>

The card at the bottom right says why. The usual ones:

| Message | What to do |
|---|---|
| Too far · Out of reach | Get within 5 m of where the piece goes. |
| No support | Put a wall, post or foundation under it, or switch to free placement. |
| no support: overhang over … m | A floor too far from anything holding it up: put a wall, post or stairs under it (a floor reaches at most 2 cells out). |
| Not your land · someone else's territory | You are inside another group's territory or the ring around it. See [[Territory]]. |
| Blocked · Taken | Another piece, a vehicle or a container is in the way, or that place is already used. |
| Too high | More than 25 m above the ground. |
| On water | A foundation needs ground, or a deck, under its legs. |
| No line of sight | You must see the spot from your head. |
| Someone is inside | A player, a body or an AI is where the piece would go. |
| Uneven ground | Too steep for the foundation's legs or the palisade. |
| Missing materials | See [[Materials and the Materials Rack]]. |
</details>

<details>
<summary><b>Right click does nothing with the blueprint in my hands.</b></summary>

- Check *Options → Controls → BS Base Building → Build wheel (hold)*: another mod may use the same key.
- Server owners can make the wheel open with a held left click instead: `BuildPlan.WheelInput` = `"lmb"`.
</details>

<details>
<summary><b>I can't upgrade a piece.</b></summary>

- Doors, gates, hatches and window covers must be closed.
- The materials must be in your inventory or hands, on the ground within 2.5 m, or on a Materials Rack within 20 m — not in a crate, barrel or car.
- To bastion: wait 5 minutes after the piece took damage.
- The territory must allow it (see [[Territory]]), and the server must allow that tier (`AllowPlankWalls`, `AllowMetalUpgrade`, `AllowConcreteUpgrade`).
</details>

<details>
<summary><b>No recipe asks for nails or wire.</b></summary>

That's the default: `Pieces.FreeMaterials` is `["Nail", "MetalWire"]`. Set it to `[]` to charge them again.
</details>

<details>
<summary><b>Bullets and melee don't hurt walls.</b></summary>

By design. Finished pieces only take explosives, except the weak inner face of walls and palisade sections. See [[Raiding]].
</details>

<details>
<summary><b>I can't dismantle a piece.</b></summary>

- A door with a lock on it can't be dismantled: take the lock off first.
- The territory system may not allow it. DayZ Expansion, for example, ships `DismantleOutsideTerritory` off. See [[Territory]].
</details>

<details>
<summary><b>The hammer wheel doesn't open.</b></summary>

It stays shut for 3 seconds after you get hit, and while another player with raised hands is within 5 m. A held left click still upgrades or repairs.
</details>

<details>
<summary><b>The camera stops while a wheel or the Escuadra panel is open.</b></summary>

By design: the mouse moves the pointer instead. If it feels too slow or too fast, change *Blueprint sensitivity (BS)* in *Options → Controls*.
</details>

<details>
<summary><b>My HUD disappeared while building.</b></summary>

The vanilla status icons and the LBmaster GPS minimap hide while a build tool is in your hands; a hit shows them for 3 seconds. Server owners: `BuildHud.HideVanillaHud` and `BuildHud.HideGpsMinimap`.
</details>

<details>
<summary><b>The arrow keys don't change my voice level while building.</b></summary>

While a ghost is shown, the arrows and Page Up / Page Down belong to the building controls (`FreeBuild.MuteVoiceZeroingWhileBuilding`).
</details>

<details>
<summary><b>Cement bags and concrete blocks never spawn.</b></summary>

Add `extras/types_bs.xml` to your mission (see [[Installation]]). Or use the bastion recipe without blocks: `Pieces.ConcreteRecipe` = `"classic"`.
</details>

<details>
<summary><b>Can I build inside map buildings?</b></summary>

Yes. With free placement (open by default) map buildings never block a piece. Foundations still need ground or a floor under their legs. Door Frames fit map doorways.
</details>

<details>
<summary><b>My base is decaying.</b></summary>

Outside a maintained territory, pieces start to decay 72 hours after anyone last touched them. Keep your territory paid (see [[Territory]]) — inside a maintained territory nothing decays and damaged pieces slowly heal.
</details>

<details>
<summary><b>Which territory system is active?</b></summary>

The server log prints a `[BS] territory:` line at start. See [[Territory]].
</details>

<details>
<summary><b>How do I take an Expansion code lock off?</b></summary>

Door open, empty hands, as a player the lock knows: hold **F** for 3 seconds (*Remove code lock*).
</details>

<details>
<summary><b>My teammates can't see where I'm building.</b></summary>

Teammates' ghosts show only to members of the same territory, within 60 m, and only if *Teammates' ghosts (BS)* isn't set to *No* in *Options → Controls*.
</details>

<details>
<summary><b>The log shows "Out of static buffer memory".</b></summary>

The game's script memory is full, usually with a very large mod list. Report it on [Discord](https://discord.gg/4JSeXnkJ8C) with your mod list.
</details>

---

> [!TIP]
> Still stuck? See [[Support and License]] and bring your server's `script_*.log`.
