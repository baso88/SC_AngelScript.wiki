The CEngine class contains game state that is shared between the engine and the game.

A single global instance exists with the following declaration:

    const CEngine g_Engine;

The global trace variables can be retrieved as a [TraceResult](/baso88/SC_AngelScript/wiki/Tracelines#traceresult) using g_Utility.GetGlobalTrace(). This trace is what the engine is using during physics operations. If you are writing Touch or Blocked functions and require this information, you can retrieve it using either g_Engine or GetGlobalTrace.

**Note**: you cannot modify the engine's instance of this data. All of the CEngine variables are copies of the actual data.

**Note**: the global instance for this class is currently marked const, but has configuration variables in it. Until this is fixed, you cannot use them. [Bug report](https://github.com/baso88/SC_AngelScript/issues/20)

**Note**: the force_retouch variable is currently missing from the API. [Bug report](https://github.com/baso88/SC_AngelScript/issues/19)

## [](#variables)Variables

<table>

<thead>

<tr>

<th>Variable</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>time</td>

<td>The current map time. Starts at 1.0f on map spawn, increases in real time. If the game is paused, this is also paused.</td>

</tr>

<tr>

<td>frametime</td>

<td>Time between 2 frames. This can be used to increase variables at a rate equal to the passage of time, e.g. flTimeSpent += g_Engine.frametime.</td>

</tr>

<tr>

<td>force_retouch</td>

<td>If set to a value > 0, forces all non-moving entities to touch entities they are currently touching, resulting in [Touch being called](/baso88/SC_AngelScript/wiki/Entity-Intermediate#touch-functions) for all involved entities. This value is equal to the number of frames to perform forced retouching. It is decremented each frame by the engine until is becomes 0\. Avoid incrementing it with arbitrary values. Do not set this to a value smaller than 0\. Currently missing from the API.</td>

</tr>

<tr>

<td>mapname</td>

<td>Name of the current map. This is the name of the file, without the path or extension. This may not match the case of the actual filename if the command used to change to this map had a different case in the name.</td>

</tr>

<tr>

<td>startspot</td>

<td>Start location in the map. Used as a landmark when loading a saved game.</td>

</tr>

<tr>

<td>deathmatch</td>

<td>Acts as a boolean value indicating whether the deathmatch cvar is non-zero or not.</td>

</tr>

<tr>

<td>coop</td>

<td>Acts as a boolean value indicating whether the coop cvar is non-zero or not.</td>

</tr>

<tr>

<td>teamplay</td>

<td>Acts as a boolean value indicating whether the teamplay cvar is non-zero or not.</td>

</tr>

<tr>

<td>serverflags</td>

<td>Flags that the server can set that are saved/restored.</td>

</tr>

<tr>

<td>found_secrets</td>

<td>Obsolete variable used to track the number of secrets that have been found. Has no known effect on the game's behavior.</td>

</tr>

<tr>

<td>v_forward</td>

<td>Forward vector set by CEngineFuncs::MakeVectors.</td>

</tr>

<tr>

<td>v_up</td>

<td>Up vector set by CEngineFuncs::MakeVectors.</td>

</tr>

<tr>

<td>v_right</td>

<td>Right vector set by CEngineFuncs::MakeVectors.</td>

</tr>

<tr>

<td>trace_allsolid</td>

<td>Global trace allsolid flag.</td>

</tr>

<tr>

<td>trace_startsolid</td>

<td>Global trace start solid flag.</td>

</tr>

<tr>

<td>trace_fraction</td>

<td>Global trace fraction.</td>

</tr>

<tr>

<td>trace_endpos</td>

<td>Global trace end position.</td>

</tr>

<tr>

<td>trace_plane_normal</td>

<td>Global trace plane normal.</td>

</tr>

<tr>

<td>trace_plane_dist</td>

<td>Global trace plane distance.</td>

</tr>

<tr>

<td>trace_ent</td>

<td>Global trace hit entity.</td>

</tr>

<tr>

<td>trace_inopen</td>

<td>Global trace in open flag.</td>

</tr>

<tr>

<td>trace_inwater</td>

<td>Global trace in water flag.</td>

</tr>

<tr>

<td>trace_hitgroup</td>

<td>Global trace hit group.</td>

</tr>

<tr>

<td>trace_flags</td>

<td>Global trace flags.</td>

</tr>

<tr>

<td>msg_entity</td>

<td>Message entity. Whether this is still in use or not is unknown.</td>

</tr>

<tr>

<td>cdAudioTrack</td>

<td>If set, plays the set CD audio track. (May not work)</td>

</tr>

<tr>

<td>maxClients</td>

<td>Maximum number of connected clients. Corresponds to the maxplayers cvar value on server start.</td>

</tr>

<tr>

<td>maxEntities</td>

<td>Maximum number of entities that can exist at the same time. Includes the world and clients.</td>

</tr>

</tbody>

</table>