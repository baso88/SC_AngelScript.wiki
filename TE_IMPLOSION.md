Group of tracers moving towards a point.

![](https://camo.githubusercontent.com/51b02b4d5d6ea7090f3d25c3481f1068f0766ada/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f494d504c4f53494f4e2e474946)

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

<tr>

<td>uint8</td>

<td>radius</td>

<td>Starting distance for the tracers</td>

</tr>

<tr>

<td>uint8</td>

<td>count</td>

<td>Number of tracers to spawn</td>

</tr>

<tr>

<td>uint8</td>

<td>life</td>

<td>Duration of the effect (seconds * 0.1). Longer duration = slower and shorter tracers</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_implosion(Vector pos, uint8 radius=255, uint8 count=32, uint8 life=5,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_IMPLOSION);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteByte(radius);
        m.WriteByte(count);
        m.WriteByte(life);
        m.End();
    }