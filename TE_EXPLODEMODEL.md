Spawns multiple rotating models with gravity, collisions, particle trails, and flashing orange lights.

![](https://camo.githubusercontent.com/7dac5c7985f238e5f3a757e39ee1476185514edb/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4558504c4f44454d4f44454c2e474946)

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

<td>float</td>

<td>velocity</td>

<td>Ejection speed for all models</td>

</tr>

<tr>

<td>string</td>

<td>model</td>

<td>Model to display</td>

</tr>

<tr>

<td>uint16</td>

<td>count</td>

<td>Number of models to spawn</td>

</tr>

<tr>

<td>uint8</td>

<td>life</td>

<td>Time to display all models (seconds * 0.1)</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    No API function exists as of SC 5.02

### [](#networkmessage-function)NetworkMessage Function

    void te_explodemodel(Vector pos, float velocity, 
        string model="models/hgibs.mdl", uint16 count=8, uint8 life=32,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {
        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_EXPLODEMODEL);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteCoord(velocity);
        m.WriteShort(g_EngineFuncs.ModelIndex(model));
        m.WriteShort(count);
        m.WriteByte(life);
        m.End();
    }