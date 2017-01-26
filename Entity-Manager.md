The Entity Manager plugin contains a number of debug commands that can be used to make map development easier. All commands are chat based, which allows you to type them in game chat to execute them.

## [](#chat-commands)Chat Commands

<table>

<thead>

<tr>

<th>Command</th>

<th>Description</th>

<th>Usage</th>

</tr>

</thead>

<tbody>

<tr>

<td>!hurtclass</td>

<td>Hurts all entities that have the given classname. If no damage amount is specified, deals 5000 damage. DMG_BLAST is used as the damage type.</td>

<td>`!hurtclass <classname> <damage(optional)>`</td>

</tr>

<tr>

<td>!killclass</td>

<td>Kills all entities that have the given classname. Behaves like killtarget does, in that it will immediately remove the entity without first dealing damage to physically kill it.</td>

<td>`!killtarget <classname>`</td>

</tr>

<tr>

<td>!killtarget</td>

<td>Kills all entities that have the given targetname. Behaves identically to killtarget.</td>

<td>`!killtarget <targetname>`</td>

</tr>

<tr>

<td>!listentityinfo</td>

<td>Lists general entity info for all instances of a given classname. Currently outputs targetname and target.</td>

<td>`!listentityinfo <classname>`</td>

</tr>

<tr>

<td>!killinsphere</td>

<td>Similar to !killclass, but will kill all entities with the given classname in a given radius.</td>

<td>`!killinsphere <classname> <radius>`</td>

</tr>

<tr>

<td>!setscale</td>

<td>Sets the scale of the currently targeted entity. Note: passing very small scale values can result in entities becoming too small to target. Passing very large scale values can result in entities blocking movement due to covering the entire map.</td>

<td>`!setscale <scale>`</td>

</tr>

<tr>

<td>!speed</td>

<td>Sets the speed variable of the entity that you are currently standing on. Entities like trains and platforms use speed to indicate their current movement speed, in units per seconds. Note: setting high speed values can result in physics defying behavior, such as trains skipping parts of their track and flying through world geometry. Handle with care.</td>

<td>`!speed <speed in units/sec>`</td>

</tr>

<tr>

<td>!triggerinsphere</td>

<td>Triggers all entities in a given radius. Can optionally specify a [use type](/baso88/SC_AngelScript/wiki/Entity-Intermediate#use_type). Use type is the numeric constant that the use type has. Note: triggering all entities can result in various entities breaking. Handle with care.</td>

<td>`!triggerinsphere <radius> <use type (optional)>`</td>

</tr>

<tr>

<td>!listentities</td>

<td>Generates a list of all entities currently in the map, and the number of instances. The list is output to your console.</td>

<td>`!listentities`</td>

</tr>

<tr>

<td>!listweapons</td>

<td>Generates a list of all weapons you currently have in your inventory. The list is output to your console.</td>

<td>`!listentities`</td>

</tr>

<tr>

<td>!setview</td>

<td>Sets your view to another entity's view. If no arguments are specified, resets your view to your own.</td>

<td>`!setview player <player name>: Sets your view to the view of another player. Usually doesn't work properly, but still has an effect on your view.`  
`!setview targetname <entity targetname>: Sets your view to the given entity's origin and angles. You will look out from the origin in most cases.`  
`!setview classname <entity classname>: Sets your view to the first found entity that has the given classname. You will look out from the origin in most cases.`</td>

</tr>

<tr>

<td>!sethealth</td>

<td>Sets your health to the given value. You cannot set your health to a negative value or 0.</td>

<td>`!sethealth <health>`</td>

</tr>

<tr>

<td>!setarmor</td>

<td>Sets your armor to the given value.You cannot set your health to a negative value.</td>

<td>`!setarmor <armor>`</td>

</tr>

<tr>

<td>!settargethealth</td>

<td>Sets the health of the current entity you're looking at to the given health. You cannot set health to a negative value or 0.</td>

<td>`!settargethealth <health>`</td>

</tr>

<tr>

<td>!triggerahead</td>

<td>Triggers the entity that you're currently looking at. Use type is USE_TOGGLE.</td>

<td>`!triggerahead`</td>

</tr>

<tr>

<td>!renametarget</td>

<td>Renames the entity that you're currently looking at. You cannot erase a targetname.</td>

<td>`!renametarget <new name>`</td>

</tr>

<tr>

<td>!flags</td>

<td>Displays, sets or clears entity flags (pev.flags)</td>

<td>`!flags #: Displays flags`  
`!flags + <index>: Sets the flag at the given index. The index is 0 based, and is converted to a flag value using bitshifting: 1 << index.`  
`!flags - <index>: Clears the flag at the given index. The index is 0 based, and is converted to a flag value using bitshifting: 1 << index.`</td>

</tr>

<tr>

<td>!removetarget</td>

<td>Removes the entity you're currently looking at. Behaves like !killtarget, except you don't specify a targetname.</td>

<td>`!removetarget`</td>

</tr>

<tr>

<td>!killallplayers</td>

<td>Kills all players in the server. Uses the world as the attacker and inflictor, applies 10000 damage, DMG_GENERIC damage type.</td>

<td>`!killallplayers`</td>

</tr>

<tr>

<td>!killallbutme</td>

<td>Identical to !killallplayers, except you are not killed.</td>

<td>`!killallbutme`</td>

</tr>

<tr>

<td>!makeplayersnonsolid</td>

<td>Makes all players non-solid.</td>

<td>`!makeplayersnonsolid`</td>

</tr>

<tr>

<td>!makeplayerssolid</td>

<td>Makes all players solid.</td>

<td>`!makeplayerssolid`</td>

</tr>

<tr>

<td>!respawnallplayers</td>

<td>Respawns all players.</td>

<td>`!respawnallplayers`</td>

</tr>

<tr>

<td>!setkeyvalue</td>

<td>Sets a keyvalue for a given entity.</td>

<td>`!setkeyvalue <targetname> <key> <value>`</td>

</tr>

<tr>

<td>!entindex</td>

<td>Gets the entity index of the entity that you are currently looking at.</td>

<td>`!entindex`</td>

</tr>

<tr>

<td>!myhullsize</td>

<td>Outputs your current hull size to game chat. Only you can see this output.</td>

<td>`!myhullsize`</td>

</tr>

</tbody>

</table>

## [](#plugin-configuration)Plugin Configuration

No configuration file exists for this plugin.

## [](#notes)Notes

1.  This plugin uses console commands and thus, requires a console command namespace to be set in the plugin list file.