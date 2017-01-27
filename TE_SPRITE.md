An animated sprite. Plays once.

![](images/TE_SPRITE.gif)

### [](#parameters)Parameters

| Type | Name | Description |
| --- | --- | --- |
| Vector | pos | Center point for the effect |
| string | sprite | Animated sprite (additive) |
| uint8 | scale | Sprite scale * 0.1 |
| uint8 | alpha | Sprite opacity |

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_sprite(Vector pos, string sprite="sprites/zerogxplode.spr", 
        uint8 scale=10, uint8 alpha=200, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_SPRITE);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite));
        m.WriteByte(scale);
        m.WriteByte(alpha);
        m.End();
    }