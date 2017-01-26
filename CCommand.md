CCommand is a container class that stores command arguments, typically those from console commands or game chat.

Type: Reference type.

## [](#member-functions)Member functions

| Function | Description |
| --- | --- | --- |
| int ArgC() const | Gets the number of arguments. |
| string GetCommandString() const | Gets the entire command as a string. |
| string GetArgumentsString() const | Gets all arguments as a single string. |
| string Arg(const int iIndex) const | Gets the argument by index. |
| string [opIndex](http://www.angelcode.com/angelscript/sdk/docs/manual/doc_script_class_ops.html#doc_script_class_index_op)(const int iIndex) const | Gets the argument by index. |
| string FindArg(const string& in szArgument) const | Find a value for a given argument. If the argument does not exist or has no value, an empty string is returned. Otherwise, returns the value. |
| int FindIntArg(const string& in szArgument, const int iDefault = 0) const | Find an int value for a given argument. Returns iDefault if no such argument exists, or no value exists for it. Otherwise, returns the value, converted to an int. |
</tbody>

</table>