Expanding cube of colored particles.

![](https://camo.githubusercontent.com/9d7233926f45464dea474e93d645c5c26f2497c5/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f5041525449434c4542555253542e474946)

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

<td>uint16</td>

<td>radius</td>

<td>Radius of the particle cube when fully expanded</td>

</tr>

<tr>

<td>uint8</td>

<td>color</td>

<td>Particle color (index in [Engine Pallete #1](Temporary-Entities#engine-pallete-1))</td>

</tr>

<tr>

<td>uint8</td>

<td>life</td>

<td>Duration of the effect (seconds * 0.1)</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_particlebust(Vector pos, uint16 radius=128, 
        uint8 color=250, uint8 life=5,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_PARTICLEBURST);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteShort(radius);
        m.WriteByte(color);
        m.WriteByte(life);
        m.End();
    }