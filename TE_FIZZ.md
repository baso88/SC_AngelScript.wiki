Spawns randomly positioned sprites inside of a brush entity. The sprites float from bottom to top inside of the brush.

![](https://camo.githubusercontent.com/5c8c598c1bea994baf84f58497076ac2f3cd4f82/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f46495a5a2e474946)

### [](#parameters)Parameters

<table>

<thead>

<tr>

<th>Type</th>

<th>Name</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>CBaseEntity@</td>

<td>brushEnt</td>

<td>Brush entity to spawn sprites inside of</td>

</tr>

<tr>

<td>string</td>

<td>sprite</td>

<td>Sprite to display (alpha transparency)</td>

</tr>

<tr>

<td>uint8</td>

<td>density</td>

<td>Number of sprites to spawn</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_fizz(CBaseEntity@ brushEnt, 
        string sprite="sprites/bubble.spr", uint8 density=100,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_FIZZ);
        m.WriteShort(brushEnt.entindex());
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite));
        m.WriteByte(density);
        m.End();
    }