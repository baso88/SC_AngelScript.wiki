This class can hold arguments for a function or method call.

Namespace: `Reflection`

The HTML documentation can be found [here](http://samvanheer.github.io/SC_Angelscript/docs/Arguments.htm).

### [](#constructors)Constructors

| Constructor | Description |
| --- | --- | --- |
| Arguments() | Default constructor |
| Arguments(const Arguments& in other) | Copy constructor |
| Arguments(...) | Constructs a Arguments instance with the given arguments. Supports a [variable number of arguments](/baso88/SC_AngelScript/wiki/Varargs). |

### [](#methods)Methods

| Method | Description |
| --- | --- | --- |
| Arguments& opAssign(const Arguments& in other) | Assignment operator |
| size_t GetCount() const | Get number of arguments |
| bool HasArguments() const | Returns whether this instance holds any arguments. |
| void Clear() | Clears this instance's data. |
| bool SetArguments(...) | Sets the arguments this instance contains. Supports a [variable number of arguments](/baso88/SC_AngelScript/wiki/Varargs). |
</tbody>

</table>