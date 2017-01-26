Applies multiple decals on the targgeted surface (brush entity or world). A ricochet sound effect is played if count is >= 3\. No tracers are shown and monsters are ignored.

Unlike the other decal methods, the position of a decal is determined by the intersection of a shoot vector and a wall.

![](https://camo.githubusercontent.com/564d796e56fc97cd4b6c5229a4859ba4ba8f8d22/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4d554c544947554e53484f542e474946)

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

<td>Location to shoot from</td>

</tr>

<tr>

<td>Vector</td>

<td>dir</td>

<td>Shoot direction</td>

</tr>

<tr>

<td>float</td>

<td>spreadX</td>

<td>Amount to randomize direction for each trace/decal (horizontal)</td>

</tr>

<tr>

<td>float</td>

<td>spreadY</td>

<td>Amount to randomize direction for each trace/decal (vertical)</td>

</tr>

<tr>

<td>uint8</td>

<td>count</td>

<td>Number of bullets to shoot / decals to apply</td>

</tr>

<tr>

<td>string</td>

<td>decal</td>

<td>Texture name from decals.wad</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_multigunshot(Vector pos, Vector dir, float spreadX=512.0f, 
        float spreadY=512.0f, uint8 count=8, string decal="{shot4",
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {   
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_MULTIGUNSHOT);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteCoord(dir.x);
        m.WriteCoord(dir.y);
        m.WriteCoord(dir.z);
        m.WriteCoord(spreadX);
        m.WriteCoord(spreadY);
        m.WriteByte(count);
        m.WriteByte(g_EngineFuncs.DecalIndex(decal));
        m.End();
    }