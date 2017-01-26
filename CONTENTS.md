The CONTENTS enum contains the kinds of contents that a point in the world can have.

The HTML documentation can be found [here](http://samvanheer.github.io/SC_Angelscript/docs/CONTENTS.htm).

<table>

<thead>

<tr>

<th>Constant</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>CONTENTS_EMPTY</td>

<td>Empty area. Does not block movement.</td>

</tr>

<tr>

<td>CONTENTS_SOLID</td>

<td>A solid area. Blocks movement, tracelines will hit it unless the entity that owns the object is being ignored.</td>

</tr>

<tr>

<td>CONTENTS_WATER</td>

<td>Water area. Can be swam around in. Slows movement.</td>

</tr>

<tr>

<td>CONTENTS_SLIME</td>

<td>Similar to water. Slows movement more than water.</td>

</tr>

<tr>

<td>CONTENTS_LAVA</td>

<td>Similar to water. Slows movement more than water and slime.</td>

</tr>

<tr>

<td>CONTENTS_SKY</td>

<td>Sky brush.</td>

</tr>

<tr>

<td>CONTENTS_LADDER</td>

<td>A ladder brush.</td>

</tr>

</tbody>

</table>