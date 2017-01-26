This enumeration contains flags that can be set on [entvars_t::flags](/baso88/SC_AngelScript/wiki/entvars_t%23flags#flags).

The HTML documentation can be found [here](http://samvanheer.github.io/SC_Angelscript/docs/EdictFlags.htm).

<table>

<thead>

<tr>

<th>Constant</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>FL_FLY</td>

<td>Changes the SV_Movestep() behavior to not need to be on ground.</td>

</tr>

<tr>

<td>FL_SWIM</td>

<td>Changes the SV_Movestep() behavior to not need to be on ground (but stay in water).</td>

</tr>

<tr>

<td>FL_CONVEYOR</td>

<td>If set, entities standing on this entity are moved as if this were a conveyor.</td>

</tr>

<tr>

<td>FL_CLIENT</td>

<td>If set, this is a player.</td>

</tr>

<tr>

<td>FL_INWATER</td>

<td>If set, this entity is in water. Only applies to players.</td>

</tr>

<tr>

<td>FL_MONSTER</td>

<td>If set, this is a monster.</td>

</tr>

<tr>

<td>FL_GODMODE</td>

<td>If set, this entity is invincible. Only applies to players.</td>

</tr>

<tr>

<td>FL_NOTARGET</td>

<td>If set, this entity will not be targeted by monster AI.</td>

</tr>

<tr>

<td>FL_SKIPLOCALHOST</td>

<td>Don't send entity to local host, it's predicting this entity itself.</td>

</tr>

<tr>

<td>FL_ONGROUND</td>

<td>At rest / on the ground.</td>

</tr>

<tr>

<td>FL_PARTIALGROUND</td>

<td>Not all corners are valid (e.g. standing on a ledge).</td>

</tr>

<tr>

<td>FL_WATERJUMP</td>

<td>Player jumping out of water.</td>

</tr>

<tr>

<td>FL_FROZEN</td>

<td>Player is frozen for 3rd person camera.</td>

</tr>

<tr>

<td>FL_FAKECLIENT</td>

<td>Fake client, simulated server side; don't send network messages to them.</td>

</tr>

<tr>

<td>FL_DUCKING</td>

<td>Player flag -- Player is fully crouched.</td>

</tr>

<tr>

<td>FL_FLOAT</td>

<td>Apply floating force to this entity when in water.</td>

</tr>

<tr>

<td>FL_GRAPHED</td>

<td>Worldgraph has this ent listed as something that blocks a connection.</td>

</tr>

<tr>

<td>FL_IMMUNE_WATER</td>

<td>If set, players don't take drown damage.</td>

</tr>

<tr>

<td>FL_IMMUNE_SLIME</td>

<td>If set, players don't take damage from slime.</td>

</tr>

<tr>

<td>FL_IMMUNE_LAVA</td>

<td>If set, players don't take damage from lava.</td>

</tr>

<tr>

<td>FL_PROXY</td>

<td>This is a spectator proxy (obsolete due to HLTV removal).</td>

</tr>

<tr>

<td>FL_ALWAYSTHINK</td>

<td>Brush model flag -- call think every frame regardless of nextthink - ltime (for constantly changing velocity/path). Only affects entities that use MOVETYPE_PUSH.</td>

</tr>

<tr>

<td>FL_BASEVELOCITY</td>

<td>Base velocity has been applied this frame (used to convert base velocity into momentum).</td>

</tr>

<tr>

<td>FL_MONSTERCLIP</td>

<td>Only collide in with monsters who have FL_MONSTERCLIP set.</td>

</tr>

<tr>

<td>FL_ONTRAIN</td>

<td>Player is _controlling_ a train, so movement commands should be ignored on client during prediction.</td>

</tr>

<tr>

<td>FL_WORLDBRUSH</td>

<td>Not moveable/removeable brush entity (really part of the world, but represented as an entity for transparency or something).</td>

</tr>

<tr>

<td>FL_SPECTATOR</td>

<td>This client is a spectator, don't run touch functions, etc.</td>

</tr>

<tr>

<td>FL_NOWEAPONS</td>

<td>This client is being denied weapon usage.</td>

</tr>

<tr>

<td>FL_CUSTOMENTITY</td>

<td>This is a custom entity (beam).</td>

</tr>

<tr>

<td>FL_KILLME</td>

<td>This entity is marked for death -- This allows the engine to kill ents at the appropriate time.</td>

</tr>

<tr>

<td>FL_DORMANT</td>

<td>Entity is dormant, no updates to client.</td>

</tr>

</tbody>

</table>