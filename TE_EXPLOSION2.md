Quake-style explosion. Burst of colormaped (base palette) particles and an explosion sound.

![](https://camo.githubusercontent.com/0e3728c49b28141c7b7df4c6f807ee4df59775a1/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4558504c4f53494f4e322e474946)

### [](#parameters)Parameters

| Type | Name | Description |
| --- | --- | --- |
| Vector | pos | Center point for the effect |
| uint8 | colorStart | Starting color |
| uint8 | colorLength | Num colors |

### [](#api-function)API Function

    No API function exists as of SC 5.10

### [](#networkmessage-function)NetworkMessage Function

    void te_explosion2(Vector pos, uint8 colorStart, uint8 colorLength,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_EXPLOSION2);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteByte(colorStart);
        m.WriteByte(colorLength);
        m.End();
    }