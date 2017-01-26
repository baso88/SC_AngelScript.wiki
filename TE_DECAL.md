Applies a decal to a world or entity surface. Uses texture indexes 0 to 255.

![](https://camo.githubusercontent.com/2947258886c536d3375880e7aa192af7fb2349ad/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f444543414c2e474946)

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

<td>Center location of the decal. It needs to be witnin a few units of a surface.</td>

</tr>

<tr>

<td>CBaseEntity@</td>

<td>brushEnt</td>

<td>Brush entity to apply the decal to. If null, the decal is applied to the world instead.</td>

</tr>

<tr>

<td>string</td>

<td>decal</td>

<td>Texture name from decals.wad</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    void CUtility::DecalTrace(TraceResult& in trace, int iDecalNumber)

### [](#networkmessage-function)NetworkMessage Function

    void te_decal(Vector pos, CBaseEntity@ brushEnt=null, string decal="{handi",
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_DECAL);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteByte(g_EngineFuncs.DecalIndex(decal));
        m.WriteShort(brushEnt is null ? 0 : brushEnt.entindex());
        m.End();
    }