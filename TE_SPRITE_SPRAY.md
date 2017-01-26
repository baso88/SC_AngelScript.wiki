Throws sprites in some direction. Sprites have gravity, fade out, and pass through the world.

![](https://camo.githubusercontent.com/71f72c343ce6dc61c2ca26a20e76fb601d41f3ff/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f5350524954455f53505241592e474946)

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

<td>Point to spray sprites from</td>

</tr>

<tr>

<td>Vector</td>

<td>dir</td>

<td>Direction of the spray</td>

</tr>

<tr>

<td>string</td>

<td>sprite</td>

<td>Sprite to display (alpha transparency)</td>

</tr>

<tr>

<td>uint8</td>

<td>count</td>

<td>Number of sprites to spawn</td>

</tr>

<tr>

<td>uint8</td>

<td>speed</td>

<td>Initial sprite speed</td>

</tr>

<tr>

<td>uint8</td>

<td>noise</td>

<td>Amount to randomize speed and direction</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_spritespray(Vector pos, Vector dir, 
        string sprite="sprites/bubble.spr", uint8 count=8, 
        uint8 speed=16, uint8 noise=255,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_SPRITE_SPRAY);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteCoord(dir.x);
        m.WriteCoord(dir.y);
        m.WriteCoord(dir.z);
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite));
        m.WriteByte(count);
        m.WriteByte(speed);
        m.WriteByte(noise);
        m.End();
    }