A large funnel of sprites and green dots getting sucked into (or pushed out of) a point.

![](https://camo.githubusercontent.com/c452c190c1d0233651905dd02fdc9856c4805d4f/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4c4152474546554e4e454c2e474946)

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

<td>Vector</td>

<td>pos</td>

<td>Center point of the effect</td>

</tr>

<tr>

<td>string</td>

<td>sprite</td>

<td>Sprite to display (additive)</td>

</tr>

<tr>

<td>uint16</td>

<td>flags</td>

<td>If set to 1, the effect plays in reverse</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_largefunnel(Vector pos, string sprite="sprites/glow01.spr", 
        uint16 flags=0,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_LARGEFUNNEL);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite));
        m.WriteShort(flags);
        m.End();
    }