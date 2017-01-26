A spherical dynamic light that fades over time.

![](https://camo.githubusercontent.com/1ca09d18a46a45d510988380c3b55f4b266b2237/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f444c494748542e474946)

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

<td>Radius of the light sphere (units * 10)</td>

</tr>

<tr>

<td>Color</td>

<td>c</td>

<td>Light color</td>

</tr>

<tr>

<td>uint8</td>

<td>life</td>

<td>Time to display the light (seconds * 0.1)</td>

</tr>

<tr>

<td>uint8</td>

<td>decayRate</td>

<td>Light fade speed</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_dlight(Vector pos, uint8 radius=32, Color c=PURPLE, 
        uint8 life=255, uint8 decayRate=50,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_DLIGHT);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteByte(radius);
        m.WriteByte(c.r);
        m.WriteByte(c.g);
        m.WriteByte(c.b);
        m.WriteByte(life);
        m.WriteByte(decayRate);
        m.End();
    }