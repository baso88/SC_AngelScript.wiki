Cvar is a read-only object type that can be used to access cvar data.

Use [CEngineFuncs::CVarSetFloat](/baso88/SC_AngelScript/wiki/EngineFuncs#cvarsetfloat) and [CEngineFuncs::CVarSetString](/baso88/SC_AngelScript/wiki/EngineFuncs#cvarsetstring) to change the value.

The HTML documentation can be found [here](http://samvanheer.github.io/SC_Angelscript/docs/Cvar.htm).

### [](#methods)Methods

<table>

<thead>

<tr>

<th>Method</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>string GetName()</td>

<td>Gets the name of the cvar.</td>

</tr>

<tr>

<td>string GetString()</td>

<td>Gets the value of the cvar as a string.</td>

</tr>

</tbody>

</table>

### [](#properties)Properties

<table>

<thead>

<tr>

<th>Property</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>const int flags</td>

<td>The flags of this cvar.</td>

</tr>

<tr>

<td>const float value</td>

<td>The value of this cvar as a float.</td>

</tr>

</tbody>

</table>