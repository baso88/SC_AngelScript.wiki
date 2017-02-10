`Cvar` is a read-only object type that can be used to access cvar data.

Use [`CEngineFuncs::CVarSetFloat`](EngineFuncs#cvarsetfloat) and [`CEngineFuncs::CVarSetString`](EngineFuncs#cvarsetstring) to change the value.

The HTML documentation can be found [here](http://baso88.github.io/SC_AngelScript/docs/Cvar.htm).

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
