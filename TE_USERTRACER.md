Shoots a customizable bullet tracer.

Due to the low precision of the **life** parameter, the tracer distance is much less accurate than [TE_TRACER](/baso88/SC_AngelScript/wiki/TE_TRACER).

![](https://camo.githubusercontent.com/8872feae3920f7881cc88398dc5120024a860f4a/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f555345525452414345522e474946)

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

<td>Vector</td>

<td>dir</td>

<td>Direction of the tracer</td>

</tr>

<tr>

<td>float</td>

<td>speed</td>

<td>Initial tracer speed. The default speed is 6000</td>

</tr>

<tr>

<td>uint8</td>

<td>color</td>

<td>Tracer color (index in [Engine Pallete #2](Temporary-Entities#engine-pallete-2)).  
Only values 0-12 are allowed. The default color index is 4.</td>

</tr>

<tr>

<td>uint8</td>

<td>life</td>

<td>Time to display tracer (seconds * 0.1)</td>

</tr>

<tr>

<td>uint8</td>

<td>length</td>

<td>Tracer sprite length</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_usertracer(Vector pos, Vector dir, float speed=6000.0f, 
        uint8 life=32, uint color=4, uint8 length=12,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        Vector velocity = dir*speed;
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_USERTRACER);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteCoord(velocity.x);
        m.WriteCoord(velocity.y);
        m.WriteCoord(velocity.z);
        m.WriteByte(life);
        m.WriteByte(color);
        m.WriteByte(length);
        m.End();
    }