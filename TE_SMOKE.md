An animated sprite that moves upward at 30 units per second. Plays once.

![](https://camo.githubusercontent.com/1a0532d4e1b5264ad69c1a7e46c5a98b7960afa9/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f534d4f4b452e474946)

### [](#parameters)Parameters

| Type | Name | Description |
| --- | --- | --- |
| Vector | pos | Center point for the effect |
| string | sprite | Animated smoke sprite (alpha transparency) |
| uint8 | scale | Sprite scale * 0.1 |
| uint8 | frameRate | Frame rate of the sprite (FPS * 0.1) |

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_smoke(Vector pos, string sprite="sprites/steam1.spr", 
        int scale=10, int frameRate=15,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_SMOKE);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteShort(g_EngineFuncs.ModelIndex(sprite));
        m.WriteByte(scale);
        m.WriteByte(frameRate);
        m.End();
    }