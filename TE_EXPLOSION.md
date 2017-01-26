The standard Half-Life explosion. The sprite moves upward at 8 units per second.

![](https://camo.githubusercontent.com/cd0261adc52b6ca1495b37a1b19a8f404fffef5f/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4558504c4f53494f4e2e474946)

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

<td>string</td>

<td>sprite</td>

<td>Animated explosion sprite (additive or alpha transparency)</td>

</tr>

<tr>

<td>uint8</td>

<td>scale</td>

<td>Sprite scale * 0.1</td>

</tr>

<tr>

<td>uint8</td>

<td>frameRate</td>

<td>Frame rate of the sprite (FPS * 0.1)</td>

</tr>

<tr>

<td>uint8</td>

<td>flags</td>

<td>Combinable options:  
1 : Sprite will be drawn opaque  
2 : Do not render the dynamic lights  
4 : Do not play the explosion sound  
8 : Do not draw the particles</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_explosion(Vector pos, string sprite="sprites/zerogxplode.spr", 
        int scale=10, int frameRate=15, int flags=0,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_EXPLOSION);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite));
        m.WriteByte(scale);
        m.WriteByte(frameRate);
        m.WriteByte(flags);
        m.End();
    }