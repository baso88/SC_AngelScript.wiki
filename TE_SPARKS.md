A flashing sprite combined with a small splash of tracers. Sound effect not included.

![](images/TE_SPARKS.gif)

### [](#parameters)Parameters

| Type | Name | Description |
| --- | --- | --- |
| Vector | pos | Center point for the effect |

### [](#api-function)API Function

    void CUtility::Sparks(const Vector& in vecPosition)

### [](#networkmessage-function)NetworkMessage Function

    void te_sparks(Vector pos, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_SPARKS);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.End();
    }