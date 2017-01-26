Kills all beams attached to the target entity.

### [](#parameters)Parameters

| Type | Name | Description |
| --- | --- | --- |
| CBaseEntity@ | target | Entity to remove beams from |

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_killbeam(CBaseEntity@ target, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_KILLBEAM);
        m.WriteShort(target.entindex());
        m.End();
    }