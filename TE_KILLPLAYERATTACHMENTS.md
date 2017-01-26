Removes attachments created with [TE_PLAYERATTACHMENT](/baso88/SC_AngelScript/wiki/TE_PLAYERATTACHMENT) from the target player.

### [](#parameters)Parameters

| Type | Name | Description |
| --- | --- | --- |
| CBasePlayer@ | target | Player to remove attachements from |

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_killplayerattachments(CBasePlayer@ plr, 
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_KILLPLAYERATTACHMENTS);
        m.WriteByte(plr.entindex());
        m.End();
    }