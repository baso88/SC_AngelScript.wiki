Cvar is a read-only object type that can be used to access cvar data.

Use [CEngineFuncs::CVarSetFloat](/baso88/SC_AngelScript/wiki/EngineFuncs#cvarsetfloat) and [CEngineFuncs::CVarSetString](/baso88/SC_AngelScript/wiki/EngineFuncs#cvarsetstring) to change the value.

The HTML documentation can be found [here](http://samvanheer.github.io/SC_Angelscript/docs/Cvar.htm).

### [](#methods)Methods

| Method | Description |
| --- | --- | --- |
| string GetName() | Gets the name of the cvar. |
| string GetString() | Gets the value of the cvar as a string. |

### [](#properties)Properties

| Property | Description |
| --- | --- | --- |
| const int flags | The flags of this cvar. |
| const float value | The value of this cvar as a float. |
</tbody>

</table>