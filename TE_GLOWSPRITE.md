A sprite that slowly fades out after its life expires. Not animated.

![](https://camo.githubusercontent.com/0a68cc423e973ece68d3e0f18065960724fc966c/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f474c4f575350524954452e474946)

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

<td>Non-animated Sprite (additive)</td>

</tr>

<tr>

<td>uint8</td>

<td>life</td>

<td>Time to wait before fading out (seconds * 0.1)</td>

</tr>

<tr>

<td>uint8</td>

<td>scale</td>

<td>Sprite scale * 0.1</td>

</tr>

<tr>

<td>uint8</td>

<td>alpha</td>

<td>Sprite opacity</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_glowsprite(Vector pos, string sprite="sprites/glow01.spr", 
        uint8 life=1, uint8 scale=10, uint8 alpha=255, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_GLOWSPRITE);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite));
        m.WriteByte(life);
        m.WriteByte(scale);
        m.WriteByte(alpha);
        m.End();
    }