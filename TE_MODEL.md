Throws a rotating model with gravity, collisions, and sound effects. Models don't fade out.

![](https://camo.githubusercontent.com/4bdcc0df7b0b58d6e6218daa02bd50f1a8ee121c/687474703a2f2f773030746775792e6e6f2d69702e6f72672f66696c65732f74655f676966732f54455f4d4f44454c2e474946)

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

<td>Sarting position for the effect</td>

</tr>

<tr>

<td>Vector</td>

<td>velocity</td>

<td>Speed and direction of the model</td>

</tr>

<tr>

<td>float</td>

<td>yaw</td>

<td>Initial yaw rotation of the model</td>

</tr>

<tr>

<td>string</td>

<td>model</td>

<td>Model to display</td>

</tr>

<tr>

<td>uint8</td>

<td>bounceSound</td>

<td>Possible values:  
0 : No Sound  
1 : Bullet casing  
2 : Shotgun shell</td>

</tr>

<tr>

<td>uint8</td>

<td>life</td>

<td>Time to display model (seconds * 0.1)</td>

</tr>

</tbody>

</table>

### [](#api-function)API Function

    void CEntityFuncs::EjectBrass(const Vector& in vecOrigin, const Vector& in vecVelocity, float flRotation, int iModel, TE_BOUNCE soundtype)

### [](#networkmessage-function)NetworkMessage Function

    void te_model(Vector pos, Vector velocity, float yaw=0, 
        string model="models/agibs.mdl", uint8 bounceSound=2, uint8 life=32,
        NetworkMessageDest msgType=MSG_BROADCAST, edict_t@ dest=null)
    {

        NetworkMessage m(msgType, NetworkMessages::SVC_TEMPENTITY, dest);
        m.WriteByte(TE_MODEL);
        m.WriteCoord(pos.x);
        m.WriteCoord(pos.y);
        m.WriteCoord(pos.z);
        m.WriteCoord(velocity.x);
        m.WriteCoord(velocity.y);
        m.WriteCoord(velocity.z);
        m.WriteAngle(yaw);
        m.WriteShort(g_EngineFuncs.ModelIndex(model));
        m.WriteByte(bounceSound);
        m.WriteByte(life);
        m.End();
    }