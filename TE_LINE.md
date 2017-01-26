Draws a dotted line between two points. Colors with green in them don't seem to work very well.

![](https://camo.githubusercontent.com/851b41313925211d6996fc2301a5a78033a90242/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4c494e452e474946)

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

<td>start</td>

<td>Starting point for the line</td>

</tr>

<tr>

<td>Vector</td>

<td>end</td>

<td>End point for the line</td>

</tr>

<tr>

<td>uint16</td>

<td>life</td>

<td>Time to display the line (seconds * 0.1)</td>

</tr>

<tr>

<td>Color</td>

<td>c</td>

<td>Line color</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_line(Vector start, Vector end, uint16 life=32, Color c=PURPLE,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_LINE);
        m.WriteCoord(start.x);
        m.WriteCoord(start.y);
        m.WriteCoord(start.z);
        m.WriteCoord(end.x);
        m.WriteCoord(end.y);
        m.WriteCoord(end.z);
        m.WriteShort(life);
        m.WriteByte(c.r);
        m.WriteByte(c.g);
        m.WriteByte(c.b);
        m.End();
    }