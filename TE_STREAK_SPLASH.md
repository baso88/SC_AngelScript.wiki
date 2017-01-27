Shoots multiple tracers in some direction, affected by gravity.

![](https://camo.githubusercontent.com/5bb749c2e53ebb5709ac14c99bac710150e7385e/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f53545245414b5f53504c4153482e474946)

### [](#parameters)Parameters

| Type | Name | Description |
| --- | --- | --- |
| Vector | pos | Center point for the effect |
| Vector | dir | Direction of the tracers |
| uint8 | color | Tracer color (index in [Engine Palette #2](Temporary-Entities#engine-palette-2)) |
| uint16 | count | Number of tracers to spawn |
| uint16 | speed | Initial tracer speed |
| uint16 | speedNoise | Amount to randomize speed and direction |

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_streaksplash(Vector start, Vector dir, uint8 color=250, 
        uint16 count=256, uint16 speed=2048, uint16 speedNoise=128, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_STREAK_SPLASH);
        m.WriteCoord(start.x);
        m.WriteCoord(start.y);
        m.WriteCoord(start.z);
        m.WriteCoord(dir.x);
        m.WriteCoord(dir.y);
        m.WriteCoord(dir.z);
        m.WriteByte(color);
        m.WriteShort(count);
        m.WriteShort(speed);
        m.WriteShort(speedNoise);
        m.End();
    }