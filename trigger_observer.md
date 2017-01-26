This entity can send a player into observer mode.

It has 2 modes: square and sphere mode. In square mode, the minimum and maximum bounds are used to define a square. If a player intersects this square, they are sent into observer mode.

In sphere mode, the radius defines the sphere. If a player is inside this sphere, they are sent into observer mode.

## [](#keyvalues)Keyvalues

<table>

<thead>

<tr>

<th>Key</th>

<th>Type</th>

<th>Default</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>Trigger On Made Observer</td>

<td>target_destination</td>

<td>Target to trigger when a player is made an observer. The player is the activator.</td>

</tr>

<tr>

<td>Mode</td>

<td>choices</td>

<td>Square</td>

<td>Which mode to use. Available choices are "Square" and "Sphere".</td>

</tr>

<tr>

<td>Square mode Minimum bounds</td>

<td>vector</td>

<td>-32 -32 -32</td>

<td>Minimum bounds to use in Square mode.</td>

</tr>

<tr>

<td>Square mode Maximum bounds</td>

<td>vector</td>

<td>32 32 32</td>

<td>Maximum bounds to use in Square mode.</td>

</tr>

<tr>

<td>Radius</td>

<td>float</td>

<td>64</td>

<td>Radius of the sphere in Sphere mode.</td>

</tr>

</tbody>

</table>

## [](#spawnflags)Spawnflags

<table>

<thead>

<tr>

<th>Flag #</th>

<th>Flag</th>

<th>Default</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>1</td>

<td>Start On</td>

<td>1</td>

<td>Whether to start on or not.</td>

</tr>

</tbody>

</table>

## [](#notes)Notes

1.  Players will be respawned if observer mode is not active. (mp_observer_mode)
2.  Players may respawn without any weapon upon exiting observer mode.