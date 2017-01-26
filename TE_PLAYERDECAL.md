Applies a player's custom spray to a world or entity surface.

![](https://camo.githubusercontent.com/7694fad18edd7aadca870b078295d0a2f48f735c/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f504c41594552444543414c2e474946)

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

<td>CBasePlayer@</td>

<td>plr</td>

<td>Player to load spray from</td>

</tr>

<tr>

<td>CBaseEntity@</td>

<td>brushEnt</td>

<td>Brush entity to apply the decal to. If null, the decal is applied to the world instead.</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    void CUtility::PlayerDecalTrace(TraceResult& in trace, int iPlayerNum, int iDecalNumber, const bool bIsCustom)

### [](#networkmessage-function)NetworkMessage Function

    void te_playerdecal(Vector pos, CBasePlayer@ plr, CBaseEntity@ brushEnt=null,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_DECAL);
        m.WriteByte(plr.entindex());
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteShort(brushEnt is null ? 0 : brushEnt.entindex());
        m.WriteByte(0); // decal index does not apply here but it's still required
        m.End();
    }