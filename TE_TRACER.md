Standard bullet tracer effect.

![](https://camo.githubusercontent.com/9100fb84258df7683e642a5f9e086644e31107fb/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f5452414345522e474946)

### [](#parameters)Parameters

| Type | Name | Description |
| --- | --- | --- |
| Vector | start | Starting point for the tracer |
| Vector | end | End point for the tracer |

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_tracer(Vector start, Vector end, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_TRACER);
        m.WriteCoord(start.x);
        m.WriteCoord(start.y);
        m.WriteCoord(start.z);
        m.WriteCoord(end.x);
        m.WriteCoord(end.y);
        m.WriteCoord(end.z);
        m.End();
    }