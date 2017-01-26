Tracelines are used to perform hit detection, which is handled by the engine. It is one of the primary means of handling navigation and hit detection in the game.

## [](#traceresult)TraceResult

The TraceResult class stores trace results. Not all trace operations require the use of a TraceResult object.

### [](#properties)Properties

<table>

<thead>

<tr>

<th>Variable</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>int fAllSolid</td>

<td>Flag telling whether the trace started and ended in a solid area. If true, the plane is not valid.</td>

</tr>

<tr>

<td>int fStartSolid</td>

<td>Flag telling whether the trace started in a solid area.</td>

</tr>

<tr>

<td>int fInOpen</td>

<td>Flag telling whether the trace ended in empty space.</td>

</tr>

<tr>

<td>int fInWater</td>

<td>Flag telling whether the trace ended in water.</td>

</tr>

<tr>

<td>float flFraction</td>

<td>How much of the trace's total distance was covered. 1.0 means it didn't hit anything.</td>

</tr>

<tr>

<td>Vector vecEndPos</td>

<td>End position. If flFraction is 1.0, this is invalid.</td>

</tr>

<tr>

<td>float flPlaneDist</td>

<td>Brush plane distance. This appears to be the dot product between the first plane point and the normal. Its purpose is unknown, and there are no known uses. If flFraction is 1.0, this is invalid. If the hit object is not a brush, this is invalid.</td>

</tr>

<tr>

<td>Vector vecPlaneNormal</td>

<td>Brush plane normal. If flFraction is 1.0, this is invalid. If the hit object is not a brush, this is invalid.</td>

</tr>

<tr>

<td>edict_t@ pHit</td>

<td>Hit entity. If flFraction is 1.0, this is null.</td>

</tr>

<tr>

<td>int iHitgroup</td>

<td>Studio model hit group. if flFraction is 1.0, this is invalid. If the hit object is not a studio model, this is invalid.</td>

</tr>

</tbody>

</table>

## [](#supported-trace-operations)Supported trace operations

There are a number of traces that can be performed:

<table>

<thead>

<tr>

<th>Operation</th>

<th>Description</th>

<th>Bounds</th>

</tr>

</thead>

<tbody>

<tr>

<td>void TraceLine(const Vector& in vecStart, const Vector& in vecEnd, IGNORE_MONSTERS igmon, edict_t@ pEntIgnore, TraceResult& out ptr)</td>

<td>Calculates a trace along the given line, storing the results in ptr. If igmon is ignore_monsters, entities with a solid setting other than SOLID_BSP and a movetype other than MOVETYPE_PUSHSTEP (pushables) are ignored. If pEntIgnore is set, the entity will not be considered in traceline calculations.</td>

<td>Uses point based bounds (zeroed out mins and maxs)</td>

</tr>

<tr>

<td>void TraceLine(const Vector& in vecStart, const Vector& in vecEnd, IGNORE_MONSTERS igmon, IGNORE_GLASS ignoreGlass, edict_t@ pEntIgnore, TraceResult& out ptr)</td>

<td>Same as the above function, but also allows you to specify whether or not to ignore glass. If ignore_glass is specified, brush entities with a render mode other than normal and that don't have the FL_WORLDBRUSH flag set are ignored.</td>

<td>Uses point based bounds (zeroed out mins and maxs)</td>

</tr>

<tr>

<td>void TraceHull(const Vector& in vecStart, const Vector& in vecEnd, IGNORE_MONSTERS igmon, HULL_NUMBER hullNumber, edict_t@ pEntIgnore, TraceResult& out ptr)</td>

<td>Similar to TraceLine, but will use the specified hull's bounds instead of point based bounds.</td>

<td>Uses the specified hull's bounds. Maps can specify these bounds in newer compilers, so avoid assuming a particular value is in use.</td>

</tr>

<tr>

<td>void TraceToss(edict_t@ pEntity, edict_t@ pEntityToIgnore, TraceResult& out traceResult)</td>

<td>Traces a toss. This simulates tossing the entity using its current origin, velocity, angular velocity, angles and gravity. Note that this does not use the same code as MOVETYPE_TOSS, and may return different results.</td>

<td>Uses the given entity's bounds.</td>

</tr>

<tr>

<td>bool TraceMonsterHull(edict_t@ pEntity, const Vector& in vecStart, const Vector& in vecEnd, IGNORE_MONSTERS igmon, edict_t@ pEntityToIgnore, TraceResult& out ptr)</td>

<td>Performs a trace using the given entity's mins and maxs. This can be any entity, not just monsters. Returns true if the trace was entirely in a solid object, or if it hit something.</td>

<td>Uses the given entity's bounds.</td>

</tr>

<tr>

<td>void TraceModel(const Vector& in vecStart, const Vector& in vecEnd, int iHullNumber, edict_t@ pEntityToIgnore, TraceResult& out ptr)</td>

<td>Similar to TraceHull, but will instead perform a trace in the given world hull using the given entity's model's hulls. For studio models this will use the model's hitboxes.</td>

<td>If the given entity's model is a studio model, uses its hitboxes. If it's a brush model, the brush model's hull for the given hull number is used (this may differ if custom brush hull sizes are in use). Otherwise, the entity bounds are converted into a hull.</td>

</tr>

<tr>

<td>string TraceTexture(edict_t@ pEntity, const Vector& in vecStart, const Vector& in vecEnd)</td>

<td>Used to get the name of a texture. The given entity must have a brush model set. If the traceline intersects the model, the name of the texture of the surface it intersected is returned. Otherwise, returns an empty string.</td>

<td>Uses point based bounds (zeroed out mins and maxs)</td>

</tr>

</tbody>

</table>

### [](#ignore_monsters-enum)IGNORE_MONSTERS enum

<table>

<thead>

<tr>

<th>Constant</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>dont_ignore_monsters</td>

<td>Don't ignore monsters.</td>

</tr>

<tr>

<td>ignore_monsters</td>

<td>Ignore monsters.</td>

</tr>

<tr>

<td>missile</td>

<td>The traceline bounds are set to mins -15, -15, -15 and maxs 15, 15, 15\. Otherwise, the bounds are specified by the traceline operation.</td>

</tr>

</tbody>

</table>

### [](#ignore_glass-enum)IGNORE_GLASS enum

<table>

<thead>

<tr>

<th>Constant</th>

<th>Purpose</th>

</tr>

</thead>

<tbody>

<tr>

<td>dont_ignore_glass</td>

<td>Don't ignore glass.</td>

</tr>

<tr>

<td>ignore_glass</td>

<td>Ignore glass.</td>

</tr>

</tbody>

</table>

### [](#hull_number-enum)HULL_NUMBER enum

<table>

<thead>

<tr>

<th>Constant</th>

<th>Hull #</th>

<th>Default Mins</th>

<th>Default Maxs</th>

<th>Default Size</th>

</tr>

</thead>

<tbody>

<tr>

<td>point_hull</td>

<td>0</td>

<td>0, 0, 0</td>

<td>0, 0, 0</td>

<td>0x0x0</td>

</tr>

<tr>

<td>human_hull</td>

<td>1</td>

<td>-16, -16, -36</td>

<td>16, 16, 36</td>

<td>32x32x72</td>

</tr>

<tr>

<td>large_hull</td>

<td>2</td>

<td>-32, -32, -32</td>

<td>32, 32, 32</td>

<td>64x64x64</td>

</tr>

<tr>

<td>head_hull</td>

<td>3</td>

<td>-16, -16, -18</td>

<td>16, 16, 18</td>

<td>32x32x36</td>

</tr>

</tbody>

</table>