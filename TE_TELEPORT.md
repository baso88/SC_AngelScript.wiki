A swirl of gray particles.

![](https://camo.githubusercontent.com/022c9e46df10d2203f2162c6aa69689095693248/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f54454c45504f52542e474946)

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

<td>Center point for the effect</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_teleport(Vector pos, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_TELEPORT);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.End();
    }