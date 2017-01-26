Fills the player's collision box with sprites. A single sprite floats up and away from the player, disappearing shortly after.

![](https://camo.githubusercontent.com/cf876397ab4ecd7973d9633de07243710ce21115/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f504c41594552535052495445532e474946)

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

<td>CBasePlayer@</td>

<td>target</td>

<td>Player to surround with sprites</td>

</tr>

<tr>

<td>string</td>

<td>sprite</td>

<td>Sprite to display (alpha transparency)</td>

</tr>

<tr>

<td>uint8</td>

<td>count</td>

<td>Number of sprites to spawn</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_playersprites(CBasePlayer@ target, 
        string sprite="sprites/bubble.spr", uint8 count=16,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_PLAYERSPRITES);
        m.WriteShort(target.entindex());
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite));
        m.WriteByte(count);
        m.WriteByte(0); // "size variation" - has no effect
        m.End();
    }