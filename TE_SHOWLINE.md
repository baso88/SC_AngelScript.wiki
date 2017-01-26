Draws a red dotted line between two points that disappears after 30 seconds. Uses fewer dots than [TE_LINE](/baso88/SC_AngelScript/wiki/TE_LINE).

![](https://camo.githubusercontent.com/20e98d18f99cdda16ec51ba84c422307d78b1768/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f53484f574c494e452e474946)

### [](#parameters)Parameters

| Type | Name | Description |
| --- | --- | --- |
| Vector | start | Starting point for the line |
| Vector | end | End point for the line |

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_showline(Vector start, Vector end, Color c=PURPLE,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_SHOWLINE);
        m.WriteCoord(start.x);
        m.WriteCoord(start.y);
        m.WriteCoord(start.z);
        m.WriteCoord(end.x);
        m.WriteCoord(end.y);
        m.WriteCoord(end.z);
        m.End();
    }