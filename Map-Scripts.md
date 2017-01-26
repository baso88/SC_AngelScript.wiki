Sven Co-op allows maps to use scripts. A map script is active as long as the map itself is active, and can manipulate just about everything in the map.

## [](#a-simple-map-script)A Simple Map Script

The simplest map script is an empty script, since there are no required parts to it. As covered by the [Script fundamentals](/baso88/SC_AngelScript/wiki/Script-Fundamentals) documentation, there are a few functions that are automatically called. Here's a script that will output "Hello World!" without quotes to the console when the script is initialized:

    void MapInit()
    {
        g_Game.AlertMessage( at_console, "Hello World!\n" );
    }

## [](#where-to-place-map-scripts)Where to place map scripts

Map scripts must be placed in the scripts/maps directory. You can place them in a subdirectory if you want, but be aware that using long paths can cause issues, so avoid using deeply nested paths and long directory names.

It is recommended that you use directories to group scripts together to avoid cluttering the main directory, and to avoid using the same name as other scripts. Using the name of the map or map series you're making the script(s) for will usually suffice.

## [](#how-to-load-map-scripts)How to load map scripts

There are 2 ways to load map scripts: by specifying it in the map cfg, or in a trigger_script entity. The starting directory is scripts/maps.

When using a map cfg to specify it, you must use the map_script command. You can use this command multiple times to specify multiple scripts.

For example:

    map_script HLSP

When using a trigger_script, specifying a script name in "Script to load" (m_iszScriptFile) will load it as though it were specified in the map cfg.

## [](#console-commands)Console commands

There are a few console commands that apply to map scripts:

<table>

<thead>

<tr>

<th>Command name</th>

<th>Purpose</th>

<th>Admin only?</th>

</tr>

</thead>

<tbody>

<tr>

<td>as_listmapscriptinfo</td>

<td>Outputs map script information</td>

<td>No</td>

</tr>

<tr>

<td>as_scriptbaseclasses</td>

<td>Shows the custom entity base class implementations (Warning: creates a substantial amount of console output!)</td>

<td>Yes</td>

</tr>

</tbody>

</table>

## [](#api-availability)API availability

Most of the API is available for map scripts to use, but there are a few things that are exclusive to them:

*   Entity user data: only map scripts can use this to avoid plugins altering the behavior of map scripts.
*   Custom entities: only map scripts can define and use custom entities. This is both to avoid plugins from altering the gameplay of a map, and to avoid creating problems when plugins are (re)loaded while a map is active.
*   Entity loader: since this behaves like the map loading process, only map scripts can access it to prevent plugins from altering gameplay.
*   map and map temp directories in the filesystem: Ability to read/write files in these directories is restricted to map scripts.
*   trigger_script
*   Hooks:
    *   PrimaryAttack
    *   SecondaryAttack
    *   TertiaryAttack
    *   PlayerUse
    *   PlayerPreThink
    *   PlayerPostThink
    *   GetPlayerSpawnSpot

Consult the documentation for the respective features for more information. For information on which parts of the API are exclusive to other script types, consult their documentation.